# 第 54 课（应用课）：把从零写的 Client 连到 Floo 远程 MCP Server

上一课：[回归比较与能力收益验证](53-regression-comparison.md) · [教程总览](README.md) · 下一课：暂无（应用课，不新增运行时版本）

代码快照：`v0.46` · 相邻差异：`v0.45..v0.46`

本课命令使用 Bash/zsh。下面的代码链接和示例都对应 `v0.46`，也就是第 46 课引入受限 HTTP MCP 的那个版本。本课不新增运行时代码，也不对应新的版本 tag；它只把已有的 HTTP Client 用到一个真实的远程 Server 上。新的版本 tag 仍由维护者手动建立，读者不需要为本课创建 tag。

## 本课目标

前面几课的 MCP Server 都是本机或示例 Server，工具也多是回声一类的演示工具。本课换一个真实目标：Floo 是一个让 Agent 构建并运行生产 Web 应用的平台，提供托管、Postgres 数据库、面向人和 Agent 的登录、定时任务、文件存储、密钥和日志；它的 MCP Server 已经上线，地址是 `https://api.getfloo.com/mcp`，使用 Streamable HTTP 传输（即用 HTTP 请求承载 MCP 消息的一种方式），并提供 `list_orgs`、`list_apps`、`create_app`、`plan_deploy`、`list_deploys`、`get_logs`、`set_env_var` 等约 40 个工具。Floo 的 MCP 说明见 <https://getfloo.com/docs/guides/mcp>。

读完本课，你应能自己在本地配置里写下一个 Floo 条目，用独立 MCP 命令列出它的工具目录，在确认后调用一个只读工具，并说清楚第 46 课的受限 HTTP Client 在这里能做什么、不能做什么。

## 上一版的问题

第 46 课的示例配置里只有一个占位地址 `https://mcp.example.invalid/mcp`。占位地址能说明字段怎么写，却不能回答读者真正会问的问题：换成一个真的远程 Server，握手顺序变不变，密钥放哪里，带副作用的部署工具会不会被 Agent 直接执行。本课就用 Floo 回答这三个问题。

## 前置条件与版本切换

只需要基础 Python、终端和 Git，并建议先读第 43、44、46 课：43 课讲独立 Client 的会话顺序，44 课讲 MCP Tool 怎样经过权限检查进入 Agent，46 课讲 HTTP 传输和它的限制。另外需要一个 Floo 账号和一枚 Floo API 密钥（下文写作 `FLOO_KEY`，在 Floo 中创建后只保存在本地）。

本课的 MCP HTTP 代码来自 `v0.46`，先查看它相对上一版的变化，再切到该代码：

```bash
git checkout v0.45
git diff --stat v0.45..v0.46
git checkout v0.46
```

阅读完毕后，用 `git checkout -` 返回切换前所在的分支。注意：如果你的本地分支已经包含比 `v0.46` 更新的 MCP 代码，配置字段和命令与本课写法一致，可以直接在该分支上按本课配置，不必为了应用课回退正在使用的版本。

## 新增与改动文件

本课不改运行时源码，只新增这一篇应用课，并在配置模板里补一个可照抄的 Floo 示例条目。

| 文件 | 变化 | 作用 |
|---|---|---|
| `docs/tutorials/54-floo-remote-mcp.md` | 新增 | 本课正文：配置、列目录、调用工具和边界。 |
| `src/mini_agent/config_example.py` | 注释示例 | 在已有的 `remote-demo` HTTP 示例旁补一个 Floo 条目，字段与真实配置一一对应。 |

真实密钥只写进未被 Git 跟踪的 `src/mini_agent/config_local.py`；`config_example.py` 里永远只放占位值。

## 版本变更定位

本课没有新的运行时节点。图里要看清的只有一件事：Floo 只是替换了 HTTP 那一端的 Server，第 43 到 46 课已经建好的 Client、目录冻结和权限路径全部原样复用。

```text
[旧] 第 43-46 课已有：
[旧] config_local.py 的 MCP_SERVERS
  -> [旧] MCP Client（initialize -> notifications/initialized -> tools/list 后冻结目录）
  -> [旧] HttpTransport（只接受 application/json 回复）
  -> [旧] 示例或本机 HTTP Server

本课的应用方式：
[旧] config_local.py 的 MCP_SERVERS
  -> [旧] MCP Client（同一会话顺序，目录冻结规则不变）
  -> [旧] HttpTransport
  -> [+] Floo MCP Server（https://api.getfloo.com/mcp）
       ├─ [C] 独立命令 python -m mini_agent.mcp：列目录，每次 call 前人工确认
       ├─ [C] agent_enabled=True 时：Tool 经 PermissionGate 进入父 Agent
       └─ [B] Server 返回 text/event-stream、重定向或要求 OAuth 时，本版 Client 失败关闭
```

