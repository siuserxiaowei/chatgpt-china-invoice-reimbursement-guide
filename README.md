<div align="center">

# 2026 国内企业与高校科研 ChatGPT & Gemini 采购报销与合规开票自查手册

**面向国内研发团队、一般纳税人企业财务、行政采购及高校科研课题组，系统梳理 ChatGPT（Go / Plus / Pro 5x / Pro 20x & Codex）与 Gemini（Gemini Pro / Google AI Ultra 5x / 20x）采购中的票据合规边界、数电普票与 3% 专票抵扣算账、三流合一尽调、员工离职账号治理与 OA 报销附言模板**

[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/siuserxiaowei/chatgpt-china-invoice-reimbursement-guide?color=0f766e&label=Release)](https://github.com/siuserxiaowei/chatgpt-china-invoice-reimbursement-guide/releases)
[![Last Commit](https://img.shields.io/github/last-commit/siuserxiaowei/chatgpt-china-invoice-reimbursement-guide?color=2563eb)](https://github.com/siuserxiaowei/chatgpt-china-invoice-reimbursement-guide/commits/main)
[![GitHub Stars](https://img.shields.io/github/stars/siuserxiaowei/chatgpt-china-invoice-reimbursement-guide?style=flat&color=f59e0b)](https://github.com/siuserxiaowei/chatgpt-china-invoice-reimbursement-guide/stargazers)
[![Guides](https://img.shields.io/badge/Guides-5%20篇深度专题%20%2B%202%20套报销清单-10b981.svg)](#八2026-实操专题扩展github-pages-同步可读)

**简体中文** | [繁體中文](README_ZH-TW.md) | [English](README_EN.md)

[ChatGPT 充值与代充](https://payforgpt.com/) · [ChatGPT 国内开票](https://payforgpt.com/invoices) · [企业对公采购与 3% 专票](https://payforgpt.com/qiye-caigou) · [跨境税负对比计算器](https://payforgpt.com/tools/cross-border-tax-compare) · [三方比价与验收单生成器](https://payforgpt.com/tools/procurement-bid-acceptance-generator) · [关于 PayForGPT](https://payforgpt.com/about)

</div>

---

> 最后更新：`2026-12-05` · 配套在线免费工具均支持**免登录、纯本地计算**，可直接导出 OA 审批附件与三方比价验收单。

<p align="center">
  <img src="assets/01-zhihu-reimburse-3flow-flowchart.png" alt="海外 AI 订阅报销避坑：美元收据退单 vs 国内数电发票三流合一流程图" width="100%" />
</p>
<p align="center"><sub>图 1：海外美元收据常见财务退单路径 vs 国内正规数电发票“合同流、资金流、发票流”三流合一合规闭环</sub></p>

---

## 目录

- [一、为什么海外官网英文收据（Receipt / Invoice）常常被国内财务退单？](#一为什么海外官网英文收据receipt--invoice常常被国内财务退单)
- [二、三层财税审核口径：内部报销 vs 税前扣除 vs 3% 进项抵扣](#二三层财税审核口径内部报销-vs-税前扣除-vs-6-进项抵扣)
- [三、国内合规开票类目与红线（为什么严禁开“办公用品”）](#三国内合规开票类目与红线为什么严禁开办公用品)
- [四、人民币发票金额与账号内美元 Invoice 不一致怎么向财务解释？](#四人民币发票金额与账号内美元-invoice-不一致怎么向财务解释)
- [五、高校科研经费与研究生找导师报销 4 步闭环](#五高校科研经费与研究生找导师报销-4-步闭环)
- [六、免费在线自检、3% 专票抵扣试算与文档生成工具](#六免费在线自检6-专票抵扣试算与文档生成工具)
- [七、延伸阅读与 2026 完整专题矩阵（企业开票 + 多品类 + 港澳台）](#七延伸阅读与-2026-完整专题矩阵企业开票--多品类--港澳台)
- [八、2026 实操专题扩展（GitHub Pages 同步可读）](#八2026-实操专题扩展github-pages-同步可读)
- [🤝 Online Tools & Compliant Billing（在线免费工具与合规开票服务）](#-online-tools--compliant-billing在线免费工具与合规开票服务)
- [关联开源模板库与港澳台矩阵](#关联开源模板库与港澳台矩阵)

---

### 2026-12 口径更新与延伸入口

> **2026-12 开票口径更新**：国内合规企业主体开具的增值税专用发票已统一为 **3% 小规模/小微企业增值税专用发票**（1–4 席数电普票 0 加点当天开；5 席起或企业/高校对公支持 3% 专票、对公转账与盖章合同），旧版“6% 专票”表述已停用。开票与企业采购请付款前加专线微信 `siuserxiaowei`（小伟）核对抬头与付款方式（普通个人订单核单与售后维持客服微信 `TokenBuddy`）。


## 一、为什么海外官网英文收据（Receipt / Invoice）常常被国内财务退单？

1. **缺少中国大陆 18 位纳税人识别号与发票专用章**：OpenAI、Google 及 Apple App Store / Google Play 出具的仅为境外英文 PDF Receipt / Commercial Invoice，无法在国家税务总局全国增值税发票查验平台核验。
2. **汇率折算与三单不一致**：境外美元扣款经银行换汇后往往附带货币转换费，导致报销单金额、信用卡账单人民币入账金额与英文 PDF 美元原价三者对不上。
3. **缺少国内盖章采购合同与对公转账路径**：一般纳税人企业与高校实验室大额采购（如 5 席以上 Pro 200 / Codex 或 Gemini Ultra 研发席位）普遍要求“合同流、资金流、发票流”三流合一。

---

## 二、三层财税审核口径：内部报销 vs 税前扣除 vs 3% 进项抵扣

<p align="center">
  <img src="assets/02-zhihu-vat-normal-vs-special-matrix.png" alt="企业与工作室买 ChatGPT / Gemini：增值税普通发票（数电普票）vs 3% 增值税专用发票选型图" width="100%" />
</p>
<p align="center"><sub>图 2：小规模纳税人/高校零星报销（数电普票）vs 一般纳税人团队批量对公（3% 增值税专用发票）选型矩阵</sub></p>

| 审核层级 | 核心解决的问题 | 常见合规票据 | 财务核查重点 |
| :--- | :--- | :--- | :--- |
| **1. 公司内部报销** | 核销员工垫付或预付款 | 国内数电增值税普通发票 / 专用发票 | 抬头与 18 位税号准确、付款流水与发票同额、附订阅生效截图 |
| **2. 企业所得税税前扣除** | 计入研发费用或管理费用 | 国内数电普票 / 3% 专票 | 真实业务发生、与主营业务相关、合同/付款/验收闭环 |
| **3. 增值税进项税抵扣** | 抵减一般纳税人销项税额 | **3% 增值税专用发票**（一般纳税人开具） | 购方为一般纳税人、用于应税项目、对公打款三流合一 |

> **税点与 3% 专票净成本提醒**：采购前务必核对对方是否「仅开海外英文收据」「普票另收税点」或「事后不给补开」。在 **PayForGPT**（由正规国内开票主体开具数电发票）：
> - **1–4 席及个人/公务卡垫付**：ChatGPT（Go / Plus / 5x / 20x）与 Gemini（Pro / Ultra 5x / 20x）支持开具中国大陆正规数电普票，实时价格见 [实时价格目录](https://payforgpt.com/price) 与 [Gemini 专区](https://payforgpt.com/gemini-pro)；
> - **研发团队批量采购**：**ChatGPT 20x 满 5 套起 ¥1,520/套含 3% 增值税专用发票**，按 1.03 折算不含税净单价约 **¥1,475.73/套**、一般纳税人可抵扣进项税约 **¥44.27/套**，支持对公银行转账与电子签/盖章 PDF 采购合同。
> - 完整对照见 [代充 ChatGPT / Gemini 开发票总指南](https://payforgpt.com/chatgpt-invoice-reimbursement) 与 [含票税点算账对比](https://payforgpt.com/ai-subscriptions/chatgpt-invoice-tax-point-zero-markup-comparison)。

---

## 三、国内合规开票类目与红线（为什么严禁开“办公用品”）

- **推荐按真实服务内容核对的合法类目**：
  - `*生产生活服务*技术服务费`（研发与通用部门最常用）
  - `*信息技术服务*算力服务` / `*信息技术服务*云计算服务`
  - `*信息技术服务*软件开发服务` / `*信息技术服务*数据处理服务`
  - `*现代服务*办公服务` / `信息系统运行维护服务`
- **绝对红线**：**严禁要求供应商把 AI 订阅或技术服务改成“办公用品 / 耗材 / 餐饮”等与实际业务不符的货物类目**。替票或变更品名属于虚开发票，买卖双方均面临税务稽查与法律风险。
- 具体开票名称、税收分类编码及税率需结合真实交付内容与双方财务核对确认。

---

## 四、人民币发票金额与账号内美元 Invoice 不一致怎么向财务解释？

这是国内代充报销中最常见的问题：国内数电发票金额（人民币）与 ChatGPT / Google 账号 `Settings → Billing` 里的美元 Invoice 为什么对不上？

- **原因**：两者记录的是**两笔不同的交易**。美元 Invoice 是上游平台扣款记录；国内数电发票是您向国内服务商支付的人民币综合技术与开通服务费（含上游成本、支付通道、开通支持及国内税费）。
- **正确交单姿势（三单同额）**：报销时**只提交国内这一套人民币闭环材料**，不要把美元 Invoice 混交上去：
  1. 国内数电发票（PDF / OFD）
  2. 同金额支付宝或对公银行转账付款凭证
  3. 订单确认单 / 盖章采购合同 /《服务费用结算证明》
  4. 账号 `Settings → My Plan` 生效状态截图（仅作交付验收证明）

详细财务解释话术见：[代充发票金额和 ChatGPT Invoice 不一致能报销吗](https://payforgpt.com/ai-subscriptions/chatgpt-invoice-amount-vs-openai-invoice-difference)。

---

## 五、高校科研经费与研究生找导师报销 4 步闭环

1. **前置确认科目与信息办要求**：下单前问清楚院系科研秘书是否需要学校信息化办公室（网络中心）前置签字，以及课题经费卡偏好“技术服务费”“算力服务”还是“数据处理服务”。
2. **公务卡留痕或院系对公**：个人垫付可将本人科研公务卡绑定支付宝付款，保留支付宝账单详情与银行卡消费记录；课题组大额批量采购直接走学校对公银行转账。
3. **免密保护科研隐私**：账号常存有未发表论文、实验代码与基金申报书，**绝不交出账号密码或验证码**；若 ChatGPT 开通流程需按指引提供一次性临时 Session JSON，须确认系统不入库保存并在开通后于 ChatGPT「设置 → 安全」点击「退出所有设备」撤销旧会话。
4. **备齐 4 件套交财务**：国内数电发票 + 公务卡/对公付款记录 + 科研采购说明/验收单 + 订阅生效截图。

本仓库 `templates/` 目录已附可直接复制使用的模板：
- [企业与个人报销材料自查清单](templates/reimbursement-checklist.md)
- [高校课题组 / 研究生找导师报销申请模板](templates/university-grant-application.md)

---

## 六、免费在线自检、3% 专票抵扣试算与文档生成工具

如需在线测算人数、月数与 3% 专票进项税抵扣，或直接导出带完整字段的立项说明、合同草稿与《服务费用结算证明》，可使用以下免费工具（免登录、纯本地运行）：

- **跨境无票 vs 国内 3% 专票真实税负对比计算器（2026-12-02 新增）**：[https://payforgpt.com/tools/cross-border-tax-compare](https://payforgpt.com/tools/cross-border-tax-compare) — 一键测算境外无票自刷、代扣代缴与国内 3% 专票抵扣后的真实综合税负差异。
- **高校与企业 AI 采购三方比价表与项目验收单一键生成器（2026-12-02 新增）**：[https://payforgpt.com/tools/procurement-bid-acceptance-generator](https://payforgpt.com/tools/procurement-bid-acceptance-generator) — 免登录纯本地生成可直接用于科研财务与行政审批的三方比价表与项目验收单。
- **ChatGPT & Gemini 企业采购预算与 3% 专票抵扣试算器（含一键复制老板/财务报价说明）**：[https://payforgpt.com/qiye-caigou#procurement-calculator](https://payforgpt.com/qiye-caigou#procurement-calculator)
- **报销合规 30 秒自检工具**：[https://payforgpt.com/tools/invoice-reimbursement-check](https://payforgpt.com/tools/invoice-reimbursement-check)
- **采购立项说明 / 合同草稿 / 服务费用结算证明生成器**：[https://payforgpt.com/tools/procurement-docs-generator](https://payforgpt.com/tools/procurement-docs-generator)
- **AI 订阅含票总成本计算器**：[https://payforgpt.com/tools/subscription-cost-calculator](https://payforgpt.com/tools/subscription-cost-calculator)
- **AI 访问与官网结账 6 维环境自检（简/繁双语）**：[https://payforgpt.com/tools/env-check](https://payforgpt.com/tools/env-check)
- **ChatGPT 降智与 PoW 难度检测（简/繁双语）**：[https://payforgpt.com/tools/jiangzhi-check](https://payforgpt.com/tools/jiangzhi-check)
- **账号风控下单前 30 秒自检**：[https://payforgpt.com/tools/account-precheck](https://payforgpt.com/tools/account-precheck)
- **Codex 与双模型订阅 ROI 计算器（2026-12 新增）**：[https://payforgpt.com/tools/codex-pro-roi-calculator](https://payforgpt.com/tools/codex-pro-roi-calculator) — 测算 ChatGPT Plus / 5x / 20x 与双模型组合在不同研发吞吐量下的性价比。
- **Codex / Antigravity / Claude 额度重置倒计时与 PST 换算（2026-12 新增）**：[https://payforgpt.com/tools/quota-reset-tracker](https://payforgpt.com/tools/quota-reset-tracker) — 实时跟踪主流 AI 编码订阅的额度刷新窗口。
- **AI 订阅 KYC 与封号风险自查（2026-12 新增）**：[https://payforgpt.com/tools/kyc-ban-risk-check](https://payforgpt.com/tools/kyc-ban-risk-check) — 覆盖 Claude、ChatGPT、Gemini 的地区、支付与登录风控信号自查。
- **境外 AI 订阅付款失败排查与多币种预算（2026-12 新增）**：[https://payforgpt.com/tools/payment-decline-check](https://payforgpt.com/tools/payment-decline-check) — 定位常见拒付原因并对比多币种实际支出。
- **ChatGPT Session JSON 本机安全检查（2026-12 新增）**：[https://payforgpt.com/tools/session-inspector](https://payforgpt.com/tools/session-inspector) — 纯浏览器本地解析检查临时 Session 结构与有效期，数据不上传服务器。

---

## 七、延伸阅读与 2026 完整专题矩阵（企业开票 + 多品类 + 港澳台）

<p align="center">
  <img src="assets/03-b2b-december-closing-timeline.png" alt="2026 年 12 月企业与高校 AI 采购关账时间轴：4 步拿到当年数电发票" width="100%" />
</p>
<p align="center"><sub>图 3：2026 年 12 月企业 / 高校年底财务关账 4 步节点（建议提前预留 3–5 个工作日走对公审批与三流核验）</sub></p>

### 0. 2026-12 最新实测指南、开票实务与模型对比（2026-12-05 新增）
- [ChatGPT 开票必读：个人转账不能补开单位票，对公与公务卡合规开票指南](https://payforgpt.com/ai-subscriptions/chatgpt-personal-advance-reissue-domestic-vat-invoice-guide) — 明确员工个人垫付、公务卡与企业对公转账在三流合一及补开单位发票上的合规边界。
- [12 月企业年底关账采购 AI 软件：当天开票、付款截止日与跨年分批开通清单](https://payforgpt.com/ai-subscriptions/december-year-end-budget-ai-procurement-same-day-invoice) — 年底关账付款截止日、数电发票开具节奏与跨年分批履约核对表。
- [企业跨年采购 ChatGPT：一次付款开票后的预付核对、分批开通台账与月末交接](https://payforgpt.com/ai-subscriptions/cross-year-ai-subscription-prepaid-invoice-accounting-guide) — 跨年服务期预付账款摊销、席位台账管理与月末财务交接要点。
- [国自然与高校科研经费结题报销 ChatGPT、Gemini：发票品名与公务卡凭证清单](https://payforgpt.com/ai-subscriptions/nsfc-research-fund-chatgpt-gemini-invoice-category-guide) — 针对国自然与高校结题审计的合法开票品名、公务卡流水与验收留痕清单。
- [企事业单位电子签采购 AI 订阅：OA 立项、签署授权、对公付款与逐席验收归档](https://payforgpt.com/ai-subscriptions/e-signature-contract-ai-subscription-oa-approval-guide) — 梳理电子签章合同授权、OA 立项、对公打款与逐席交付归档闭环。
- [2027 Q1 企业 AI 年度预算立项模板：GPT-6.2、Codex、Gemini 混采测算](https://payforgpt.com/ai-subscriptions/2027-q1-enterprise-ai-budget-proposal-template-guide) — 2027 Q1 研发与业务部门多模型混采预算测算与汇报框架。
- [AI 代充平台发票合规横向对比清单](https://payforgpt.com/compare/daichong-invoice-compliance) — 对比海外收据、个人代开与国内正规数电普票 / 3% 专票渠道的合规差异。
- [GPT-6.2 Astra/Sol 与 Claude Fable 5.2/Opus 5.5 怎么选？写代码与防封对比](https://payforgpt.com/blog/gpt-6-2-astra-sol-vs-claude-fable-5-2-opus-5-5-guide-2026) — 企业研发选型实测对比编码能力、额度窗口与地区风控差异。
- [GPT-6.2 Astra/Sol 与 Gemini 4 Neon/Carbon 怎么选？榜单实测与订阅决策指南](https://payforgpt.com/blog/gpt-6-2-astra-sol-vs-gemini-4-neon-carbon-guide-2026) — 多模态、长上下文与团队订阅成本横向评估。
- [GPT-6.2 Astra 与 DeepSeek V4.1 Flash 怎么选？免费版够用吗与高频工作对比](https://payforgpt.com/blog/gpt-6-2-astra-vs-deepseek-v4-1-flash-free-enough-2026) — 区分免费替代边界与付费席位刚需场景，避免团队过度采购。

### 1. 2026 年 12 月年底关账、多模型企业开票与科研报销专题（2026-12-02 新增）
- [2026 年 12 月年底预算关账与跨年 AI 集中采购开票实操指南](https://payforgpt.com/ai-subscriptions/year-end-december-ai-budget-procurement-vat-invoice-guide) — 年底预算消化、跨年服务期合同与年底前开票截止节点实操。
- [12 月 Codex 共享额度与 GPT-6.2 研发团队预算重算与 3% 专票指南](https://payforgpt.com/ai-subscriptions/december-codex-shared-usage-gpt-6-2-team-budget-vat-guide) — 研发团队 Codex 共享额度与 GPT-6.2 席位配置、预算重算及 3% 专票合规。
- [Gemini 4 Neon／Google AI Ultra 与 Antigravity 企业采购合规开票指南](https://payforgpt.com/ai-subscriptions/gemini-4-neon-antigravity-enterprise-procurement-invoice-guide) — Gemini 4 Neon、Google AI Ultra 及 Antigravity 团队采购对公转账与合规开票方案。
- [境外 AI 发票代扣代缴 6% 增值税与国内 3% 专票三流合一对比](https://payforgpt.com/ai-subscriptions/cross-border-ai-invoice-vat-withholding-vs-domestic-special-invoice) — 拆解境外无票／代扣代缴 6% 增值税与国内 3% 专票三流合一的税负与合规边界。
- [公司买 ChatGPT／Gemini 会计分录与高企研发加计扣除辅助账指南](https://payforgpt.com/ai-subscriptions/ai-subscription-accounting-entries-rd-super-deduction-guide) — AI 订阅费用记账科目、会计分录示例与高企研发费用加计扣除辅助账要点。
- [高校国自然纵向横向课题买 ChatGPT／Gemini 报销科目与比价验收模板](https://payforgpt.com/ai-subscriptions/university-research-grant-ai-budget-categories-contract-template) — 覆盖国自然纵向与横向课题经费报销科目匹配、三方比价表与验收单规范。
- [企业采购 Cursor／Claude／Midjourney／Copilot／Gemini／ChatGPT 开票与报销边界总览](https://payforgpt.com/ai-subscriptions/cross-platform-ai-tools-enterprise-invoice-reimbursement-hub) — 一文梳理主流跨平台 AI 工具的官方票据现状、国内开票与企业报销边界。

### 2. 多品类与研发团队企业开票（2026-11-29 新增）
- [Gemini Pro 与 Google AI Ultra（5x／20x）企业采购、对公转账与数电发票指南](https://payforgpt.com/ai-subscriptions/gemini-pro-ultra-enterprise-procurement-invoice-guide)（直达方案：[Gemini Pro](https://payforgpt.com/gemini-pro) · [Google AI Ultra](https://payforgpt.com/google-ai-ultra)）
- [Claude Pro 与 Claude Code 企业采购报销与合规开票边界指南](https://payforgpt.com/ai-subscriptions/claude-pro-claude-code-enterprise-invoice-procurement-guide)（注：仅作合规边界科普，当前无 Claude Pro 自动发货库存）
- [研发团队批量采购 ChatGPT Pro 20x 与 Codex：三流合一、合同验收与 3% 专票指南](https://payforgpt.com/ai-subscriptions/codex-pro-20x-dev-team-three-flow-invoice-guide)
- [企业 AI 订阅采购立项与预算汇报模板（5 人／20 人／50 人成本与税票测算）](https://payforgpt.com/ai-subscriptions/enterprise-ai-procurement-proposal-budget-template)
- [企业采购 ChatGPT 供应商尽调清单：三流合一、对公主体与真伪核验 8 步法](https://payforgpt.com/ai-subscriptions/enterprise-ai-vendor-due-diligence-three-flow-checklist)
- [公司给员工买 ChatGPT 后离职怎么办？企业 AI 账号归属、交接与回收治理手册](https://payforgpt.com/ai-subscriptions/company-ai-account-offboarding-governance-guide)
- [ChatGPT 报销附言、费用事由与审批理由怎么写不被财务打回？（6 套可直接复制模板）](https://payforgpt.com/ai-subscriptions/chatgpt-reimbursement-memo-approval-note-templates)

### 3. 分行业与核心开票专题
- [代充 ChatGPT / Gemini 能开发票吗？大陆数电普票、3% 专票与对公合同](https://payforgpt.com/chatgpt-invoice-reimbursement)
- [PayForGPT 正规国内开票主体数电普票与 3% 增值税专票样票与类目说明](https://payforgpt.com/invoices)
- [企业对公采购 ChatGPT 与 Gemini：3% 增值税专票与盖章合同](https://payforgpt.com/qiye-caigou)
- [小规模纳税人、工作室与个体户买 ChatGPT 怎么开票报销？普票与入账指南](https://payforgpt.com/ai-subscriptions/small-scale-taxpayer-studio-chatgpt-invoice-guide)
- [买 ChatGPT 报销被财务打回 6 大退单原因与补救清单](https://payforgpt.com/ai-subscriptions/chatgpt-invoice-reimbursement-rejected-fix-guide)
- [跨境电商、外贸与 MCN 团队 5–50 席批量采购与 3% 专票指南](https://payforgpt.com/ai-subscriptions/cross-border-ecommerce-mcn-chatgpt-team-invoice-guide)
- [香港公司、大湾区跨境团队与内地分公司采购 ChatGPT 怎么开票与报销？](https://payforgpt.com/ai-subscriptions/hk-company-mainland-entity-chatgpt-invoice-reimbursement-guide)
- [国企、事业单位、公立医院与律所采购 ChatGPT：比价单、资质核验与数电票验收指南](https://payforgpt.com/ai-subscriptions/state-owned-hospital-law-firm-chatgpt-procurement-invoice-guide)
- [高新技术企业与软件公司采购 ChatGPT / Codex：研发费用归集与 3% 专票实操](https://payforgpt.com/ai-subscriptions/high-tech-rd-expense-super-deduction-chatgpt-invoice-guide)
- [高校科研经费与课题组公务卡报销 ChatGPT 完整指南](https://payforgpt.com/ai-subscriptions/university-research-grant-chatgpt-reimbursement-guide)

### 4. 港澳台團隊採購與付款專題（繁體中文 & English）
- [香港及澳門公司採購 ChatGPT Plus／Pro（5x／20x）指南：團隊開通、報銷單據與大灣區內地發票對接](https://payforgpt.com/zh-hant/region/hong-kong-macau-company-chatgpt-procurement-guide)
- [香港信用卡唔得（HSBC／中銀／恒生／ZA Bank／Mox）訂閱 ChatGPT 實測排查](https://payforgpt.com/zh-hant/region/hong-kong-chatgpt-plus-payment)
- [香港 Gemini Pro 與 Google AI Ultra（5x／20x）地區限制與 2026 訂閱方案](https://payforgpt.com/zh-hant/region/hong-kong-gemini-pro-ultra-subscription-guide)
- [澳門 ChatGPT Plus／Pro 信用卡拒付與 MPay（澳門通）實測指南](https://payforgpt.com/zh-hant/region/macau-chatgpt-mpay-card-declined-guide)
- [台灣買 ChatGPT 填統編、5% 營業稅與公司報帳指南](https://payforgpt.com/zh-hant/region/taiwan-chatgpt-invoice-tax-id-company-reimbursement)
- [How to Pay for ChatGPT Plus & Pro in Hong Kong (2026 English Guide)](https://payforgpt.com/en/hong-kong-chatgpt-plus-payment)

---

## 八、2026 实操专题扩展（GitHub Pages 同步可读）

- [企业采购 ChatGPT 对公转账与 3% 增值税专票合规指南](guides/chatgpt-corporate-bank-transfer-vat-invoice.md)
- [高校科研经费与课题组公务卡报销 ChatGPT 全流程指南](guides/chatgpt-university-research-grant-reimbursement.md)
- [ChatGPT Plus 支付失败、信用卡被拒与野卡（WildCard）替代方案](guides/chatgpt-payment-failed-and-wildcard-alternatives.md)
- [ChatGPT Plus vs Pro（10x / 20x / 500）区别与 Codex 订阅选购指南](guides/chatgpt-plus-vs-pro-and-codex-guide.md)
- [ChatGPT 代充安全吗？拼车合租风险与 PayForGPT 主体边界说明](guides/payforgpt-entity-and-daichong-safety-faq.md)

---

## 🤝 Online Tools & Compliant Billing（在线免费工具与合规开票服务）

本手册由 **[PayForGPT](https://payforgpt.com/)** 持续整理与维护，旨在帮助中国大陆企业财务、研发团队及高校课题组合规解决 AI 订阅采购、三流合一与增值税开票问题。

| 业务场景 | 支付与票据支持 | 政策与直达入口 |
| :--- | :--- | :--- |
| **研发团队批量对公采购** | 对公银行转账 + 电子签/盖章采购合同 + **3% 增值税专用发票** | **ChatGPT 20x 满 5 套起 ¥1,520/套含 3% 增值税专用发票** → [企业对公采购专区](https://payforgpt.com/qiye-caigou) |
| **个人 / 小团队 / 科研公务卡垫付** | 支付宝实名支付 / 人工对公转账 + 中国大陆正规数电普票 / 专票 | 实时目录报价与方案见 → [实时价格目录](https://payforgpt.com/price) · [Gemini Pro / Ultra](https://payforgpt.com/gemini-pro) |
| **免费 B2B 财税与比价自检工具** | 免登录、零上传、纯浏览器本地计算 | [3% 专票试算器](https://payforgpt.com/qiye-caigou#procurement-calculator) · [跨境税负对比](https://payforgpt.com/tools/cross-border-tax-compare) · [比价验收生成器](https://payforgpt.com/tools/procurement-bid-acceptance-generator) |

> **合规与透明边界说明**：
> - **独立第三方定位**：[PayForGPT](https://payforgpt.com/) 为独立第三方数字订阅与订单履约支持服务站（非 OpenAI、Google 或 Anthropic 官方），与名称近似的其他网站无任何关联。
> - **支付与发票边界**：仅支持**支付宝（Alipay）**与**中国大陆企业对公/人工银行转账**（**不支持微信支付，不支持 USDT 等加密货币**）；开具中国大陆正规数电增值税普通发票或 **3% 增值税专用发票**（完整对公与开票资料可登录工作台后联系专属客服微信索取）。
> - **库存边界**：当前支持 ChatGPT 与 Gemini 订阅履约与开票，**暂无 Claude Pro 自动发货库存**。
> - **退款政策边界**：常规订单遵循**充值失败全额退款**；Gemini 土耳其区订阅遵循**质保订阅，非违规掉订阅按剩余天数按比例退款，封号不换**。完整条款请查阅 [PayForGPT 退款政策](https://payforgpt.com/refund)。
> - **免责声明**：本手册仅为企业行政、研发团队与高校师生整理的一般性流程参考，不构成正式税务或法律意见。具体报销入账科目、企业所得税税前扣除及增值税进项税额抵扣，请以贵单位财务制度及主管税务机关要求为准。

---

## 关联开源模板库与港澳台矩阵

| 开源仓库 | 核心定位 | 适合人群 | 在线阅读（GitHub Pages） |
| :--- | :--- | :--- | :--- |
| **[chatgpt-china-invoice-reimbursement-guide](https://github.com/siuserxiaowei/chatgpt-china-invoice-reimbursement-guide)**（本仓库） | 2026 国内企业与高校科研 ChatGPT & Gemini 采购报销与合规开票全量自查手册 | 一般纳税人企业财务、小规模/工作室、高校师生 | [打开网页版](https://siuserxiaowei.github.io/chatgpt-china-invoice-reimbursement-guide/) |
| **[chatgpt-china-enterprise-reimbursement-kit](https://github.com/siuserxiaowei/chatgpt-china-enterprise-reimbursement-kit)** | OA 报销附言、会计分录、高校比价验收模板库 + Python 3% 专票税负试算 CLI | 企业行政、研发负责人、高校科研助理 | [打开网页版](https://siuserxiaowei.github.io/chatgpt-china-enterprise-reimbursement-kit/) |
| **[hk-macau-chatgpt-guide-2026](https://github.com/siuserxiaowei/hk-macau-chatgpt-guide-2026)** | 2026 港澳台繁體 + 香港英文 ChatGPT & Gemini 付款與報帳實戰手冊 | 香港/澳門/台灣個人與大灣區跨境團隊 | [打開網頁版](https://siuserxiaowei.github.io/hk-macau-chatgpt-guide-2026/) |
| **[chatgpt-env-pow-doctor](https://github.com/siuserxiaowei/chatgpt-env-pow-doctor)** | 零依赖 Node.js / Python CLI + Agent Skill：实测 ChatGPT / Codex / Gemini 降智 PoW、IP/ASN 风险与节点延迟 | 开发者、港澳台与内地重度 AI 用户 | [打开仓库](https://github.com/siuserxiaowei/chatgpt-env-pow-doctor) |
| **[ai-subscription-codex-invoice-handbook](https://github.com/siuserxiaowei/ai-subscription-codex-invoice-handbook)** | 2026 AI 订阅档位、Codex CLI 配置模板、国内 3% 专票核对与港澳台排障速查手册 | 终端开发者、技术负责人、企业采购 | [打开仓库](https://github.com/siuserxiaowei/ai-subscription-codex-invoice-handbook) |

---

## 每周健康监测与 Star History

仓库配置了 GitHub Actions 每周一自动校验核心工具链接与本地指南完整性，最新巡检报告见 [`HEALTH.md`](HEALTH.md)。

<a href="https://star-history.com/#siuserxiaowei/chatgpt-china-invoice-reimbursement-guide&Date">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=siuserxiaowei/chatgpt-china-invoice-reimbursement-guide&type=Date&theme=dark" />
    <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=siuserxiaowei/chatgpt-china-invoice-reimbursement-guide&type=Date" />
    <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=siuserxiaowei/chatgpt-china-invoice-reimbursement-guide&type=Date" width="100%" />
  </picture>
</a>
