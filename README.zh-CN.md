# Search Passport

**不同市场的招聘者能找到同一个人吗？**

[English](README.md) · [案例](EXAMPLES.md) · [评测](tests/USAGE.md)

<a href="https://sebguo.github.io/agent-skills/media/search-passport-pro.mp4"><img width="64" height="64" src="https://sebguo.github.io/agent-skills/media/icons/search-passport-pro.png" alt="Search Passport Pro" title="Search Passport Pro"></a>

**[观看 30 秒演示 ↗](https://sebguo.github.io/agent-skills/#demo-search-passport-pro)**

> [!TIP]
> **[免费查看案例](EXAMPLES.md)**  
> 检查多语言网页的回链缺失  
> **[查看 Search Passport Pro · $19.99](https://www.agensi.io/r/SEBASTIANXYGUO?to=/skills/search-passport-pro&utm_source=gh_seo_zh_search1)**

> 两个市场搜到，一个明确无结果，一个超时，覆盖率怎么算？

Report 2/3 comparable searches if controls match and one unavailable.

## 选择一个任务

| 技能 | 示例问题 |
|---|---|
| [global-search-radar](skills/global-search-radar/SKILL.md) | 两个市场搜到，一个明确无结果，一个超时，覆盖率怎么算？ |
| [personal-entity-builder](skills/personal-entity-builder/SKILL.md) | 两份相同简介能确认同名者链接吗？ |
| [recruiter-search-optimiser](skills/recruiter-search-optimiser/SKILL.md) | 营销经理做过产品推广，如何匹配产品运营搜索？ |
| [ai-citation-auditor](skills/ai-citation-auditor/SKILL.md) | AI 提到我却链接到同名分析师，算有效引用吗？ |
| [github-discovery-engine](skills/github-discovery-engine/SKILL.md) | 安装命令的技能名过期了，如何修复仓库入口？ |
| [agent-skill-visibility-tracker](skills/agent-skill-visibility-tracker/SKILL.md) | 20 次浏览和 3 次克隆，有多少安装？ |
| [search-passport](skills/search-passport/SKILL.md) | 英文页指向西语页，西语页未回链，能通过多语验收吗？ |

## 单独安装

```sh
npx skills add SebGuo/search-passport --skill search-passport
```

按上表替换技能名。也可将目标目录复制到项目的 `.agents/skills/`，在新会话中用脱敏数据测试。运行 `python3 tests/check.py` 检查文件，实际回答需单独评测。

[Sebastian Guo](https://sebguo.github.io/profile/) · [All collections](https://github.com/SebGuo/fintech-agent-skills) · [Test prompts](tests/routes.json)

我销售这些工具，通过推广链接完成符合条件的购买时，我可能获得佣金。

## 免费版许可

[免费版 search-passport 说明文件](skills/search-passport/SKILL.md) 采用 [Mozilla Public License 2.0](skills/search-passport/LICENSE)。本次授权仅适用于该文件，不包括 Pro 产品、其他技能及未附许可声明的历史版本。
