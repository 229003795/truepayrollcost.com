# 2026-11-30 · how-many-pay-periods-in-a-year 自审表

- 新页：`src/how-many-pay-periods-in-a-year/index.html`，canonical `https://truepayrollcost.com/how-many-pay-periods-in-a-year/`，dateModified 2026-11-30。
- 口径：每笔 run 费只用有出处的真数；没有公布的一律 pending；未抓取、实测或编造任何厂商报价。

## 1. 查询词与用户给定量

| 词 | 用户给定量 | 在正文中的处理 |
| --- | --- | --- |
| how many pay periods in a year（主） | US 月搜 15,000、竞争低、曲线稳、首屏出价 $25.49–$119.76（用户 2026-11-30 跑量给定） | 进 title / H1 / 首屏答案句 / 正文；出价区间只记录在本表，未写入正文 |
| how many bi weekly pay periods in a year | 6,600 | 首屏表格后一句，按原词自然出现 |
| how many pay period in a year biweekly | 4,400 | 同上，按原词自然出现 |
| how many paychecks a year | 3,600 | 同上，并在「What the count actually counts」自然复现 |
| how many biweekly paychecks in a year | 1,600 | 首屏表格后一句，按原词自然出现 |

## 2. 每处数字 → 来源 → 是否实读

| 数字 / 表述 | 用途 | 来源 URL 或站内 URL | 是否实读 |
| --- | --- | --- | --- |
| 52 / 26 / 24 / 12 | 首屏 `<p><strong>` 答案句、四行表格、52→12 梯度、四档分述 | 标准日历；分工说明见本站 `/paycheck-deductions-by-pay-period/` | 是（站内页本会话读过正文；日历周期为常识） |
| 26 × 14 = 364；biweekly 27th pay date | 表格「Why it moves」栏、表后结论、漂移一句 | 日历算术；站内 `/adp-vs-gusto/` 的 run-count 表含 27 行 | 是（站内页本会话读过正文） |
| $75.00 for an off-cycle run | 独家段来源注、算例 (a) 后的说明段；标注 Gusto 公布的 add-on、第三方页面转录、checked November 2026；(b) 账单公式已移除该数，补发费改 pending | `https://bluecloudcpa.com/guides/how-much-does-payroll-cost-small-business` | 是（本会话读过缓存正文 `C:/Users/Administrator/AppData/Local/Temp/bluecloud.html`，原文「$75 for an off-cycle run」） |
| Patriot Basic $17.00/月 + $4.00/员工；10 人 $684.00/年 | 独家段来源注 | 同上页表格，checked November 2026 | 是（本会话读过缓存正文，表格行原文 `$17 / $4 / $684`） |
| Patriot Full Service $37.00/月 + $5.00/员工；10 人 $1,044.00/年 | 独家段来源注、算例 (a) 订阅基数 | 同上页表格，checked November 2026 | 是（同上，表格行原文 `$37 / $5 / $1,044`） |
| $1,044.00 | 算例 (a) Patriot Full Service 10 人订阅年价 | bluecloudcpa 转录的 Patriot 公布价（checked Nov 2026） | 转录自第三方页面，非厂商一手 quote |
| 26 ÷ 2 = 13；13 + 6 = 19；26 − 12 = 14；全年 19 run | 算例输入与推导 | 本站算术（半程切换情景） | 不适用（算术演示） |
| 19 × P；14 × P；P pending；补发费 pending | 算例 (b) per-run 报价制，账单公式不含 $75.00 | 常规 run 费与补发费均未公布 → 本站 pending 口径 `/quote-to-first-year-cost/` | 是（站内页本会话读过正文） |
| 「A missing fee is Pending confirmation, not zero.」「Leave an unquoted amount blank: it stays pending and cannot be treated as zero.」 | 独家段未知项处置原文 | 本站 `/quote-to-first-year-cost/` 的口径 | 是 |
| $948.00 ÷ 52 = $18.23/run | 「Scope and related pages」一句带过，明确标为站内旧算例 | 本站 `/adp-vs-gusto/` | 是（本会话读过正文，原表 52 行 $18.23/run） |
| fridayapp：区间 / 四要素公式；不含 run 费链 | 方法段基准一，点名并给 URL | `https://fridayapp.com/how-much-does-payroll-cost-per-employee` | 是（本会话 WebFetch 实读） |
| bluecloudcpa：公布价 / add-on 清单；不含 run 费链 | 方法段基准二，点名并给 URL | `https://bluecloudcpa.com/guides/how-much-does-payroll-cost-small-business` | 是（本会话读过缓存正文） |
| talo | 方法段声明：打不开、不取数、已从基准收回 | talo.com（用户 11-30 更正后不再作基准） | 否，域名解析失败；未取其表中任何数字 |
| 前十名次 / 基准格局 | 方法段声明 | WebSearch 扫描 + 用户 2026-11-30 截图 | 否，本次未独立实拍 SERP，名次来自用户截图 |
| `/#worksheet`、`/#confirmation-checklist` | 计算器入口、确认清单入口 | 本站 `src/index.html` 两个锚点 | 是 |

