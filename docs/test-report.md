# 2891 应收台账 · 实跑验证报告

本报告里所有输出都来自本机真实执行（Windows + Node 26.13.1 + npm 11.20.0），没有手工改写结果。
执行目录：app（即本仓库根目录，下文命令都在这里跑）。

## 一、执行命令与真实结论

| 命令 | 结论 | 关键输出 |
| --- | --- | --- |
| npm install | 成功 | 依赖装齐，esbuild 的安装脚本经本地许可后执行 |
| npm run build | 成功 | tsc 类型检查通过 + vite 产物落盘；仅剩一条“单个 chunk 超过 500 kB”的体积提示（非错误） |
| npm test | 成功 | Test Files 7 passed (7)，Tests 48 passed (48)（本轮两次实跑：Duration 32.73s 与 24.88s） |
| node scripts/shot-quick-filters.mjs | 成功 | 三张截图写入 docs/screenshots，total 分别为 7 / 4 / 72 |
| node scripts/check-quick-filters.mjs | 成功 | 每个快捷项一行，first_row_match 与 totals_match 全为 true，末行 all_ok 为 true（docs/checks/quick-filter.log） |
| node scripts/verify-repo-public.mjs | 成功 | 13 个匿名 URL 全部 PASS，all_pass=true（docs/checks/repo-public.log） |
| node scripts/verify-repo-public.mjs | 成功 | 13 个匿名 URL 全部 PASS，all_pass=true（docs/checks/repo-public.log） |
| npm run check:export | 成功 | 6 个场景 count_match / sheet_match / audit_match 全为 true（docs/checks/export-rows.txt），Tests 1 passed (1) |

## 二、测试文件与用例数

| 测试文件 | 用例数 | 覆盖的验收点 |
| --- | --- | --- |
| tests/receivables/summary.spec.ts | 12 | AC2 合计行等于逐行之和（含分页、越界收款、空结果） |
| tests/receivables/quick-filter.spec.ts | 9 | 三个快捷筛选口径、期望条数 7/4/72、合计逐行求和 |
| tests/receivables/overdue-rule.spec.ts | 7 | 「已逾期」= 到期日早于今天（Asia/Shanghai）且未清额大于 0，不看 status；含「已过期但 status 仍为 unpaid」样例、今天到期边界、未清额为 0 不入围、接口桩同口径、跨 UTC 日期边界 |
| tests/receivables/overdue-rule.spec.ts | 7 | 「已逾期」= 到期日早于今天（Asia/Shanghai）且未清额大于 0，不看 status；含「已过期但 status 仍为 unpaid」样例、今天到期边界、未清额为 0 不入围、接口桩同口径、跨 UTC 日期边界 |
| tests/receivables/export.spec.ts | 7 | AC1/AC3/AC4 的 xlsx 行数、金额列数值、审计记录 |
| tests/api/data-scope.spec.ts | 8 | AC3 招商顾问数据范围（真实 HTTP 联调） |
| tests/api/data-scope-witness.spec.ts | 1 | AC3 取证：逐账号真实请求 + 翻页遍历，把响应写成 docs/checks/data-scope.log |
| tests/ui/receivables-page.spec.tsx | 4 | AC1 页面点击三个快捷按钮后的首行、条数、合计 |

## 三、快捷筛选实跑结果（AC1）

| 快捷筛选 | 期望条数 | 实测条数 | 期望首行 | 实测首行 | first_row_match | totals_match | 截图 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 本周到期 due_this_week | 7 | 7 | 嵩阳机械商贸 / HT-2026-0021 | 嵩阳机械商贸 / HT-2026-0021 | true | true | docs/screenshots/quick-due-this-week.png |
| 已逾期 overdue | 4 | 4 | 知野食品智造 / HT-2026-0013 | 知野食品智造 / HT-2026-0013 | true | true | docs/screenshots/quick-overdue.png |
| 已到账未开票 paid_uninvoiced | 72 | 72 | 砚山纺织二号店·49 / HT-2026-0079 | 砚山纺织二号店·49 / HT-2026-0079 | true | true | docs/screenshots/quick-paid-uninvoiced.png |

合计条（应收 / 已收 / 未收，元）：本周到期 21,310.00 / 15,550.00 / 5,760.00；已逾期 11,020.00 / 0.00 / 11,020.00；
已到账未开票 178,650.00 / 128,853.00 / 49,797.00。三组都等于按 mock 数据逐行求和的结果。

## 四、合计行单测（AC2）

summarize 只做整数分累加；未收 = 应收 - 已收，收款越界（已收大于应收）按 0 计并打 warn。覆盖分组：单条、三条混合、全额收款、越界收款、空结果、大数据量（180 条全量）。
另外还断言：整表合计等于按页取回的各页之和；三个快捷筛选结果上的合计等于逐行求和，且与接口 summary 完全一致。
本轮复核把 AC2 的断言写成三处显式用例：分组逐行求和（tests/receivables/summary.spec.ts）、空结果三列为 0（同文件）、快捷筛选结果合计等于逐行之和并与接口 summary 相等（tests/receivables/quick-filter.spec.ts 第 8 例）。

## 五、数据范围联调（AC3）

| 账号 | 角色 | 数据范围 | 接口 total | 越权条数 | 首行合同号 |
| --- | --- | --- | --- | --- | --- |
| mock-finance-01 | finance | 全部 | 180 | 0 | HT-2026-0080 |
| mock-sales-01 | sales_advisor | SA01 | 59 | 0 | HT-2026-0078 |
| mock-sales-02 | sales_advisor | SA02 | 61 | 0 | HT-2026-0079 |
| mock-member-01 | member_manager | MM01 | 60 | 0 | HT-2026-0080 |
| （未带令牌） | 未登录 | - | 401 UNAUTHENTICATED | - | - |

## 六、导出 xlsx 行数（AC4）

| 场景 | 筛选中条数 | 导出数据行数 | 工作表实际行数 | 校验 |
| --- | --- | --- | --- | --- |
| 全部（财务账号） | 180 | 180 | 181 | count_match / sheet_match / audit_match 均为 true |
| 本周到期 | 7 | 7 | 8 | 均为 true |
| 已逾期 | 4 | 4 | 5 | 均为 true |
| 已到账未开票 | 72 | 72 | 73 | 均为 true |
| 招商顾问本人负责（SA01） | 59 | 59 | 60 | 均为 true |
| 无匹配（企业关键字为空结果） | 0 | 0 | 1 | 均为 true |

明细表「应收台账」严格 1 行表头 + N 行数据，因此 actualRowCount 等于 N + 1；合计单独放在「合计」工作表，避免明细行数漂移。
金额列以数值（分）写入，Excel 里可直接求和。

## 七、环境与已知提示

- 构建时保留了一条 chunk 体积提示（主包约 1.76 MB），来自 TDesign 与企业级组件体量，不影响功能与验收。
- 组件测试里有 React Router v7 future flag 的提示日志，不影响断言结果。
- mock 数据的基准日是 2026-11-30，因此「本周到期」是 2026-11-30 至 2026-12-06；接入真实环境后按服务器时间换算周一起止，页面只负责呈现。
- 「已逾期」按到期日与未清额判定（due_date 早于 Asia/Shanghai 当天，且 应收-已收>0），不读 status；当前 180 条数据里按此口径得到的 4 条与 status=overdue 的 4 条恰好同集。
- 截图脚本与核对脚本严格有先后：shot-quick-filters.mjs 先写 docs/checks/shot-raw.json，check-quick-filters.mjs 只读这份中间结果与 mock 数据做比对。
