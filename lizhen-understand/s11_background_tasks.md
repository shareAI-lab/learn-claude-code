# s11 Background Tasks 复盘笔记

> 基于 `s11_background_tasks/README.zh.md` 与三次实际运行日志整理，用于复盘后台任务机制、设计动机与运行表现。

---

## 0. 一句话总结

**慢操作放后台，Agent Loop 继续运行**：当前工具调用先返回占位 `tool_result`（含 `bg_id`），后台线程执行命令；后续轮次在调用 LLM 前收集已完成结果，以 `<task_notification>` 注入对话。后台结果**不会主动唤醒 Agent**。

---

## 1. 核心机制速览

| 机制 | 说明 |
|---|---|
| 触发条件 | `tool_name == "bash"` 且 `run_in_background is True`，**显式请求**，不靠关键词猜测 |
| 启动 | `BackgroundManager.start()` 登记任务、开 daemon 线程、**立即返回 `bg_id`** |
| 占位结果 | 当前 tool call 立刻返回 `[Background task bg_xxxx started]`，结清 `tool_use`/`tool_result` 协议债 |
| 后台执行 | `_run()` 在 daemon 线程执行命令；退出码 0 → `completed`，非零/异常 → `failed` |
| 结果存储 | 格式化后写入 `results[task_id]`，`task_id` 追加到 `_ready` 完成队列；用 `Lock` 保护共享状态 |
| 结果收集 | 每次调用 LLM 前执行 `inject_background_results()`，从 `_ready` 取结果 |
| 通知格式 | `<task_notification>`，**不复用原始 `tool_use_id`**；一个 `tool_use` 仍只对应一个 `tool_result` |
| 生命周期 | Shell 在独立进程组启动；完成/超时/Agent 退出时清理进程组，**但不是沙箱** |
| 唤醒行为 | 后台完成**不主动触发 LLM 调用**，只写队列；下次 Loop 走到收集点才可见 |

### 关键代码骨架

```python
def should_run_background(tool_name: str, tool_input: dict) -> bool:
    return tool_name == "bash" and tool_input.get("run_in_background") is True

class BackgroundManager:
    def __init__(self):
        self.tasks = {}
        self.results = {}
        self._ready = []
        self._lock = threading.Lock()

    def start(self, block) -> str:
        # 登记任务 -> 启动 daemon 线程 -> 立即返回 bg_id
        ...

    def _run(self, task_id, command):
        output, exit_code = _run_bash_process(command)
        status = "completed" if exit_code == 0 else "failed"
        with self._lock:
            self.tasks[task_id]["status"] = status
            self.results[task_id] = _format_bash_result(output, exit_code)
            self._ready.append(task_id)

while True:
    inject_background_results(messages)   # 每次 LLM 调用前收集
    response = client.messages.create(...)
```

---

## 2. Q&A 复盘

### Q1：这篇 s11 文档讲了什么？

**A：** s11 解决“慢 Bash 命令阻塞 Agent Loop”的问题。

- 同步执行时，`npm install`、完整测试、构建等几分钟的命令会让整个 Loop 卡住；
- s11 改为：模型显式传 `run_in_background=true` → 后台线程执行 → 当前调用先返回占位 `tool_result` → 后续轮次收集完成结果；
- 核心设计：**显式后台请求、占位返回、后续轮次注入 `<task_notification>`、保持 `tool_use`/`tool_result` 配对**；
- 通知不复用原始 `tool_use_id`，后台完成结果作为独立事件加入对话。

---

### Q2：`BackgroundManager` 保存任务状态和完成队列，具体是什么意思？

**A：** 它相当于“后台任务登记处 + 结果收发室”。

内部维护：

```python
self.tasks = {}      # task_id -> 任务信息/状态
self.results = {}    # task_id -> 格式化后的输出
self._ready = []     # 已完成、待取走的 task_id 列表
self._lock = threading.Lock()
```

- `start()`：生成 `bg_id`、登记任务、开 daemon 线程、立即返回；
- `_run()`：后台线程真正执行命令；按退出码标记 `completed`/`failed`；加锁写入 `tasks`、`results`、`_ready`；
- 锁的作用：主线程 `collect()` 读、后台线程 `_run()` 写，避免并发读写共享数据出错；
- daemon 线程：主程序退出时自动结束，不阻止程序退出。

---

### Q3：后台只能同时执行一个任务吗？

**A：不是。** 每次 `start()` 都新开一个 daemon 线程，`tasks`/`results` 按 `task_id` 索引，`_ready` 是列表，天然支持多任务并存。

日志证据：`bg_0002` 与 `bg_0003` 先后存在；`bg_0003` 跨轮收集时 `bg_0004` 又启动。

但注意：**文档没有展示线程池、最大并发数、限流机制**。实现上是“来一个任务开一个线程”，大量任务会创建大量线程，资源开销由 Python 线程模型承担。不能从文档断定有并发上限或并发保护。

---

### Q4：`start()` 立刻返回 `bg_0002`，返回给谁？为什么要立刻返回？

