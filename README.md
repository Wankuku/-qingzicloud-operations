# 轻资运营 · GitHub 运营资料库

> 公开仓库（维持现状）：**不放凭据、token、media_id、后台原始截图、个人隐私、未脱敏数据**。
> 战报统一托管于此。2026-12-17 起按项目建目录与更新规则。

## 目录

| 路径 | 内容 |
|---|---|
| `projects/wechat-qingzi/` | 公众号「轻资运营牛马路」：数据快照、周报/月报、模板、归档说明 |
| `reports/operations/dashboard.html` | 旧版《轻资运营牛马路 · 运营战报》快照（数据更新 2026-10-15，118 篇/17,669 阅读）——**冻结只读** |
| `dashboard*.html`、`operations/*.html` | 历史 dashboard 版本——原地冻结、不删不改，防 Pages/外链断链 |
| `data/dashboard_data_full.json` | 旧战报配套原始数据（只读） |
| `.github/workflows/` | 原有定时更新/上传 workflow + 新增 dashboard 备份 workflow |
| `backups/dashboards/` | GitHub Actions 自动保存的 dashboard 修改前版本（按 `YYYYMMDD-HHMM` 分目录） |

## 备份优先原则（硬规则，2026-12-17 老王确认）

**每次修改任何 dashboard / 战报文件前，必须先备份前一份，再修改。**

1. **修改前**：在本地 `github-backup/archive/` 留一份当前线上版本副本（文件名加 `-YYYYMMDD-HHMM` 后缀）；也可以在 `backups/dashboards/` 手动先提交一份副本。
2. **GitHub 侧自动兜底**：`.github/workflows/backup-dashboards.yml` 在任何 dashboard 文件被修改并推送到 `main` 时，自动把**修改前版本（上一提交）**存到 `backups/dashboards/YYYYMMDD-HHMM/` 并提交。
3. **提交信息**：注明 `backup=<备份文件或目录>`。
4. 禁止直接覆盖而无备份、禁止 force-push；备份目录只增不改。

## 数据口径

- 公众号新周期（EP03 起，2026-12-16 重新起号）与旧号历史基线（118 篇，截至 2026-10-15）**分栏呈现、不混算**。
- 缺数写 `null` /「待确认」，不填 0、不推算；每个数带统计时间与来源。
- 行文合规：不预测房价与市场走势；不承诺收益、不做投资建议；禁止唱衰口吻。

## 项目索引

- 公众号「轻资运营牛马路」→ [`projects/wechat-qingzi/README.md`](projects/wechat-qingzi/README.md)

最后更新：2026-12-17