图例：`[旧]` 已有版本能力；`[+]` 本课新接的外部 Server；`[C]` 主要消费者；`[B]` 本课边界。

## 核心概念与数据结构

### 1. 配置条目：一个字典说清地址、密钥和是否进 Agent

问题：远程 Server 不在本机，Client 需要知道地址、怎样证明身份，以及这些工具要不要交给模型自行挑选。

直观解释：这些信息都写在 `MCP_SERVERS` 的一个字典里。把下面这段放进 `config_local.py`，并把占位值换成你自己的 Floo API 密钥，也就是你保存在环境变量 `FLOO_KEY` 中的那枚密钥的值。本项目的 HTTP 配置不做环境变量展开，所以要填密钥本身；这个文件已被 Git 忽略，密钥不会随代码提交。

```python
MCP_SERVERS = [{
    "alias": "floo",
    "transport": "http",
    "url": "https://api.getfloo.com/mcp",
    "headers": {"Authorization": "Bearer <你的 FLOO_KEY>"},
    "allow_loopback_http": False,
    "agent_enabled": True,
    "readonly_tools": [],
}]
```

这段配置改变了什么：`transport` 选 HTTP 而不是启动本机进程；`url` 必须是 HTTPS，明文 HTTP 只对显式允许的回环地址开放，所以 `allow_loopback_http` 在这里保持 `False`；`headers` 里的 `Authorization` 是 Floo 接受的 Bearer 密钥方式，Floo 同时也支持 OAuth，但本版 Client 明确不实现 OAuth，所以这里只用密钥这一条路；`agent_enabled=True` 表示这个 Server 的 Tool 可以进入父 Agent，默认 `False` 时它只能被下面的独立命令使用。

`readonly_tools` 先留空。Floo 的工具目录要等第一次 `tools/list` 后才能确认确切名字；只有名字被你亲眼在目录里核对过、且确实没有副作用的工具，例如 `list_orgs`、`list_apps`，才值得逐个填进这个列表。填写只会把权限分类降为只读，调用前仍要经过授权；部署类工具永远不要填进去。

### 2. 先列目录，再调用：会话顺序和以前完全一样

问题：远程 Server 的工具不能凭文档猜，名字或参数写错都会让调用失败。

直观解释：先用独立命令列出冻结后的工具目录。冻结是指 Client 在握手后完整读完所有分页的 `tools/list`，运行中不再刷新；你看到的目录就是这次会话能用的全部工具。

```bash
PYTHONPATH=src python -m mini_agent.mcp floo list
```

应观察到一份 JSON 形式的工具清单，里面应出现 `list_orgs`、`list_apps`、`create_app`、`plan_deploy`、`list_deploys`、`get_logs`、`set_env_var` 等名字。如果清单里没有某个工具，后面的调用就不要写它，以这份实时目录为准。

再调用一个没有副作用的工具。独立命令每次发送 `tools/call` 前都会要求你在交互式终端里明确确认，并完整展示参数；无法完整展示时它会拒绝发送。

```bash
PYTHONPATH=src python -m mini_agent.mcp floo call list_orgs '{}'
PYTHONPATH=src python -m mini_agent.mcp floo call list_apps '{}'
```

`list_apps` 的参数以目录中该工具声明的参数结构为准；如果它要求组织或应用标识，先从 `list_orgs` 的结果里取真实值再调用，不要编造标识。

### 3. 部署工具是普通 MCP Tool，不是后门

调用部署相关工具时走的是同一条路。例如在独立命令里先让 Floo 给出部署计划：

```bash
PYTHONPATH=src python -m mini_agent.mcp floo call plan_deploy '<按目录中声明的参数填写的 JSON 对象>'
```

当 `agent_enabled=True` 且你运行父 Agent 时，模型可以请求这些 Tool，但每个请求仍要经过第 44 课的执行与权限路径：默认按可能有副作用处理，权限默认是询问（`ask`），你拒绝就不会执行。`create_app`、`plan_deploy`、`set_env_var` 这类会改变 Floo 侧状态的工具不要列入 `readonly_tools`，也不要因为 Server 是官方的就跳过确认。先用 `plan_deploy` 看计划，再决定是否让 Agent 真正创建或部署应用，这就是本课建议的顺序。

## 关键流程

```text
读 config_local.py（不启动任何 Server）
  -> HttpTransport 发 initialize，请求头带 Authorization: Bearer ...
  -> notifications/initialized
  -> tools/list 分页读完，目录冻结
  -> list 命令：展示目录，结束
  -> call 命令：展示工具名和完整参数 -> 你确认 -> tools/call -> 展示结果
                                      -> 你取消 -> 不发送，结束
  -> 失败路径：回复不是 application/json、出现重定向、401/403 或连接中断
               -> 连接标记失败并关闭，不自动重试这次调用
```

