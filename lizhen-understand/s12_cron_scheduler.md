# s12 Cron Scheduler 复习笔记

> 基于对 `s12_cron_scheduler` 文档、核心代码与运行日志的问答整理，用于复习。

---

## 目录

1. [章节定位与核心问题](#1-章节定位与核心问题)
2. [整体架构](#2-整体架构)
3. [CronJob 字段速查](#3-cronjob-字段速查)
4. [Cron 表达式](#4-cron-表达式)
5. [核心函数 `poll_due_jobs` 解析](#5-核心函数-poll_due_jobs-解析)
6. [关键字段 `minute_marker` 与 `last_fired`](#6-关键字段-minute_marker-与-last_fired)
7. [`_enqueue_due_job` 中的“保存”位置](#7-_enqueue_due_job-中的保存位置)
8. [持久化与交付语义](#8-持久化与交付语义)
9. [运行边界](#9-运行边界)
10. [运行日志全链路分析](#10-运行日志全链路分析)
11. [复习自测题](#11-复习自测题)

---

## 1. 章节定位与核心问题

S12 在 S04 的五个基础工具和 Hooks 之上，增加了一个**进程内 Cron 调度器**。

**要解决的问题：**

- 前面的章节解决了“命令怎么执行”“耗时命令怎么后台跑”，但没有解决“**工作应该在什么时间开始**”。
- 对于“每天早上 9 点跑测试”“每 30 分钟检查 CI 状态”这类请求，如果只靠 Agent Loop，用户每次到点都要重新发 prompt。
- Harness 需要：保存任务和执行时间 → 持续检查当前时间 → 到点把 prompt 放入队列 → Agent 空闲时交给 Agent Loop。

**新增工具：**

- `schedule_cron`
- `list_crons`
- `cancel_cron`

**不包含 S11 的后台命令机制**，因为这里传递的是“待执行的 prompt”，不是后台命令的执行结果。

---

## 2. 整体架构

```text
调度线程（每秒）
   └─ poll_due_jobs(now)
        ├─ 生成 minute_marker
        ├─ 加 cron_lock
        ├─ 遍历 scheduled_jobs 快照
        │    ├─ 跳过 pending_delivery / 本分钟已触发
        │    ├─ cron_matches(job.cron, now)?
        │    └─ _enqueue_due_job(job, minute_marker)
        └─ 释放锁
                    │
                    ▼
              cron_queue（内存队列）
                    │
                    ▼
队列处理线程 queue_processor_loop()
   └─ 等 agent_lock 可用
        └─ run_agent_turn_locked()
             └─ consume_cron_queue()
                  └─ 追加消息 "[Scheduled] {prompt}"
```

**关键设计：**

- 调度线程只负责“判断时间是否匹配、是否该入队”；
- 队列处理线程只负责“在 Agent 空闲时消费队列”；
- 两者通过 `cron_queue` 解耦，通过 `cron_lock` / `agent_lock` 保证并发安全。

---

## 3. CronJob 字段速查

```python
@dataclass
class CronJob:
    id: str
    cron: str
    prompt: str
    recurring: bool
    durable: bool
    pending_delivery: bool = False
    last_fired: str | None = None
```

| 字段 | 作用 |
|---|---|
| `id` | 任务唯一标识，用于取消 |
| `cron` | 决定何时触发 |
| `prompt` | 触发后交给 Agent 的任务 |
| `recurring` | 是否周期任务 |
| `durable` | 是否持久化到 `.scheduled_tasks.json` |
| `pending_delivery` | 已到期但尚未被模型接收，防重复入队 |
| `last_fired` | 最近一次触发所在的分钟标记，防同分钟重复触发 |

---

## 4. Cron 表达式

五段式：

```text
分钟  小时  日  月  星期
```

| 表达式 | 含义 |
|---|---|
| `* * * * *` | 每分钟 |
| `0 9 * * *` | 每天 09:00 |
| `*/5 * * * *` | 每 5 分钟 |
| `0 9 * * 1-5` | 工作日 09:00 |

**支持语法：**

- `*`
- `*/N`
- `N`
- `N-M`
- `N,M,...`

保存前调用 `validate_cron()`，拒绝字段数量或取值范围不正确的表达式。

---

## 5. 核心函数 `poll_due_jobs` 解析

```python
def poll_due_jobs(moment: datetime):
    minute_marker = moment.strftime("%Y-%m-%d %H:%M")
    with cron_lock:
        for job in list(scheduled_jobs.values()):
            if job.pending_delivery or job.last_fired == minute_marker:
                continue
            if cron_matches(job.cron, moment):
                _enqueue_due_job(job, minute_marker)
```

**职责：** 调度线程的“到期筛选器”。它只判断“该不该触发”，不处理“触发失败怎么办”。

**逐行要点：**

| 代码 | 作用 |
|---|---|
| `minute_marker = moment.strftime("%Y-%m-%d %H:%M")` | 把秒级时间归一化为分钟标识 |
| `with cron_lock:` | 保护 `scheduled_jobs` 共享字典 |
| `list(scheduled_jobs.values())` | 快照遍历，避免遍历中字典被修改出错 |
| `job.pending_delivery` | 已入队未交付，跳过 |
| `job.last_fired == minute_marker` | 本分钟已触发，跳过 |
| `cron_matches(job.cron, moment)` | 判断当前时间是否匹配表达式 |
| `_enqueue_due_job(job, minute_marker)` | 交给入队函数完成状态保存和入队 |

**为什么不在遍历时直接入队？**

入队涉及状态修改和持久化，可能失败。把这段逻辑收敛到 `_enqueue_due_job()` 里，让 `poll_due_jobs` 保持简单。

**为什么用 `minute_marker` 而不是直接比较 datetime？**

Cron 精度是分钟，轮询是秒级。直接比较完整 datetime，同一分钟内的不同秒会被当成不同时间点，去重失效。

---

## 6. 关键字段 `minute_marker` 与 `last_fired`

### 6.1 `minute_marker` 的作用

**定义：** 当前时间点精确到分钟的字符串标识，例如 `"2025-01-01 09:00"`。

**三个用途：**

1. **与 `last_fired` 比较，实现同分钟去重**；
2. **作为 `last_fired` 的写入值**；
3. **统一“这一分钟”的表示**，保证判断和记录用的是同一个值。

**为什么需要它：** `moment` 带秒甚至微秒，每秒都在变；Cron 语义是分钟级匹配，去重也应该是分钟级去重。

### 6.2 `last_fired` 的作用

**定义：** 记录该任务最近一次被调度器判定“到期并入队”的分钟标记。

**核心作用：防止同一任务在同一分钟内被重复触发。**

```text
09:00:01 轮询 → 匹配 → 入队 → last_fired = "…09:00"
09:00:02 轮询 → 匹配，但 last_fired == minute_marker → 跳过
09:00:03 轮询 → 跳过
…
09:01:00 轮询 → minute_marker 变为 "…09:01"，才可能再次触发
```

**与 `pending_delivery` 的分工：**

| 字段 | 防什么 |
|---|---|
| `pending_delivery` | 已到期入队但尚未被模型接收，防止再次入队 |
| `last_fired` | 同一分钟内调度线程多次轮询，防止重复匹配 |

**生命周期：**

- 首次触发前：`last_fired = None`
- 到期入队时：写入当前 `minute_marker`
- 周期任务成功交付后：清除 `pending_delivery`，保留 `last_fired`
- 一次性任务成功交付后：任务删除，`last_fired` 随任务消失

**注意：** `last_fired` 是去重和记录手段，不是 exactly-once 保证。文档明确采用**至少一次交付**。

---

## 7. `_enqueue_due_job` 中的“保存”位置

“保存”分两层：

### 7.1 内存中的对象状态（所有任务）

```python
job.pending_delivery = True
job.last_fired = minute_marker
```

因为 `poll_due_jobs()` 在 `cron_lock` 内调用 `_enqueue_due_job()`，这次内存修改对调度线程和工具调用可见。

### 7.2 持久化到磁盘（仅 `durable=True`）

写回 `.scheduled_tasks.json`，使用临时文件 + `os.replace()` 原子替换。

### 7.3 结构示意

```python
def _enqueue_due_job(job, minute_marker):
    old_pending = job.pending_delivery
    old_last_fired = job.last_fired

    job.pending_delivery = True
    job.last_fired = minute_marker

    try:
        if job.durable:
            _persist_jobs()          # 写临时文件 + os.replace()
    except Exception:
        job.pending_delivery = old_pending
        job.last_fired = old_last_fired
        return

    cron_queue.put(job)              # 保存成功后才入队
```

### 7.4 为什么必须先保存再入队

```text
先保存状态  →  再放入内存队列
```

如果先入队再保存，可能出现：队列处理线程已经取到任务并开始执行，但状态还没落盘或持久化失败，进程崩溃后状态不一致。

**先保存的意义：** 只有状态已经成功记录（内存 + 必要时磁盘），任务才允许进入队列。持久化失败时回滚且不入队。

---

## 8. 持久化与交付语义

### 8.1 持久化边界

| 模式 | 保存位置 | 进程重启后 |
|---|---|---|
| `durable=True` | `.scheduled_tasks.json` | 重新加载 |
| `durable=False` | 内存 | 消失 |

### 8.2 交付语义

**至少一次交付（at-least-once）：**

- 进程若在模型接收 prompt 后、确认状态写回前退出，同一任务可能在重启后再次交付。
- `last_fired` 和 `pending_delivery` 是去重手段，但不是严格的 exactly-once 保证。

### 8.3 重启行为

- 只恢复任务定义，**不补跑停机期间错过的时间点**；
- 如果重启后当前分钟仍然匹配，会正常触发。

---

## 9. 运行边界

- 调度器使用 Agent 进程的**本地时间**；
- Agent 进程关闭后，调度线程也停止；`durable` 只保留任务定义；
- 重启时只恢复任务，不补跑错过的时间点；
- 定时回合运行在队列处理线程中，**需要交互确认的工具调用会被拒绝**，不会与主终端同时读取输入；
- 调度线程和队列处理线程只在运行 CLI 时启动，**导入 `code.py` 不会启动后台线程**。

**如果需要 Agent 关闭时仍按时执行任务**，应使用系统 crontab、systemd timer 或其他外部调度服务。

---

## 10. 运行日志全链路分析

### 10.1 第一阶段：注册任务

```text
s12 >> Schedule "run date" every 2 minutes and keep it after restart.
[HOOK] UserPromptSubmit
[HOOK] list_crons([])
[HOOK] bash(['date /t & time /t'])
[HOOK] schedule_cron(['*/2 * * * *', 'run date'])
  [cron] scheduled cron_7fd1d9df: */2 * * * * -> run date
```

模型做了三件事：

1. `list_crons([])`：查现有任务，确认无冲突；
2. `bash(['date /t & time /t'])`：获取当前本地时间，用于解释下次运行时间；
3. `schedule_cron(...)`：注册任务，`durable=True`。

**注意：** `list_crons([])` 里的 `[]` 是**工具调用参数**（空参数），不是返回结果。

### 10.2 第二阶段：立即到期

```text
  [cron] due cron_7fd1d9df: run date
[HOOK] list_crons([])
[HOOK] Stop: session used 4 tool calls
```

**为什么刚注册就 due？**

当前时间 10:50，`10` 是偶数，`*/2` 在当前分钟就匹配。调度线程轮询时：

- `pending_delivery` 为 False；
- `last_fired` 为 None，不等于 `"…10:50"`；
- `cron_matches` 为 True。

于是立即入队。**调度器不关心任务是“刚注册”还是“早就存在”，只看当前时间是否匹配、本分钟是否已触发。**

### 10.3 第三阶段：交付并执行

```text
s12 >>   [cron] delivered cron_7fd1d9df: run date
[HOOK] bash(['date /t & time /t'])
[HOOK] bash(['date'])
```

`delivered` 表示队列处理线程在 Agent 空闲时消费了队列，把 `[Scheduled] run date` 作为新用户消息追加，启动了一轮 Agent Loop。

这一轮被 `^C` 打断，没有看到最终回答和 `Stop`。

### 10.4 第四阶段：重启恢复

```text
PS E:\learn-claude-code> python s12_cron_scheduler/code.py
  [cron] loaded 1 durable job(s)
s12 >>   [cron] due cron_7fd1d9df: run date
  [cron] delivered cron_7fd1d9df: run date
[HOOK] bash(['date /t & time /t'])
[HOOK] Stop: session used 1 tool calls
```

**三件事：**

1. **加载 durable 任务**：`loaded 1 durable job(s)`，证明 `durable=True` 生效；
2. **重启后再次 due**：`last_fired` 恢复的是上一次入队时的分钟标记（10:50），当前分钟不等于它，且 `cron_matches` 匹配，所以再次触发；
3. **再次交付并执行**：这次跑到了 `Stop`，Agent Loop 正常完成。

**为什么重启后立即 due 不是 bug？**

Cron 语义是“每个匹配的分钟都应该触发一次”。重启不补跑停机期间错过的分钟，但当前分钟如果匹配，就正常触发。真正需要避免的是**同一分钟重复入队**，这由 `last_fired == minute_marker` 和 `pending_delivery` 保证。

### 10.5 日志中体现的“至少一次交付”

第一次会话在 `delivered` 之后被 `^C` 中断，第二次启动又交付了一次。如果第一次的 `pending_delivery` 清除状态没有及时写回，重启后就可能重复交付。这正是文档说的**至少一次交付**边界。

---

## 11. 复习自测题

1. **S12 解决的核心问题是什么？**  
   让 Agent 能在指定时间自动开始一轮任务，而不是每次由用户到点手动发 prompt。

2. **`poll_due_jobs` 和 `_enqueue_due_job` 的职责如何划分？**  
   `poll_due_jobs` 只筛选“该不该触发”；`_enqueue_due_job` 负责状态保存、持久化、入队和失败回滚。

3. **`minute_marker` 和 `last_fired` 分别解决什么问题？**  
   `minute_marker` 把秒级时间归一化为分钟标识；`last_fired` 记录最近触发分钟，用于同分钟去重。

4. **`pending_delivery` 和 `last_fired` 的去重有什么区别？**  
   `pending_delivery` 防“已入队未交付”的重复；`last_fired` 防“同一分钟内多次轮询”的重复。

5. **为什么必须先保存状态再入队？**  
   保证队列处理线程不会看到一个状态未落盘的任务；持久化失败时回滚且不入队。

6. **`durable=True` 和 `durable=False` 的区别？**  
   `durable=True` 写入 `.scheduled_tasks.json`，重启后恢复；`durable=False` 只在内存，进程退出即消失。

7. **为什么重启后任务可能立即再次 due？**  
   当前分钟匹配、且 `last_fired` 不等于当前 `minute_marker`，Cron 语义要求每个匹配分钟触发一次。

8. **“至少一次交付”是什么意思？**  
   进程在模型接收 prompt 后、确认状态写回前退出，同一任务可能在重启后再次交付；不是 exactly-once。

9. **调度器能否在 Agent 进程关闭后继续执行任务？**  
   不能。`durable` 只保留任务定义；需要外部调度服务（crontab、systemd timer 等）。

10. **为什么定时回合中需要交互确认的工具调用会被拒绝？**  
    定时回合运行在队列处理线程中，不能与主终端同时读取输入。

---

## 一句话总结

S12 用一个**进程内 Cron 调度器**实现了“按时间启动 Agent 任务”：调度线程每秒用 `poll_due_jobs` 做分钟级匹配和去重，`_enqueue_due_job` 先保存 `pending_delivery` / `last_fired`（必要时持久化）再入队，队列处理线程在 Agent 空闲时交付 prompt。`durable` 负责重启恢复，交付语义是至少一次，调度器不补跑停机期间错过的时间点。