**A：返回给 `execute_tool()`，最终作为占位 `tool_result` 回给 LLM。**

调用链：

```text
LLM tool_use → execute_tool() → start_background_task() → BackgroundManager.start()
                                                              │ 返回 bg_0002
                                                              ▼
execute_tool 格式化为 "[Background task bg_0002 started]"
                                                              │
                                                              ▼
                                       作为该 tool_use 的 tool_result 写回 messages
                                                              │
                                                              ▼
                                              下一次 LLM 调用时 LLM 看到占位结果
```

**必须立刻返回的原因：**

1. **协议要求**：每个 `tool_use` 下一轮必须有对应 `tool_result`，否则请求报错；
2. **同步 Loop 不能阻塞**：`execute_tool()` 不返回，主线程就停住，后台机制失效；
3. **同响应可能有多个 tool_use**：一个慢命令卡住，后续 `read_file`、`glob` 都无法执行；
4. **消息历史发出去改不了**：不能“稍后补” `tool_result`，必须构造下一轮请求时就完整。

**为什么返回 id 而不是空字符串：**

- 作为 `collect()` 取回结果的钥匙；
- 让 LLM 知道“有任务在跑、以后会汇报”；
- 日志/调试可区分不同任务。

---

### Q5：为什么要“占位”？

**A：占位是协议 + 同步模型 + 线性消息历史共同逼出来的唯一可行解。**

三层约束：

1. **协议层**：`tool_use` 必须立刻配对 `tool_result`，API 不会替你等后台线程；
2. **控制流层**：`execute_tool() -> str` 是同步函数，必须有返回值，不能阻塞到命令结束；
3. **历史层**：`messages` 只追加，assistant 消息发出后无法回改，`tool_result` 必须现在填。

其他方案为何不可行：

| 方案 | 问题 |
|---|---|
| 不返回 | 协议报错 |
| 阻塞等命令结束 | 退回同步执行 |
| 返回空字符串 | LLM 不知道发生什么，且无法对应结果 |
| 延后补 `tool_result` | 消息历史已发出，无法回改 |
| 后台完成后伪造 `tool_use`/`tool_result` | 污染对话，与真实调用对不上 |

**占位内容写 `started` 而不是 `completed`**：让 LLM 明确“任务已启动、结果还没有、以后会以通知形式到达”，避免误以为已完成或重复发起。

**占位与 `<task_notification>` 是两件事：**

| | 占位 `tool_result` | `<task_notification>` |
|---|---|---|
| 时机 | 启动任务时立刻 | 后续轮次、任务完成后 |
| 对象 | 回应原始 `tool_use` | 独立事件，不复用 `tool_use_id` |
| 内容 | `[Background task bg_xxxx started]` | 真实输出/错误 |
| 作用 | 结清协议债，让 Loop 继续 | 传递真实结果，驱动决策 |

占位不是“假装完成”，而是**把一次工具调用拆成“配对”和“结果”两个事件**。

---

### Q6：什么叫“后台结果不会主动唤醒 Agent”？

**A：后台线程跑完只把结果写进 `_ready` 队列，不会自己触发 LLM 调用。**

“主动唤醒”指：后台完成即自动发起一次新的 LLM 调用，不管用户有没有输入、Loop 有没有在跑。s11 **不这样做**。

实际行为：

```python
while True:
    inject_background_results(messages)   # 只有走到这里才取结果
    response = client.messages.create(...)
```

**准确说法：后台结果会在“下一次 LLM 调用之前”被收集；下一次 LLM 调用可能来自：**

- 用户新输入；
- 同一 Turn 内上一个工具结果回来后继续 Loop。

所以“不主动唤醒”**不等于**“必须等用户发新消息”。一个 Turn 内可能有多次 LLM 调用，每次调用前都会收集。

三种情况：

| 场景 | 是否收集 |
|---|---|
| 后台任务在同一 Turn 内完成 | ✅ 下次工具往返、调 LLM 前收集 |
| Turn 结束时未完成，用户又输入 | ✅ 新一轮第一次 LLM 调用前收集 |
| 任务完成但用户不再输入、Loop 已停 | ❌ 一直躺在 `_ready`，不会自己冒出来 |

**为什么不做主动唤醒：** 避免并发调 LLM、消息历史错乱、节奏失控、实现复杂度暴涨。s11 选择“后台只写队列，主线程在固定位置顺手收集”，简单、无并发、可预测。

---

## 3. 三次运行日志验证

### 3.1 pip list：成功但通知截断

```text
[HOOK] bash(['pip list', True])
  [background] started bg_0001: pip list
[HOOK] glob(['**/*.py'])
...
[background] collected bg_0001: completed
[HOOK] bash(['pip list'])   ← 前台重跑
```

- 验证：显式后台、立即返回、主线程继续 `glob`、下一轮收集；
- 问题：`<task_notification>` 摘要被截断（停在 `lxml`），Agent 前台重跑拿完整结果；
- 启示：**快命令不该放后台**；长输出通知截断会导致重复执行。