运行时应观察到：确认前没有任何 `tools/call` 被发出；认证失败时终端只给出有界的错误类别，不会把密钥或完整地址打印出来，因为配置里的 Header 按本地秘密处理，不进入错误信息、State 或会话记录。

## 实现拆解

本课用到的实现都在 `v0.46` 已经存在的模块里，没有为 Floo 写任何特殊分支：

- HTTP 发送与回复检查在 [mcp/http.py](https://github.com/liiiiiiiiil/agent-from-scratch/blob/v0.46/src/mini_agent/mcp/http.py)：它用标准库 `http.client` 发送 POST，请求头同时声明可接受 `application/json` 和 `text/event-stream`，但收到回复后只接受 `application/json` 内容类型，其余一律按协议错误关闭连接。
- 会话顺序和目录冻结在 [mcp/client.py](https://github.com/liiiiiiiiil/agent-from-scratch/blob/v0.46/src/mini_agent/mcp/client.py)：固定按 `initialize`、初始化完成通知、`tools/list`、`tools/call` 的顺序运行。
- 独立命令的确认逻辑在 [mcp/__main__.py](https://github.com/liiiiiiiiil/agent-from-scratch/blob/v0.46/src/mini_agent/mcp/__main__.py)：非交互终端、参数过长无法完整展示、或你未确认时，都不会发送 `tools/call`。
- 配置字段检查在 [config.py](https://github.com/liiiiiiiiil/agent-from-scratch/blob/v0.46/src/mini_agent/config.py)：导入配置不会启动或连接 Server，URL、Header 和 `agent_enabled` 都先过本地校验。

## 为什么这样设计

用一篇应用课而不是新造一个 Floo 专用客户端，是因为 Floo 没有要求任何私有协议：它就是一个标准的远程 MCP Server。复用已有 Client 能让读者把注意力放在真实问题上，也就是密钥保管、目录核对和副作用授权，而不是再学一套一次性代码。代价也很明确：本版 Client 的教学限制会原样带过来，下一节逐条列出；如果将来 Client 支持流式回复或 OAuth，这篇应用课的配置里只有认证一段需要跟着改。

## 设计边界

- 只接受 `application/json` 回复：Floo 的 Streamable HTTP 端点在收到本课请求后若返回 `text/event-stream`，本版 Client 会失败关闭，不会改用流式读取，也不会自动重试已经发出的调用。先用 `list` 命令验证你当前网络下拿到的是 JSON 回复，再做后面的调用。
- 不实现 OAuth、重定向和服务端主动请求：Floo 文档里的 OAuth 登录方式在本课用不上，本课只用 Bearer 密钥。
- 密钥只放本地：真实 `FLOO_KEY` 只写进未跟踪的 `config_local.py`，不写进教程、示例、会话文件或提交记录；怀疑泄露时应在 Floo 侧直接轮换密钥。
- 部署是有副作用的真实操作：`create_app`、`plan_deploy`、`set_env_var` 会改变你 Floo 账号下的真实应用。独立命令的人工确认和 Agent 路径的 PermissionGate 都不能跳过，子 Agent（Subagent）也拿不到 MCP Tool。
- 工具目录以实时结果为准：Floo 的工具数量和参数会演进，本课列出的名字是写作时的代表性例子；与 `list` 输出不一致时，以输出为准。

## 运行与观察

按顺序做完一遍，命令均使用 Bash/zsh：

```bash
PYTHONPATH=src python -m mini_agent.mcp floo list
PYTHONPATH=src python -m mini_agent.mcp floo call list_orgs '{}'
```

第一条应列出冻结的工具目录，证明握手、认证和分页读取都成功。第二条在你确认后才真正发出调用，返回你账号下的组织信息，证明 `tools/call` 这条路通了。之后再按目录里的参数结构尝试 `list_apps`、`list_deploys` 或 `plan_deploy`；任何一步出现认证失败或回复类型错误，都按上一节的边界处理，不要通过改配置绕过检查。

## 本版特性、下一课与代码索引

本课的收获是把已有能力接到一个真实系统上：同一套从零写的 MCP Client、同一套权限规则，现在可以列出并调用 Floo 的生产工具，从查看组织和应用，到为一次真实部署做计划。本课没有新增运行时特性，下一课仍待规划。

固定代码索引（均为 `v0.46`）：[mcp/http.py](https://github.com/liiiiiiiiil/agent-from-scratch/blob/v0.46/src/mini_agent/mcp/http.py)、[mcp/client.py](https://github.com/liiiiiiiiil/agent-from-scratch/blob/v0.46/src/mini_agent/mcp/client.py)、[mcp/__main__.py](https://github.com/liiiiiiiiil/agent-from-scratch/blob/v0.46/src/mini_agent/mcp/__main__.py)、[config.py](https://github.com/liiiiiiiiil/agent-from-scratch/blob/v0.46/src/mini_agent/config.py)。Floo 侧说明：<https://getfloo.com/docs/guides/mcp>。
