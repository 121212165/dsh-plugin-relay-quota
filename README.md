# dsh-plugin-relay-quota

> 🧩 **dsh 插件家族**（22 件）：总目录 **[dsh-plugin-family](https://github.com/121212165/dsh-plugin-family)** ｜ 明星插件：**[ide-hub](https://github.com/121212165/dsh-plugin-ide-hub)** 跨 IDE 统一管理 · **[task-forge](https://github.com/121212165/dsh-plugin-task-forge)** 跨窗口无损交接 · **[quota](https://github.com/121212165/dsh-plugin-quota)** 实时用量仪表


**EN** · Reads remaining quota and usage straight from any OpenAI-compatible relay's billing surface (new-api style) via `/quota` or the `quota_check` tool, handling the 1e8 unlimited sentinel and cent→currency conversion. · endpoint shapes verified with curl against a real relay · parsing and rendering under test · live-mounted and verified on DSH 0.2.2-rc.1.

DeepSeek Harness (dsh) 插件：查询任意 OpenAI 兼容中转（new-api / one-api / OpenAI legacy billing 形状）的余额与用量。`/quota` 一次看所有已配置中转，agent 也能通过 `quota_check` 工具自己查。

同系列：[cost-ledger](https://github.com/121212165/dsh-plugin-cost-ledger)（本地花费台账）、[session-insights](https://github.com/121212165/dsh-plugin-session-insights)（跨会话统计）、[transcript](https://github.com/121212165/dsh-plugin-transcript)（会话归档）、[price-aware](https://github.com/121212165/dsh-plugin-price-aware)（官方端点的余额与预算门禁）。本插件补的是**中转站**这块 price-aware 够不到的面。

## 功能

- **`/quota`**：逐个中转输出"已用 / 上限 / 剩余 + 占比条 + 耗尽/低于10% 标记"，可选列出该中转的模型清单。
- **`quota_check` 模型工具**：agent 在大任务开始前自查额度。
- **容错**：端点缺字段输出 `?` 而不是猜数；1e8 哨兵上限识别为"无上限"；某个中转挂了只影响自己那一行。

## 数据来源（已对真实中转验证）

- `GET /v1/dashboard/billing/subscription` → `hard_limit_usd` / `soft_limit_usd`（USD 元）
- `GET /v1/dashboard/billing/usage` → `total_usage`（**美分**，OpenAI legacy 形状，new-api/one-api 均克隆了它）
- 可选 `GET /v1/models`

## 配置

```yaml
- insert:
    - id: relay-quota
      name: dsh-plugin-relay-quota
      config:
        enabled: true
        providers:
          - name: my-relay
            baseUrl: http://localhost:3002/v1
            apiKeyEnv: RELAY_API_KEY   # key 放环境变量，不落配置
            listModels: true
```

配置校验：`providers[].name` 非空且唯一、`baseUrl` 必须是 http(s) URL、`apiKeyEnv` 非空；`alertRatio` 必须在 0–1。`/quota` 不接受参数（`/quota foo` 返回用法错误）。`hard_limit_usd: 0` 视为真实的 $0 上限并标记已耗尽，只有 ≥1e7 的哨兵值才当作“无上限”。

## 安装

三步，实测于 `@deepseek-ai/dsh@0.1.7-alpha.1`（需 `pnpm` 在 PATH 上）：

```sh
# ① 装进 profile：dsh plugin 把参数原样转发给 pnpm，git 包会自动跑 prepare 构建 lib/
dsh plugin --profile web add github:121212165/dsh-plugin-relay-quota
```

② 把本仓库根目录 `cordis.patch.yml` 的内容**并进** `$DSH_HOME/profiles/web/cordis.patch.yml`。
该文件默认是 `[]`，所以要么整份替换，要么把 insert 条目并进同一个数组；**不要直接追加**——
追加会形成两个 YAML 文档，启动即报
`failed to parse overlay ... end of the stream or a document separator is expected`（本机实测踩过）。

③ 重启 dsh。配置层与 client 半都要重启才生效（客户端按 boot 时算出的内容 rev 下发，硬刷新浏览器没用）。

自检挂载：`dsh --profile web --dump-config | grep dsh-plugin-relay-quota`，应看到该条目。
## 验证状态

- 端点形状已对真实 new-api 中转用 curl 验证（含 1e8 哨兵、美分换算）。
- 纯函数解析/渲染有 `node --test` 测试（17/17 通过，含配置校验、`~foo` 不展开、慢 subscription 不中断 usage 请求）。
- 已在真实 `@deepseek-ai/dsh@0.2.2-rc.1` 隔离 profile 中 live mount 验证：`/quota`、`quota_check` 工具、`summary.json` 告警注入、无价目/无 key/HTTP 500/超时降级均按预期。
