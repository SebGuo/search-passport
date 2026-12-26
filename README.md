# Search Passport

**Can a recruiter find the same person in two markets?**

[简体中文](README.zh-CN.md) · [Examples](EXAMPLES.md) · [Test guide](tests/USAGE.md)

> Two markets returned my page, one showed zero results and one timed out. What is coverage?

Report 2/3 comparable searches if controls match and one unavailable.

## Pick a task

| Skill | Try asking |
|---|---|
| [global-search-radar](skills/global-search-radar/SKILL.md) | Two markets returned my page, one showed zero results and one timed out. What is coverage? |
| [personal-entity-builder](skills/personal-entity-builder/SKILL.md) | Can two identical biographies confirm a sameAs link? |
| [recruiter-search-optimiser](skills/recruiter-search-optimiser/SKILL.md) | Target product operations with a marketing title and documented rollout work. |
| [ai-citation-auditor](skills/ai-citation-auditor/SKILL.md) | An AI answer names me but links to another analyst. Is that a citation for me? |
| [github-discovery-engine](skills/github-discovery-engine/SKILL.md) | README uses an outdated skill slug. How should I improve discovery? |
| [agent-skill-visibility-tracker](skills/agent-skill-visibility-tracker/SKILL.md) | 20 views and three clones. How many installs? |
| [search-passport](skills/search-passport/SKILL.md) | English links to Spanish, but Spanish has no alternate back. Is the rollout ready? |

## Optional Pro workflow

The free instructions work independently. For repeated checks, the Pro package adds local CSV processing, an Excel template and an example report.

- $19.99 · [Check multilingual page snapshots for missing return links](https://www.agensi.io/r/SEBASTIANXYGUO?to=/skills/search-passport-pro&utm_source=searchpassport)

I may earn a commission if you register through this link and make a qualifying purchase.

## Install one skill

```sh
npx skills add SebGuo/search-passport --skill global-search-radar
```

Replace the slug with any linked name. Alternatively, copy its folder into `.agents/skills/` and start a fresh session with redacted input. Run `python3 tests/check.py` to verify files. Grade agent responses separately.

[Sebastian Guo](https://sebguo.github.io/profile/) · [All collections](https://github.com/SebGuo/fintech-agent-skills) · [Test prompts](tests/routes.json)