### 3.2 npm install：失败结果驱动纠正

```text
[HOOK] bash(['npm install', True])
  [background] started bg_0002: npm install
[HOOK] read_file(['package.json'])
[HOOK] glob(['**/package.json'])
[HOOK] bash(['cd /d ...\\web && npm install', True])
  [background] started bg_0003: ...
  [background] collected bg_0002: failed
```

- 验证：后台与同步工具并行、多后台任务并存、**同一 Turn 内收集失败结果**；
- 失败原因：根目录没有 `package.json`（ENOENT）；
- Agent 读懂错误、定位 `web/package.json`、换路径重跑 `bg_0003`；
- 启示：**失败也是有效结果**；短错误信息不易被截断，比长成功输出更可靠。

### 3.3 sleep + 列 Markdown：结果驱动延迟决策

```text
[background] collected bg_0003: completed   ← 跨轮收集
[HOOK] bash(['ping -n 6 127.0.0.1 >nul', True])
  [background] started bg_0004: ...
[HOOK] bash(['dir /s /b *.md | findstr /v /i "node_modules"'])
[HOOK] Stop
```

- `bg_0003` 是上一轮 npm install，**跨 Turn 收集**；
- `bg_0004` 模拟 5 秒 sleep，Turn 结束时仍在后台跑，**跨 Stop 存活**；
- Agent 因 `bg_0003` 已装 157 个包、`web/node_modules` 会有大量 `.md`，**主动改用 `dir + findstr` 排除**，而不是 glob；
- 启示：后台结果不只是直接答案，还会**改变 Agent 对环境认知，影响后续工具选择**（延迟决策）。

### 三份日志对照

| 日志 | 后台结果作用 | 收集时机 | 关键启示 |
|---|---|---|---|
| pip list | 直接答案（被截断） | 下一轮 | 快命令别放后台；长输出会截断 |
| npm install | 错误纠正 | 同一 Turn 内 | 失败结果同样被收集并驱动调整 |
| sleep + md | 延迟决策 | 跨 Turn / 跨 Stop | 结果改变环境认知，影响工具选择 |

---

## 4. 易错点与关键结论

1. **后台不是“单通道”**：每个 `start()` 开一个 daemon 线程，可多任务并行；但文档未展示线程池/并发上限。
2. **`start()` 返回的 `bg_id` 是内外两用句柄**：对外作为占位 `tool_result` 给 LLM，对内作为 `collect()` 取结果的键。
3. **占位不是“假结果”**：它是协议债的结清方式，把一次工具调用拆成“配对事件”和“结果事件”。
4. **`<task_notification>` 不复用 `tool_use_id`**：原始 tool call 已用占位回复，一个 `tool_use` 仍只对应一个 `tool_result`。
5. **收集触发点是“每次 LLM 调用前”**，不是“每个用户输入一次”；同一 Turn 内工具往返也会触发收集。
6. **不主动唤醒 ≠ 必须等用户输入**：Turn 内多次 LLM 调用也能收集；但 Loop 停了，结果就一直躺着。
7. **失败也是结果**：`failed` 状态同样进 `results`/`_ready`，短错误信息通常不被截断。
8. **通知截断是真实代价**：长输出成功任务可能迫使 Agent 前台重跑，后台反而更慢。
9. **进程组清理不是沙箱**：只是生命周期清理，另建 session 的进程仍可能离开进程组。
10. **用对场景**：后台适合分钟级命令（安装、完整测试、构建），毫秒级命令放后台收益接近零。

---

## 5. 复盘自测

1. 为什么 `tool_use` 必须立刻有 `tool_result`？如果后台任务没完成，有哪几种处理方式，为什么只有占位可行？
2. `start()` 返回的 `bg_id` 在代码里经过哪些层，最终谁看到它？
3. `collect()` 在什么时机被调用？同一 Turn 内会调用几次？
4. 后台任务完成后为什么不会自动触发 LLM 调用？如果要做主动唤醒，会引入哪些问题？
5. 三份日志分别验证了后台结果的哪三种用法？各自暴露了什么代价？
6. 占位 `tool_result` 和 `<task_notification>` 在协议上分别承担什么职责？为什么通知不能复用 `tool_use_id`？

---

## 6. 一页纸记忆版

```text
显式 run_in_background=true
        │
        ▼
start() 登记 + 开 daemon 线程 + 立刻返回 bg_id
        │
        ▼
占位 tool_result: "[Background task bg_xxxx started]"  → 结清协议债，Loop 继续
        │
        ▼
后台线程 _run()：执行命令 → completed/failed → 加锁写 results/_ready
        │
        ▼
下次 LLM 调用前 inject_background_results() → 从 _ready 取 → <task_notification>
        │
        ▼
LLM 看到真实结果 → 直接回答 / 纠错 / 延迟决策
```

> **核心：占位负责“配对”，通知负责“结果”；后台只写队列，不主动敲门；收集发生在每次 LLM 调用前。**