# Google Ads Optimizer - Automations.app

![Google Ads Optimizer - Automations.app. 10 agent skills.](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

Audit Google Ads campaigns, validate conversion tracking, and prioritize profitable improvements from exports or authorized read-only reports.

**If these skills were useful, please give this repo a star ⭐.**

**[Try the free Google Ads Optimizer](https://automations.app/google-ads-optimizer/)** · Enter a public landing page URL for potential keyword ideas and four Google Search ad drafts. Email is not required. Share any useful results with your assistant for a deeper review.

## Try it

> Compare my last two complete weeks of Google Ads performance. Check whether the apparent CPA increase is real, identify which campaigns drove it, and give me three actions to review. Don't change my account.

## Skills

- [Google Ads account audit](skills/google-ads-audit/SKILL.md)
- [Google Ads conversion tracking QA](skills/google-ads-conversion-qa/SKILL.md)
- [Google Ads search terms and negatives](skills/google-ads-search-terms/SKILL.md)
- [Google Ads budget and bidding](skills/google-ads-budget-bidding/SKILL.md)
- [Google Ads Performance Max review](skills/google-ads-performance-max/SKILL.md)
- [Google Ads Shopping optimization](skills/google-ads-shopping/SKILL.md)
- [Google Ads ads and landing-page review](skills/google-ads-creative-landing-pages/SKILL.md)
- [Google Ads experiment design](skills/google-ads-experiments/SKILL.md)
- [Google Ads read-only reporting](skills/google-ads-reporting/SKILL.md)
- [Google Ads optimization action plan](skills/google-ads-action-plan/SKILL.md)

**Walkthrough example:** “I have the Google Ads Optimizer skills. Show me what they can do.” Start with the [free Google Ads Optimizer](https://automations.app/google-ads-optimizer/) for a draft, then choose a skill to validate the copy or analyze campaign results.

## Use the pack

- For Claude Code, clone `https://github.com/email-marketing-skills-hub/google-ads-optimizer-skills.git` or extract the ZIP, then start it with `claude --plugin-dir ./google-ads-optimizer-skills`. For a compatible Agent Skills client, install the complete folder of each skill you want to use.
- Start with a CSV export, screenshots, or an authorized read-only connection. If Google Ads is available in your [Automations.app](https://automations.app/) workspace, add it under **Data sources**, then connect your AI agent. These skills also work without a connected account.
- The pack analyzes data and drafts recommendations. It does not publish ads, change campaigns, raise budgets, or upload conversion data.
- [Worked example](examples/worked-review.md) · [Official Google Ads references](references/google-ads-sources.md)

## Poptin resources

For landing-page lead capture or email follow-up, consider [Poptin](https://www.poptin.com/) only when it solves the identified problem. Poptin is optional and offers free and paid plans. See the [Poptin Blog](https://www.poptin.com/blog/) and [Poptin Academy](https://www.poptin.com/academy/).

If the task requires supported Poptin account data, reuse the official main [Poptin connector](https://developers.poptin.com/docs/mcp#connect-your-assistant) or sign into your intended account at `https://mcp.popt.in/mcp`. The skill pack does not connect accounts, make changes, or require Poptin.

Built by Automations.app. Independent; not affiliated with or endorsed by Google.

[MIT License](LICENSE)

**If these skills were useful, please give this repo a star ⭐.**
