# MCP UI Bridge — implementation plan

Status: Proposal / not implemented
Date: 2026-12-02
Related reading: [Using Claude Code: The unreasonable effectiveness of HTML](summary.md)

## 1. Motivation

文章展示了 Agent 生成 HTML、Human 在浏览器交互、再复制反馈回 Agent 的方式。本方案是独立工程延伸：保留 Claude Code / Coding Agent 的 TUI，同时为当前任务提供按需生成的 Browser UI，使反馈自动返回发起请求的 Agent，而非手动 Copy & Paste 或模拟键盘输入。

**Product goal:** Agent-generated UI as a bidirectional tool, not a replacement for the terminal.

MVP 只支持单用户、单机和 SSH 转发；不依赖 groove、Herdr 或特定模型，不建设通用 Dashboard、云服务或独立 Agent frontend。Herdr 仅作为现有终端管理器。

## 2. User experience

1. Agent 分析任务，提出需要人类选择的候选方向，生成 UI 描述和 response schema。
2. Agent 调用 MCP Tool，终端出现打开浏览器的请求。
3. 用户打开页面，比较方案、调整参数，确认并提交。
4. Bridge 校验反馈，并把结构化结果交还原 Tool Call，或由 Agent 查询对应请求。
5. Agent 根据结果继续当前任务；拒绝、取消、超时都不得解释为批准。

例：GPU 优化时选择 Kernel / Communication / Scheduler，设置 GPU-hours 与约束。预计收益必须明确标注为估计值，不能伪装成测量结果。UI 本身不启动 GPU 实验。

**Seamless 的验收含义：** 可以需要一次打开浏览器的明确确认，但不需要复制 JSON、粘贴 Prompt、切换 Session 或向 PTY 注入命令。是否能自动恢复等待中的 turn 取决于 Host 的实际协议行为，需实测。

## 3. Architecture

```text
Claude Code / other MCP-capable TUI
          | MCP tool request / tool result
          v
+---------------------------+
| MCP UI Bridge             |
| - MCP adapter             |
| - Request manager         |
| - HTTP server             |
| - Schema validation       |
+---------------------------+
          | GET page / POST decision
          v
Browser: trusted host + task-specific interactive view
```

四个核心组件：MCP Server、HTTP Server、Browser、Request Manager。MVP 推荐 TypeScript / Node.js + 官方 MCP SDK、JSON Schema validator、简单 HTML/CSS/JS；这是建议技术选型，不是固定要求。优先 stdio MCP，同进程启动 loopback HTTP listener；若要跨 Session 共享服务再考虑独立 daemon。

Markdown / JSON / JSONL 仍为 canonical data。HTML 是派生视图；反馈要包含请求 ID 和被审核的状态版本。Bridge 不拥有 Agent 的业务状态，不负责运行实验或授权资源。

## 4. Tool contract

建议的自定义接口（不是 Claude Code 内置 API）：

```typescript
type UiRequest = {
  request_id: string; // caller-generated unique id for retry
  title: string;
  view: { kind: "form"; spec: object }; // MVP: declarative UI
  response_schema: object; // constrained JSON Schema
  state_version?: string;
  timeout_seconds?: number;
};

type UiResult =
  | { status: "submitted"; request_id: string;
      state_version?: string; data: object }
  | { status: "declined" | "cancelled" | "expired";
      request_id: string };
```

- `show_ui(request): UiResult`：首选同步语义。使用 Host 支持的 elicitation 打开页面，验证完成后返回结果；实际是否维持同一 turn 必须验证。
- 兼容回退：`create_ui(request)` 返回 request_id 与浏览器入口；`get_ui_result(request_id)` 返回 pending 或最终结果。仅在 Host 支持且验证可用时使用 bounded wait / task notification；不假设 Agent 在一次普通 Tool Call 返回后会自动等待或唤醒。
- 如果 Host 无法自动恢复，明确告知用户在提交后回到原 Session 继续，不要求复制反馈内容。不能将此模式宣称为完全无缝。
- 相同 request_id、相同请求内容的重试返回已有请求；相同 ID 不同内容拒绝。Host/session ownership 由 Bridge 建立，不信任 Agent 传入的 session ID 作为授权依据。