## 3. 差集缺口一句

现有前十与本页两篇基准都停在**员工工资单侧**（52/26/24/12、第 27 张支票、每张金额、预扣年化），**没有一篇把这几个数接到雇主侧 run 费链**：一年几个 run × 每次 run 的费 × 补发一次怎么加 × 中途换频率怎么算；本站 calculator 骨架有这块，本篇的三成独家全押这条链，未碰计费人头 / 内部人工 / annualization / 报价转 Y1 成本。

## 4. 方法与偏差声明（2026-12-01 按用户要求改写，已从公开页移除内部话）

原两句（仅存档，不再出现在正文）：
1. `The rankings and benchmarks on this page come from the user's screenshots; no live SERP was captured independently in this session because the browser extension was offline and Chrome was unavailable.`
2. `talo.com could not be opened, so no number was taken from its table.`

现行正文（2026-12-01 起）：
- `We did not independently capture a live SERP for this comparison.`
- `We have since removed talo from our benchmark set, so it is not cited here.`

用户 12-01 要求：公开页不许出现 the user / user-supplied / 浏览器扩展掉线等内部事；talo 全站统一到"已移出基准集、不引用"，不许一页撤一页还供着。quote-to-first-year-cost 页同日对齐（talo 不再是 three highest-ranked guides 之一，`three` 口径一并改）。

两篇基准已在正文点名并给出 URL（fridayapp、bluecloudcpa），正文明确说明它们给的是区间 / 公布价，不含 run 费链。未声称实测过任何厂商报价。

## 5. 结构与硬约束核查

- **首屏给位置**：`<h1>` 后紧跟 `<p><strong>` 答案句，直接给出 52 weekly / 26 biweekly / 24 semimonthly / 12 monthly 的 52→12 梯度；紧接四行表格（Schedule / Runs in a year / Why it moves or stays fixed）；表后一句结论点明 weekly 52 最多、monthly 12 最少、26 × 14 = 364 所以 biweekly 有时到第 27 次。未只甩单点。
- **独家占比约三成**：全文 1,535 个英文单词，其中「From run count to run fee: the employer side of the calendar」章节 477 词，占 31.1%。
- **内链各一次、一句带过**：`/paycheck-deductions-by-pay-period/` 1 次（只说分工：那页算员工预扣年化、本页算雇主 run 费，未复述 annualization 公式或预扣表）；`/adp-vs-gusto/` 1 次（$948.00 ÷ 52 = $18.23/run，不当独家）；`/#worksheet` 1 次；`/#confirmation-checklist` 1 次。
- **无自造厂商价**：run 费只有 $75.00 off-cycle add-on、Patriot Basic $17.00/月+$4.00/员工=$684.00/年、Patriot Full Service $37.00/月+$5.00/员工=$1,044.00/年，均有出处并标 checked November 2026；常规每次 run 费写 pending、不填 0；未引用 talo 数字；未展开 27th paycheck 的支票金额或百分比。
- **算术逐条自洽**：26 ÷ 2 = 13 ✓；13 + 6 = 19 常规 run ✓；19 + 1 补发 = 20 总 run ✓；26 − 12 = 14 ✓；14 × P 与 19 × P 在 P 未公布时保持 pending ✓；补发费另立 pending，不写进账单公式 ✓。
- **格式**：head 与 body 开头严格照模板只换 title / description / canonical / dateModified；页尾精确 `</article></main><footer></footer></body></html>`；全文英文、零中文字符；所有金额两位小数；未修改其它文件，未创建第三个文件。
- **跨厂商不相加**：$1,044.00 是 Patriot 订阅年价、$75.00 是 Gusto 公布的补发 add-on，两者不同厂商，正文不求和、各自成账；$75.00 只作一次补发的参考价。
