# 旧 dashboard 归档清单（冻结只读）

> 2026-12-17 建。大小与 SHA-256 按 Git 原始字节（LF）计。旧版 dashboard 全部**原地冻结、不删不改、不移动**，避免 GitHub Pages / 外部链接断链。
> 备份规则：任何 dashboard 修改前，先备份前一份（本地 `github-backup/archive/` + GitHub Actions 自动把上一版存到 `backups/dashboards/YYYYMMDD-HHMM/`）。

| 路径 | 大小 (bytes) | SHA-256 前 12 位 | 备注 |
|---|---:|---|---|
| `dashboard.html` | 154,801 | `c4a6cd1a332a` | 「轻资运营牛马路 · 运营战报（2026年度版）」，由 workflow 定时更新 |
| `dashboard_official.html` | 235,783 | `7cad866d3f2d` | 旧版「轻资运营局 · 运营战报」 |
| `dashboard_rebuilt.html` | 29,488 | `a6bcb87dd0bd` | 重建版「轻资运营牛马路 · 运营战报」 |
| `operations/dashboard.html` | 239,958 | `7f0c13ef0c65` | 旧版「轻资运营局 · 运营战报」 |
| `operations/dashboard_FINAL.html` | 161,285 | `c198da7cdfee` | 旧版「轻资运营局 · 运营战报（2026年度版）」 |
| `reports/operations/dashboard.html` | 34,587 | `2c423efae5c4` | **旧《轻资运营牛马路 · 运营战报》快照，数据更新 2026-10-15，118 篇 / 17,669 阅读** |
| `templates/dashboard_template_FINAL.html` | 164,129 | `e344a6e08d9c` | 旧模板 |

## 归档原则

- 旧文件为历史参照，不再写入新数据；新战报写入 `projects/wechat-qingzi/reports/`。
- 旧版使用的 Tailwind CDN / Chart.js CDN / Google Fonts 在新模板中一律改用内联 CSS，不引外链。
- 旧战报数据只作基线参考（见 `projects/wechat-qingzi/data/baseline-history.json`），不与新周期混算。
