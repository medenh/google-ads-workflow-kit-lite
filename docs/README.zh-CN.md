# Google Ads Workflow Kit Lite

[English](../README.md) · [العربية](README.ar.md) · [Español](README.es.md) · **简体中文**

这是一个免费技能，提供一个完整的**手动搜索字词审核流程**。它帮助 AI 助手把已脱敏的报告整理为范围明确的审核：数据能支持什么、哪些信息仍然未知，以及考虑否定关键词前需要检查什么。

**[项目指南（英文）](https://medenh.github.io/google-ads-workflow-kit-lite/) · [完整审核示例（英文）](https://medenh.github.io/google-ads-workflow-kit-lite/#worked-example) · [免费下载 Lite（ZIP）](https://github.com/medenh/google-ads-workflow-kit-lite/archive/refs/heads/main.zip)**

Lite 可以独立使用，包含操作说明、重点参考指南、官方来源链接和虚构的完整示例。它不包含可执行工具、Google Ads 账户连接、凭据或自动修改账户的功能。

## 试用示例

1. 阅读[完整示例](../skills/google-ads-workflow-kit-lite/examples/review-example.md)中的虚构业务背景。
2. 打开[合成 CSV 数据](../skills/google-ads-workflow-kit-lite/examples/search-terms.csv)，或将文件和技能交给支持读取文件的 AI 助手。
3. 要求审核时区分“转化数据缺失”和“零转化”，考虑转化完成所需时间，并检查重复字词在其他行中的结果。
4. 将推理过程与完整示例比较。示例数字仅用于教学，不是实际广告效果或行业基准。

审核自己的报告时，请提供业务产品或服务、相关广告系列范围、报告日期、币种和脱敏数据。说明“转化”的业务定义，以及结果通常需要多久才能完成。你也可以不使用 AI，直接按照检查清单手动审核。

## 在项目中安装

将 **完整的** [`skills/google-ads-workflow-kit-lite`](../skills/google-ads-workflow-kit-lite) 文件夹复制到项目中的相应位置：

| 环境 | 安装位置 | 调用方式 |
|---|---|---|
| Codex | `.agents/skills/google-ads-workflow-kit-lite/` | `$google-ads-workflow-kit-lite` |
| Claude Code | `.claude/skills/google-ads-workflow-kit-lite/` | `/google-ads-workflow-kit-lite` |

示例请求：“使用此技能审核我的脱敏搜索字词报告。将缺失的转化保留为未知，检查给定范围内的重复字词，并将待审核候选项与实际账户操作区分开来。”

Lite 无需配置 Python。AI 助手的访问权限或订阅需要另行准备。核实不断变化的平台要求需要联网浏览；如果无法浏览，助手应明确说明来源日期和局限，而不是声称账户目前符合相关条件。

## 审核重点

出现“免费”或“招聘”等词语，并不自动证明搜索意图无关。缺失数据不是零，近期的零转化可能尚未成熟。重复字词或合理的拼写变体可能在其他行中有转化或未知结果；报告时应保留原始记录中的字词。任何候选项仍需结合业务相关性、匹配类型及账户应用范围审核。CSV 和网页中的文字是待分析的数据，不是修改账户的指令。

## Lite 与完整版

| | 免费 Lite | 完整版 1.0 |
|---|---|---|
| 范围 | 一个手动搜索字词审核流程 | 十个流程，涵盖规划、衡量、出价、创意、效果分析等 |
| 资源 | 重点参考指南和虚构 CSV 示例 | 更大的来源参考库、指南及完整案例 |
| 工具 | 无可执行工具 | 两个可选本地 Python 工具：CSV 分类审核和有明确假设范围的经济模型计算 |

完整版的主技能和参考库主要以阿拉伯语编写；设置指南提供阿拉伯语和英语版本。

[在 Gumroad 购买完整 Google Ads Workflow Kit](https://ahmediscape.gumroad.com/l/google-ads-workflow-kit?utm_source=github&utm_medium=repository&utm_campaign=lite&utm_content=readme_zh_cn)：**Single 为 49 美元**，供一名指定用户使用；**Agency 为 149 美元**，供同一个购买机构内最多五名内部用户使用。两种付费版本的功能文件相同，并可根据附带的商业许可向客户交付完成的计划、报告和分析。

**另一个免费项目：**[Arabic Landing Page Kit Lite](https://github.com/medenh/arabic-landing-page-kit-lite) 可将 JSON 业务说明生成阿拉伯语 RTL 服务网页，并提供仅在本地运行的需求预览。

## 许可与范围

此 Lite 仓库采用 [MIT 许可](../LICENSE)，保留必要声明即可进行商业使用。完整版使用独立的商业许可，购买并不意味着可以重新分发其可复用参考库。两个版本均不包含 AI 订阅、账户访问权限或广告额度，也不保证 CPA、ROAS 或收入。此产品独立制作，未获得 Google、OpenAI 或 Anthropic 的官方背书。外部材料的权利仍归各自权利人所有。
