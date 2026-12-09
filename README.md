# qoder-model-map

Qoder 等路由型工具的「内部模型代号 → 实际模型」时间表，供 Token Monitor Android 端解析 Hub 数据时使用。

Qoder 上报的模型名是不透明代号（如 `qoder-cn/mmodel_latest`），同一代号会随时间指向不同模型。本仓库按日期记录每个代号的指向，App 按「每天的用量 × 当天生效的映射」归属，修改本表后历史数据会自动重算。

## 拉取地址

- 主地址：`https://raw.githubusercontent.com/Alzeros/qoder-model-map/main/model-map.json`
- 国内备用：`https://cdn.jsdelivr.net/gh/Alzeros/qoder-model-map@main/model-map.json`（有缓存，更新后最长约 12 小时生效）

## 格式（schema 1）

```json
{
  "schema": 1,
  "verifiedThrough": "2026-12-09",
  "sources": {
    "qoder": {
      "displayName": "Qoder",
      "prefixes": ["qoder-cn/", "qoder/"],
      "codes": {
        "mmodel_latest": [
          { "from": "2026-06-01", "model": "MiniMax-M3", "vendor": "minimax" },
          { "from": "2026-10-20", "model": "MiniMax-M3.1-Flash", "vendor": "minimax" },
          { "from": "2026-12-04", "model": "MiniMax-M4", "vendor": "minimax" }
        ]
      }
    }
  }
}
```

| 字段 | 说明 |
|---|---|
| `schema` | 格式版本，目前为 `1` |
| `verifiedThrough` | 最后一次核对本表的日期（`yyyy-MM-dd`）。App 会在它过旧时提示表可能过期 |
| `sources.<id>.prefixes` | 原始模型名的前缀，用来识别来源；匹配时忽略大小写 |
| `sources.<id>.codes.<code>` | 去掉前缀后的代号，值为按 `from` 升序排列的时间段数组 |
| `from` | 该段生效的起始日期（含当天），一直生效到下一段的 `from` 前一天 |
| `model` | 实际模型的显示名 |
| `vendor` | Token Monitor 内部厂商 ID：`deepseek` / `qwen` / `moonshot` / `zai` / `minimax` / `stepfun` 等 |

## 当前时间线依据（截至 2026-12-09）

| 代号 | 历史时间段 | 依据说明 |
|---|---|---|
| `dmodel` | `2026-08-13` → DeepSeek-V4-Pro | V4-Pro 正式发布日期；Qoder 9/21 公告确认已在线 |
| `dfmodel` | `2026-07-31` → DeepSeek-Flash | V4-Flash 上线日期（9/10 升级 V4.1-Flash，Qoder 统一显示 DeepSeek-Flash） |
| `qmodel_latest` | `2026-06-23` Qwen3.7-Max → `2026-08-03` Qwen3.8-Max → `2026-11-11` Qwen4-Max | 6/23 Qoder 日志上线 3.7-Max；8/3 发布 3.8-Max；11/11 Qwen4-Max 预览、11/16 GA |
| `qmodel_38max` | `2026-08-03` → Qwen3.8-Max | 3.8-Max 发布日期，代号自带版本 |
| `qfmodel` | `2026-08-26` → Qwen3.8-Flash | 3.8-Flash 发布日期；Qoder 9/21 公告确认已在线 |
| `kmodel_latest` | `2026-07-16` Kimi-K3 → `2026-10-23` Kimi-K3.1-Pro | 7/16 K3 发布；10/23 Qoder Day-0 上线 K3.1-Pro |
| `kmodel` | `2026-02-09` Kimi-K2.5 → `2026-06-16` Kimi-K2.7-Code → `2026-09-11` Kimi-K2.8-Preview | 2/9、6/16 均来自 Qoder 日志；9/11 K2.8-Preview 发布 |
| `gmodel_latest` | `2026-08-14` GLM-5.3 → `2026-11-23` GLM-5.4 | 8/14 GLM-5.3 发布；11/23 GLM-5.4 首发（12/2 全面开放 API） |
| `gmodel` | `2026-02-12` GLM-5 → `2026-06-23` GLM-5.2 → `2026-08-14` GLM-5.3 | 2/12、6/23 来自 Qoder 日志；8/14 GLM-5.3 发布，10/20 下线 GLM-5.2 |
| `gfmodel` | `2026-08-26` → GLM-5.3-Flash | 8/26 发布；Qoder 9/21 公告确认已在线 |
| `mmodel_latest` | `2026-06-01` MiniMax-M3 → `2026-10-20` MiniMax-M3.1-Flash → `2026-12-04` MiniMax-M4 | 6/1 M3 发布；10/20 Qoder 公告升级 M3.1-Flash；12/4 Qoder 全系上线 M4 |
| `mmodel` | `2026-02-12` MiniMax-M2.5 → `2026-03-18` MiniMax-M2.7 → `2026-06-01` MiniMax-M3 → `2026-10-20` MiniMax-M3.1-Flash | 2/12 Qoder 日志；3/18 M2.7、6/1 M3 发布；10/20 Qoder 下线旧版并升级 M3.1-Flash |
| `jmodel` | `2026-12-01` → Step-5 | Qoder 12/1 公告正式上线 Step-5（此前 11/24–11/30 为匿测 HungerG） |

> 注：未写明 Qoder 官方日志的节点按模型首发日期回填，与 Qoder 实际接入日期可能相差 1–3 天，如有偏差直接修改对应 `from` 即可回溯重算。

## 更新方法

Qoder 切换某个代号的指向时，**在该代号数组末尾追加一段**，不要改旧的段：

```json
"mmodel_latest": [
  { "from": "2026-06-01", "model": "MiniMax-M3",         "vendor": "minimax" },
  { "from": "2026-10-20", "model": "MiniMax-M3.1-Flash", "vendor": "minimax" },
  { "from": "2026-12-04", "model": "MiniMax-M4",         "vendor": "minimax" },
  { "from": "2027-01-15", "model": "MiniMax-M4.1",       "vendor": "minimax" }
]
```

新增代号直接加一个键；每次核对后同步更新 `verifiedThrough`。
