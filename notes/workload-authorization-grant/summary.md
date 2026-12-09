---
rating: 3.5
tags:
  - security
  - agent-runtime
  - tools
---

# Workload Authorization Grant (WAG)

**Authors:** Paul Carleton (ed., Anthropic), Nick Steele (OpenAI), Aaron Parecki (Okta), Arndt Schwenkschuster (Defakto), Brian Campbell (Ping Identity)  
**Published:** 2026-11-02（draft -02）；Anthropic 公告 2026-12  
**Type:** Standard (IETF Internet-Draft)  
**Source:** [IETF draft](https://datatracker.ietf.org/doc/draft-carleton-workload-authz-grant/) · [Announcement](https://claude.com/resources/articles/workload-authorization-grant) · [Source record](source.md)

## TL;DR

WAG 是一个基于 OAuth 的 agent 身份与授权草案：agent 平台（Workload Identity Provider, WIP）给每个 agent 签发短期 JWT，agent 拿它到目标系统的 authorization server 换 access token。它解决的是“agent 共用 API key / service account”带来的不可追踪、权限过大、无法单独吊销的问题。协议上复用现有 `jwt-bearer` grant，只需一次性登记 WIP，不必为每个 agent 注册 client。目前是早期个人草案，委托（on-behalf-of user）不在范围内。

## Key Insights

- **身份粒度从“部署 / 团队”下沉到“单个 agent”。** 每个 agent 有不可变的 `sub`，可在各系统间追踪、按 agent 最小权限、按 agent 吊销（公告）。
- **信任的是平台而不是 agent。** AS 只登记 WIP（issuer + keys），agent 首次出现即可被接受，无需 client 注册、不产生 client ID（draft，Issuer trust validation）。
- **最小新增。** 复用 RFC 7523 JWT bearer grant，只定义新的 `typ` 与 grant profile，并沿用 ID-JAG 草案的约定。
- **生态已在接入。** 公告列出：Claude Managed Agents / Claude Tag 签发；Datadog、PostHog 的 MCP server 接收；Defakto 已支持、Okta 在做；CVS Health 用于连接内部 MCP server。

## Technical Details

### 协议流程（draft -02）

1. 管理员为每对 WIP 与 AS 登记一次 WIP（issuer、JWKS / `jwks_uri`、可选 tenant claim）；不交换任何 agent 信息。
2. 平台创建 agent，不通知 AS 或 resource server。
3. Agent 从 WIP 取得 WAG，POST 到 AS token endpoint：`grant_type=urn:ietf:params:oauth:grant-type:jwt-bearer`、`assertion`，推荐带 `resource`（RFC 8707）；AS 按自身策略签发 access token。

### Assertion

| Claim | 要求 | 说明 |
| --- | --- | --- |
| `iss` | 必需 | WIP 的 https issuer |
| `sub` | 必需 | 不透明、不可变的 agent ID |
| `aud` | 必需 | AS issuer（也可接受 token endpoint URL） |
| `exp` `iat` `jti` | 必需 | RFC 7519 |
| `scope` | 可选 | AS 可部分授予 |
| `nickname` | 可选 | 仅显示，不得用于授权 |

JWT header `typ: oauth-wag+jwt`；token type `urn:ietf:params:oauth:token-type:wag`。

### AS 校验规则

- `iss`（及 tenant claim）简单字符串匹配，每个 assertion 至多匹配一条登记；`typ` 错误或无匹配则拒绝。
- 只用匹配登记中的 key 验签，**绝不**用 assertion 自带的 key。
- `sub`、`jti` 的作用域限定在匹配到的登记内。

### 与其他规范

RFC 7523 / 7521（assertion 框架）、RFC 8693（可选，WIP 可用 token exchange 签发）、RFC 8707、RFC 8725、draft-ietf-oauth-identity-assertion-authz-grant；草案未提及 SPIFFE。

## Critical Analysis

- **成熟度低。** 个人提交、Informational、无工作组，草案自称 early and exploratory；安全考虑章节自认不完整。
- **仍是 bearer token。** 被盗后在有效期内可用；proof of possession / sender constraint 与 `jti` 防重放是否强制仍是 open issue。
- **“首次即接受”扩大了信任面。** 任何受信 WIP 都能无限创建新 agent；草案只建议按登记限额。信任最终落在 issuer 域名与 DNS 上，共享 issuer 的 tenant claim 只有签发方可信时才可信。
- **委托不在范围内。** 实际企业场景中 agent 常代表某个用户行事；WAG 只覆盖 agent 以自身身份行事，需要和其他委托机制组合，组合方式尚未定义。
- **公告带产品推广。** 采用案例均来自公告，未提供部署规模或安全事件数据。

## Takeaways

1. **为每个 agent 发独立、短期、可吊销的身份**，而不是让多个 agent 共用长期 key；这一原则即使不采用 WAG 也适用。
2. **授权方信任“签发平台”，agent 无需逐个注册**，适合动态创建、生命周期短的 agent。
3. **把 `sub` 作为审计与追踪的主键**，`nickname` 之类展示字段不参与授权。
4. **在采用前关注 PoP 与委托的后续修订**，以免 bearer 风险与 on-behalf-of 缺口落到自己的系统里。

## Rating rationale

3.5/5：问题定义清晰、设计简洁且复用成熟 OAuth 构件，对 agent 身份与权限管理有直接参考价值；但仍是早期个人草案，安全考虑不完整、委托与 PoP 未解决，公告页本身信息量很低。