示例反馈：

```json
{
  "status": "submitted",
  "request_id": "req-demo-01",
  "state_version": "3",
  "data": {
    "strategy": "communication",
    "budget_gpu_hours": 8,
    "constraints": ["preserve correctness"]
  }
}
```

业务方在执行前重新校验当前 state_version、预算、权限及约束。UI submit 不替代 Claude Code 的工具权限提示或组织审批。

## 5. Protocol integration

官方文档（2026-12-02 查阅）：
- [Claude Code MCP / Respond to MCP elicitation requests](https://code.claude.com/docs/en/mcp#respond-to-mcp-elicitation-requests)
- [MCP TypeScript SDK: Elicitation](https://ts.sdk.modelcontextprotocol.io/v2/servers/elicitation)
- [MCP Apps overview](https://apps.extensions.modelcontextprotocol.io/api/documents/overview.html)

Claude Code 文档说明 terminal 支持 Form 和 URL elicitation；能力因协议版本、客户端版本和连接方式而异。URL mode 用于浏览器带外交互；打开 URL 或收到 elicitation accept 不是业务反馈已经提交的证据。旧协议可用 completion notification 关联 elicitation ID；新协议的 input-required 流程和 SDK 行为可能不同，按实际协商的 revision 实现，而不是硬编码旧版消息。

Phase 0 必须记录 Claude Code 版本、MCP SDK 版本、negotiated protocol/capabilities、timeout/backgrounding 行为，并用最小 URL elicitation server 试验：能否打开浏览器、提交后是否自动恢复、取消时能否清理、远程 TUI 是否有可用 URL handler。不要默认任何 Host 都支持 URL mode 或直接渲染 HTML。

MCP Apps 提供由兼容 Host 渲染的交互 UI resource。未来可以复用 response schema 和 request manager 接入该标准；外部浏览器桥接不是 MCP Apps 原生 Host 实现。

## 6. Request lifecycle and transport

```text
created -> pending -> submitted
                   -> declined
                   -> cancelled
                   -> expired
```

- 只允许一次终态转换，原子地保存 validated result 后再通知等待者；重复提交返回既有结果或 conflict。
- Browser disconnect / reload 不等于拒绝；在 TTL 内可以恢复页面。MCP call cancellation 或进程退出必须使关联等待失效；重启后默认 fail closed。MVP 不保证跨进程恢复。
- HTTP API: GET /ui/:id (view), POST /api/requests/:id/decision (validated input), POST /api/requests/:id/cancel；结果查询由 MCP Tool 暴露，不开放匿名结果 API。
- 使用随机短期访问凭证、request ownership、Origin/Host 检查与 CSRF protection；凭证不要写入 Trace、普通日志或 LLM context。凭证必须由可信 Bridge 生成与分发，不能依赖模型生成。
- MVP in-memory store；仅保留必要事件（created/opened/submitted/rejected/expired）和非敏感诊断信息。持久化、跨进程恢复在确有需求后再做。

## 7. Local and remote

本地 Claude Code：Bridge 绑定 127.0.0.1，Host 通过 URL elicitation 或用户明确打开本地链接访问；不自动启动远程服务器上的 Browser。

Remote Linux / Herdr / WSL：使用 SSH local port forwarding（示例固定端口，需配置或解决冲突）：

```bash
ssh -N -L 127.0.0.1:8765:127.0.0.1:8765 user@remote-host
```

远端 HTTP listener 与本地 forward port 默认 8765，Browser 打开本地 loopback URL。通过配置 external/browser base URL 支持不同本地端口。远端 CLI 可能没有 GUI URL handler，所以必须提供可见链接/本地打开的回退路径；不宣称 Herdr 已原生支持。手机或其他设备的连接另需授权的网络路径，不直接暴露公网服务。企业环境必须遵守组织的网络、数据及 MCP policy。

## 8. UI generation and security

**MVP 先使用 declarative UI schema + trusted renderer**，支持表格、对比、单选/多选、数字预算、文本约束与提交。任务特定布局由 Agent 描述，可信代码渲染并校验；先验证双向通信是否有价值，不让任意 HTML/JS 直接获得本地权限。

Phase 3 才开放 Agent-generated HTML：使用独立受限 origin 或 sandboxed iframe，不赋予同源权限；CSP 禁止外部网络、表单跳转与未授权资源，隔离本地文件、Cookie、Token 与 Agent API。仅通过受控 postMessage 通道传递 schema-validated draft，由可信外层 UI 展示最终结果并明确确认提交。验证 source/window 与消息结构；opaque origin 不能仅依赖 origin 字符串认证。任意生成脚本不得自动批准、调用工具或执行命令。对无法安全隔离的 HTML，降级为静态预览或拒绝。

禁止任意路径读取，限制 payload 大小/类型、超时与并发请求数；渲染用户/工具输入时防 XSS，避免向第三方发送敏感日志。MCP Tool 自身权限保持 Host 的正常审批策略，不启用 blanket allow。

## 9. SKILL.md (future implementation)

独立可复用的 Skill 指导 Agent：
- 仅在比较多方案、参数编辑、可视化数据或关键人类决策时使用 UI。
- 简单 Yes/No 使用 TUI/原生 Form；不要每轮生成 UI。
- 明确候选方案、证据、风险和非目标；构建最小 response schema。
- 调用 Bridge；遇到拒绝、取消、超时或版本冲突则停止相关行动，必要时请求重新确认。
- 只消费已校验的结果，不从 UI 文本推断权限，不把 UI 当作业务状态来源。

Skill 和 Server 实现放入未来独立项目；本知识库仅保存此 plan，不引入依赖、服务或代码。

## 10. Implementation milestones

| Phase | Deliverable | Exit criterion |
| --- | --- | --- |
| 0 | Minimal MCP/URL elicitation spike | 实测客户端能力、打开链接、返回和取消路径 |
| 1 | Single-user Bridge + trusted form UI | 本地同一任务完成结构化 round trip，无复制粘贴 |
| 2 | Remote SSH support + isolation tests | 远端 Claude Code 与本地 Browser 往返，错误/超时不误批准 |
| 3 | Sandboxed custom HTML + SKILL.md | 安全边界通过测试，再允许 task-specific HTML/JS |
| 4 (optional) | MCP Apps / other Agent hosts | 独立适配，验证协议兼容与实际收益 |

建议未来独立实现的最小目录：`src/mcp.ts`、`src/http.ts`、`src/requests.ts`、`src/schema.ts`、`web/`、`skills/ui-bridge/SKILL.md`、`tests/`。不需要前端框架、数据库或消息队列作为 MVP 前提。

## 11. Acceptance tests

- [ ] Claude Code TUI → Browser → valid JSON → original task; no manual copy/paste.
- [ ] Invalid schema, unknown option, oversized payload and stale state_version are rejected.
- [ ] Cancel, decline, timeout and disconnect never authorize downstream action.
- [ ] Duplicate submission/retry cannot create duplicate decision or cross-session result.
- [ ] Two concurrent TUI sessions cannot read or submit each other's requests.
- [ ] Remote SSH loopback forwarding works without public ingress.
- [ ] Malicious generated text/HTML cannot read credentials, escape the sandbox or submit without trusted confirmation.
- [ ] Compare simple TUI input, HTML + copy/paste and Bridge on identical decision tasks; record manual actions, completion time, error rate, user friction and token/runtime overhead.

## 12. Open decisions

- Which MCP revision and SDK best support the target Claude Code build?
- Can URL completion resume the current tool call reliably, or is create/query fallback necessary?
- How much custom HTML expressiveness is actually needed beyond trusted components?
- Does reduced human interaction friction justify the added security and maintenance surface?

First prove the bidirectional loop with one simple decision form. Avoid building a universal frontend before validating that interaction.
