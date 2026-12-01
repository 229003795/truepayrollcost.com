# 2026-11-29 · quote-to-first-year-cost 自审表

- 新页：`src/quote-to-first-year-cost/index.html`，canonical `https://truepayrollcost.com/quote-to-first-year-cost/`
- 口径：只用本站已发布页面的算术与用户提供的真前三描述；没有抓取、实测或编造任何厂商报价。

## 1. 文中每一处数字 → 来源 → 是否实读该 URL

| 文中数字 / 表述 | 在页面中的用途 | 来源 URL | 是否实读该 URL |
| --- | --- | --- | --- |
| $948.00（Y1 小计） | 首屏答案、Y1/Y2 对照表、Gusto Simple 五人年订阅 | 本站 `/paychex-vs-gusto/`；本站 `/how-much-does-payroll-cost/`（$948 为四档之一） | 是（本会话已读两页正文） |
| $984.00（Y2 小计） | 首屏答案、Y1/Y2 对照表 | 本站 `/paychex-vs-gusto/` | 是 |
| $36.00（差额） | 首屏答案、renewal bridge、FAQ | 本站 `/paychex-vs-gusto/`（$96 waiver − $60 setup） | 是 |
| $780.00、$3,480.00（区间端点） | 首屏位置句、source-note | 本站 `/how-much-does-payroll-cost/`；交叉核对 `records/2026-11-28-payroll-cost-official-price-recheck.md` | 是 |
| 「四档中的第二档」 | 首屏位置判断 | 本站 `/how-much-does-payroll-cost/`（Square $780 / Gusto Simple $948 / Gusto Plus $1,680 / Gusto Premium $3,480） | 是 |
| $20.00/月、$24.00/笔、首年 4 笔豁免、$60.00 setup、$120.00 年度经常性费用、每年 26 笔 | 算术演示的输入假设，明确标为 authored，不是厂商价 | 本站 `/paychex-vs-gusto/` 的 example-note | 是 |
| $240.00、$528.00、$624.00、$0.00 | Y1/Y2 对照表逐行 | 本站 `/paychex-vs-gusto/` 的两年表 | 是 |
| $96.00 run waiver、$60.00 setup 退出 | bridge 说明；只作合同条款算术演示，不断言续约政策 | 本站 `/paychex-vs-gusto/` | 是 |
| introductory base $44.00 + $6.50 × N；regular base $88.00 + $6.50 × N | intro→regular 模型 | 本站 `/quickbooks-payroll-pricing/` | 是 |
| $229.50、$1,084.50、$1,314.00（首年）、$1,446.00（regular-price year）、$132.00、$918.00、$396.00 | intro→regular 小表及说明；$1,446.00 明确为 unchanged-rate 情景，非续约保证 | 本站 `/quickbooks-payroll-pricing/` | 是 |
| “A missing fee is Pending confirmation, not zero.”；“Enter a confirmed zero for an included charge. Leave an unquoted amount blank: the calculator will retain pending confirmation and disable export.” | 未知项原文引用 | 本站 `/quickbooks-payroll-pricing/` 与 `/paychex-vs-gusto/` | 是 |
| `/#worksheet`、`/#confirmation-checklist`、`/#costs` | 计算器、确认清单、方法入口 | 本站 `src/index.html` 三个锚点 | 是 |
| 「three pages currently rank at the top」（名次） | 方法段背景 | 用户 2026-11-29 实拍（本会话未独立实拍） | 不适用（未实拍，见第 3 节） |
| 「per-person monthly range / four-part formula / team-size price table / published base + per-employee + annualized subtotals / year-end forms and setup outside headline price」 | 只作「区间与公布价」的结构性描述；**未取用任何具体价格数字** | fridayapp.com/how-much-does-payroll-cost-per-employee；talo.com/costs/payroll-services-cost；bluecloudcpa.com/guides/how-much-does-payroll-cost-small-business | fridayapp：是（前序会话正文实读）；talo：**否，网络不可达**（仅依据已知描述）；bluecloudcpa：是（前序会话正文实读） |

## 2. 差集缺口一句

三篇真前三都停在「区间 / 按规模均价表 / 公布价清单」：fridayapp 给每人每月区间与四要素公式，talo 给人数档价格表，bluecloudcpa 列全公布价并点出 W-2/year-end/setup 是不在 headline price 里的 line items；没有任何一篇把「手上这张写着的报价 → 第一年真成本 → 第二年差额 → 未报价项保持 pending」走完——它们的目标读者是「找市场价」，不是「执行一张具体合同的算术」，所以既没有 Y1→Y2 桥接，也没有未知项处置规则。本站计算器恰好以这三步为骨架，这就是本页的差集。

## 3. 方法偏差声明（存档原口径；2026-12-01 公开页已按用户要求改写）

以下为 2026-11-29 建页时的内部记录，不再出现在正文：

- 名次来自用户 2026-11-29 实拍；本会话未独立实拍 SERP（扩展掉线、无 Chrome），因此不复述任何排名变化或新增结果。
- fridayapp 与 bluecloudcpa 正文在前序会话中实读；本页只用其「给区间 / 给公布价」这一结构性事实，**不引用其任何具体价格数字当事实**。
- talo 正文未读到（网络不可达）；本页只用用户提供的「按人数档价格表」这一已知描述，**不引用其任何具体数字**，并在正文 source-note 中明示该页打不开。

2026-12-01 起正文实际口径（用户要求）：
- `We did not independently capture a live SERP for this comparison.`
- `We have since removed talo from our benchmark set, so it is not cited here.`
- talo 不再列为 three highest-ranked guides 之一；标题改为 `Where the published-price guides stop`，正文 `None of the three` 改为 `None of these guides`。全站 talo 口径与 how-many-pay-periods-in-a-year 页一致。
- 本站三个页面（`/paychex-vs-gusto/`、`/quickbooks-payroll-pricing/`、`/how-much-does-payroll-cost/`）正文在本会话中实读；首页三个锚点也已核对。
- 未宣称实测过任何厂商报价；$948.00→$984.00 与 $1,314.00→$1,446.00 均标为算术演示 / unchanged-rate 情景，不是厂商续约政策或保证。
- 未写「3 年预测」等本站不存在的模型。

## 4. 首屏与占比核查

- 首屏区间句**给出位置**：`<h1>` 后第一段以 `<p><strong>` 开头，先给 $948.00 → $984.00 / $36.00 的答案，再给 $780.00–$3,480.00 区间，并说明该数是区间「low-to-middle、靠近下沿、四档中的第二档」，读者不下拉即可定位。
- 独家占比**约三成**：全文 963 个英文单词，其中「Walk one written quote all the way through」章节 301 词，占 31.3%。
- 结构：head 与 body 开头严格照模板；页尾显式 `</article></main><footer></footer></body></html>`；所有金额两位小数；未修改其它文件，未创建第三个文件。
