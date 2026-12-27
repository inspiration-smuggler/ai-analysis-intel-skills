# AI 专业分析与情报技能

> 命理排盘、投资分析、免费福利核实与限时抓取

作者：[inspiration-smuggler](https://github.com/inspiration-smuggler)

一个融合技能（Skill）：把命理排盘、投资分析、免费福利地区资格核实、秒级现货抓取四类分析与情报工作，合并成一份 `SKILL.md` 加 `references/` 方法卡。四个模块共用同一套骨架——先核实再开口、结论挂证据、口径先声明、判断留痕可对账、边界写死不越。

## 能干什么

- **命理排盘**：八字排盘+解读、周易六爻起卦、起名/测名、道家养生知识问答。排盘靠确定性算法（lunar-python + sxtwl 双库交叉校验，脚本内嵌在 references），解读按原典分层取典（子平真诠定格程序、穷通宝鉴调候、滴天髓气机、增删卜易用神体系），模型绝不心算干支与卦象；定位为传统文化研究与娱乐参考。
- **投资分析**：黄金、白银、BTC、ETH、A股大盘（上证/沪深300/创业板）的趋势与关键位、宏观驱动核对、双情景推演与仓位风险测算。价格双源核对并标注时点，只给情景不给预言，每次判断留痕以便事后对账；不承诺收益、不代替下单。
- **免费福利核实**：核实免费领取和羊毛巡逻条目在用户账号地区下是否真的能领、官方截止时间是否准确。先过地区门再登记通知，巡逻报告固定行式、交付前逐条审计，缺字段扣下不发。
- **秒级现货抓取**：现货只存活几秒到几分钟、必须在登录后的操作页上领取时，蹲在操作点上、动作预置、靠页面自动更新，用蹲守代替轮询公开页。

## 模块表

| 模块 | 内容 | 细则 |
|---|---|---|
| 命理排盘 | 八字/六爻/起名/养生，算法排盘+原典解读+合规话术 | `references/mingli-*.md`、`references/zhouyi-guaci.md` |
| 投资分析 | 趋势关键位、五类资产驱动卡、双情景、风险管理、输出模板与判断日志 | `references/investment-driver-cards-and-templates.md` |
| 免费福利核实 | 地区资格门、登记通知、巡逻交付闸门、更正已发条目 | `references/free-deal-patrol-gate.md` |
| 秒级现货抓取 | 秒级场景判断、渠道竞争比较、登录态守候纪律 | `references/time-critical-grab-checklist.md` |

## 安装方法

1. 克隆本仓库：`git clone https://github.com/inspiration-smuggler/ai-analysis-intel-skills.git`
2. 把整个仓库目录复制到你的 Agent 技能目录即可（核心是根目录 `SKILL.md`，`references/` 随附）；
3. 没有 Agent 的，把 `SKILL.md` 全文发给大模型（Muse / 豆包 / Gemini 等）并说明任务，同样生效；需要方法卡细则时再附上对应 `references/` 文件。
4. 命理排盘脚本在 `references/mingli-paipan-scripts.md` 内，保存为 `.py` 后 `pip install lunar-python sxtwl` 即可运行。

## 许可

本仓库采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/deed.zh-hans)（知识共享 署名-非商业性使用 4.0 国际）许可，全文见 [LICENSE](LICENSE)。

- **可以**：下载、学习、个人使用；二次修改后署名分享（须注明作者 inspiration-smuggler 及原仓库链接，并说明所做修改）。
- **不可以商用**：不得将本仓库内容用于商业目的，包括但不限于付费上架、打包售卖、作为商业产品/服务的组成部分或为其引流获利。商用须事先取得作者书面授权。
- 个别方法论源自公开项目再原创重写，文内已标注来源与授权边界，请保留标注。

Licensed under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may download, study, use it for personal purposes, and share adaptations with attribution. **Commercial use is prohibited** — including paid listing, resale, or use in commercial products/services — without prior written permission from the author.

## 更新日志

- **2026-12-27**：许可变更 MIT → CC BY-NC 4.0（可下载使用、署名分享，禁止商用，商用须作者书面授权）。
