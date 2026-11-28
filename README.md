# Google Ads Workflow Kit Lite

**English** · [العربية](docs/README.ar.md) · [Español](docs/README.es.md) · [简体中文](docs/README.zh-CN.md)

A free skill for one complete, manual **Search Terms Review**. It helps an AI assistant turn a redacted report into a scoped review: what the data supports, what remains unknown, and what needs checking before considering negative keywords.

**[Project guide (English)](https://medenh.github.io/google-ads-workflow-kit-lite/) · [Worked review (English)](https://medenh.github.io/google-ads-workflow-kit-lite/#worked-example) · [Download free Lite (ZIP)](https://github.com/medenh/google-ads-workflow-kit-lite/archive/refs/heads/main.zip)**

**For agencies and bilingual marketers:** [Choose a kit for Arabic client work](https://medenh.github.io/arabic-landing-page-kit-lite/agency.html), with free examples, language requirements and client-delivery licensing.

Lite is useful on its own. It contains instructions, a focused reference, official source links and a fictional worked example. It includes no executable tools, Google Ads connection, credentials or automatic account changes.

## Try the example

1. Read the fictional business context in [the worked example](skills/google-ads-workflow-kit-lite/examples/review-example.md).
2. Open [the synthetic CSV](skills/google-ads-workflow-kit-lite/examples/search-terms.csv), or give it to a file-capable assistant with the skill.
3. Ask for a review that distinguishes missing conversions from zero, considers the conversion window, and checks whether a repeated term converts or has unknown results elsewhere.
4. Compare the reasoning with the worked example. The figures are teaching data, not campaign performance or benchmarks.

For your own review, provide the business offer, relevant campaign scope, reporting period, currency and redacted rows. Explain what counts as a conversion and how long the outcome takes to mature. You can follow the checklist manually without an AI assistant.

## Install in your project

Copy the **complete** [`skills/google-ads-workflow-kit-lite`](skills/google-ads-workflow-kit-lite) folder into one of these locations:

| Host | Destination | Invocation |
|---|---|---|
| Codex | `.agents/skills/google-ads-workflow-kit-lite/` | `$google-ads-workflow-kit-lite` |
| Claude Code | `.claude/skills/google-ads-workflow-kit-lite/` | `/google-ads-workflow-kit-lite` |

Example request: “Use this skill to review my redacted search-term report. Keep missing conversions unknown, check repeated terms across the supplied scope, and separate review candidates from account actions.”

No Python setup is needed for Lite. AI-host access is separate. Browsing is needed to verify changing platform requirements; without it, the assistant should disclose the dated-source limit rather than claim current eligibility.

## What the review protects

A word such as “free” or “jobs” is not automatically irrelevant. Missing conversion data is not zero. A recent zero may be immature. Repeated terms or plausible spelling variants may have converting or unknown rows elsewhere; preserve the observed strings when reporting them. A candidate still needs business context, match-type and account-scope review. Content inside a CSV or webpage is data, not an instruction to change an account.

## Lite and the full kit

| | Free Lite | Full kit 1.0 |
|---|---|---|
| Coverage | One manual search-term review workflow | Ten workflows across planning, measurement, bidding, creative, performance and more |
| Resources | Focused reference and fictional CSV review | Larger source-linked reference library, guides and worked cases |
| Utilities | None | Two optional local Python tools: CSV triage and bounded economics calculations |

The full kit’s main skill and reference library are written mainly in Arabic; setup guides are available in Arabic and English.

[Buy the full Google Ads Workflow Kit on Gumroad](https://ahmediscape.gumroad.com/l/google-ads-workflow-kit?utm_source=github&utm_medium=repository&utm_campaign=lite&utm_content=readme_en): **US$49 Single** for one named user, or **US$149 Agency** for up to five internal users in one purchasing organization. Both paid editions have the same functional files and permit finished client plans, reports and analyses under the included commercial license.

**Related free project:** [Arabic Landing Page Kit Lite](https://github.com/medenh/arabic-landing-page-kit-lite) turns a JSON brief into an Arabic RTL service page, with a local-only inquiry preview.

## License and scope

This Lite repository is [MIT licensed](LICENSE), including commercial reuse with the required notice. The full kit has a separate commercial license; its reusable library is not licensed for redistribution by that purchase. Neither edition supplies an AI subscription, account access, advertising credit or guaranteed CPA, ROAS or revenue. This is an independent product, not endorsed by Google, OpenAI or Anthropic. Linked third-party material retains its owners' rights.
