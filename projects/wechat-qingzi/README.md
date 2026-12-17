# 公众号「轻资运营牛马路」· 运营战报与数据

> 单一对外托管层：GitHub（本仓库，公开）。生产数据源：本地 ops 工作区。战报统一在此归档。

## 数据口径（必读）

- **新周期**：EP03 起（2026-12-16 重新起号阶段）；`data/ledger.json` 为脱敏台账快照（来源：本地 `运营台账.csv`），数据缺口 `null`/「待确认」，不填 0、不推算。
- **旧号历史基线**：`data/baseline-history.json`（截至 2026-10-15，118 篇 / 17,669 阅读；2026 年 96 篇 / 17,507 阅读）。**只读、只作基准参考；不与新周期合并计算、不当新号 KPI**。完整 118 篇清单见 `reports/operations/dashboard.html` 内嵌 `DATA.articles`。
- **数据来源**：公众号后台截图 / 老王报数（`freepublish/batchget`、`user/get` 返回 48001，`datacube/*` 返回 404；草稿箱 API 可用）。
- **读数时点**：发布后 2h 与 24h 两个快照；每条记录标注统计时间。
- **合规**：不预测房价与市场走势；不承诺收益、不做投资建议；禁止唱衰行业/机构/城市/政策；不写未确认数据；不写具体机构/政策负面评价（先问老王）。

## 目录

| 路径 | 说明 | 更新方式 |
|---|---|---|
| `data/ledger.json` | 新周期台账脱敏快照（无 media_id/凭据） | 每次阶段变化/报数后，随周报或月报批次更新 |
| `data/baseline-history.json` | 旧号 118 篇历史基线聚合（只读） | 不改；原始数据见 `data/dashboard_data_full.json` |
| `reports/weekly/YYYY-Www.md` | 周战报（六段） | 每周日 20:00 后生成 |
| `reports/monthly/YYYY-MM.html` | 月度可视化战报 | 每月最后一个周日生成 |
| `templates/weekly.md` | 周报模板 | 按需更新 |
| `templates/monthly.html` | 月报版式骨架（内联 CSS，不依赖外链 CDN） | 按需更新 |
| `archive/README.md` | 旧 dashboard 冻结清单与备份说明 | 仅追加 |

> `reports/weekly/`、`reports/monthly/` 首次报告生成时创建。

## 更新规则

1. **命名**：周报 `reports/weekly/YYYY-Www.md`（ISO 周）；月报 `reports/monthly/YYYY-MM.html`。文件名生成后不改名。
2. **不可变**：已推送报告不回改；更正另发 `-r2`，文首「更正记录」写明改了什么、原值→新值。
3. **提交信息**：`report(wechat): 2026-W51 weekly`、`report(wechat): 2026-12 monthly`、`data(wechat): ledger 2026-12-18`。
4. **数据头**：每份报告必写 `数据截至`、`口径（新周期 / 旧号基线）`、`生成时间`；缺口写「待确认」。
5. **备份先行**：修改任何 dashboard / 战报前，先备份前一份（本地 `github-backup/archive/` 副本 + GitHub Actions 自动保留改前版本到 `backups/dashboards/YYYYMMDD-HHMM/`）；commit 注明 `backup=...`。
6. **只存可公开内容**：凭据、token、media_id、后台原始截图、个人隐私、未脱敏数据一律不入库。
7. **权限**：仅 Wankuku 账号与 WorkBuddy 助理推送；不 force-push。
8. **周报节奏**：每周日 20:00 草拟 → 老王确认后推送；本周无有效数据时只发「数据缺口清单 + 下周排期建议」，不硬写。
9. **月报节奏**：每月最后一个周日；旧号基线只放对照栏，不混入新周期。

## 月报结构（沿用旧战报并改造）

KPI（周/月/年/历史；新周期与旧基线分栏）→ 月度趋势 → 渠道分布（有则填，无则「待确认」）→ 选题效率（篇数/阅读/篇均）→ TOP 与末位拆解 → 验证三栏（已验证有效/已失效/待验证）→ 全量文章表。页头统一标注数据口径与更新时间。
