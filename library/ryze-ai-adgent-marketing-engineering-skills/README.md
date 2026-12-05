# Marketing Engineering Skills: 49 Claude skills that run the same way every time

[![Claude Skills for Marketers](https://raw.githubusercontent.com/Ryze-AI-Adgent/marketing-engineering-skills/main/ghf-toplight.png)](https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills)

Skip the setup: use the hosted Ryze MCP (no developer token, no Google Cloud project, approval-gated writes).

**[Connect Ryze in one click →](https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills)**

Marketing engineering means treating ad and SEO work like code: a defined input, a check that the data adds up, written thresholds and a fixed output. These 49 Claude skills (for Claude Code, Claude Desktop and claude.ai) cover Google Ads, Meta Ads, TikTok Ads, Microsoft Advertising, LinkedIn Ads, Reddit Ads, SEO and AI visibility. Run the same skill on the same export twice and you get the same verdicts. Built by Ryze AI.

## How every skill is built

Each SKILL.md follows [the skill standard](SKILL-STANDARD.md):

1. **When and when not.** The description says which requests it is for and names the neighbouring skill it is not for, so 49 installed skills do not compete.
2. **Input contract.** The exact export (menu path, level, date range, columns). A missing column means Claude asks; it never estimates.
3. **Reconcile first.** Step 1 echoes date range, row count and totals, and stops if two inputs disagree by more than 2%.
4. **Written thresholds.** Baselines, spend floors, multiples and minimum samples are in the file, not in Claude's head. Change a number and every future run changes with it.
5. **Fixed output.** Named tables with fixed columns, a closed set of verdicts and a summary of fixed length that leads with the biggest dollar finding.

All analysis skills are read-only: they recommend, they never change an account.

## Install in 30 seconds

**1. Connect the Ryze MCP** (free, gives Claude your live Google Ads / Meta Ads / GA4 / Search Console data):

```
claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp
```

In claude.ai or Claude Desktop: Settings → Connectors → Add custom connector → paste `https://connector.get-ryze.ai/mcp`. Works in Cursor and ChatGPT too. [2-minute setup guide →](https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills)

Every skill checks for the Ryze MCP before it starts and asks you to connect it if it is missing. Skills read the same fields from the MCP or from a pasted export; the input contract is identical.

**2. Install the skills** as a Claude Code plugin (the connector comes bundled):

```
claude plugin marketplace add Ryze-AI-Adgent/marketing-engineering-skills
claude plugin install marketing-engineering-skills@ryze
```

Or copy them by hand:

```bash
git clone https://github.com/Ryze-AI-Adgent/marketing-engineering-skills && cp -r marketing-engineering-skills/skills/* ~/.claude/skills/
```

Or download everything: [all-marketing-skills.zip](https://github.com/Ryze-AI-Adgent/marketing-engineering-skills/blob/main/all-marketing-skills.zip)

Product pages: [Google Ads MCP](https://www.get-ryze.ai/google-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills) · [Meta Ads MCP](https://www.get-ryze.ai/meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills)

**3. Ask:** "audit my Google Ads for wasted spend", "why did my Meta CPA go up this week", "which AI engines cite my site".

**[📖 Full guide: Claude marketing skills, ranked by job →](https://get-ryze.ai/blog/claude-marketing-skills-complete-guide?utm_source=github&utm_content=marketing-engineering-skills)**

---

## The 49 skills

| Area | Skills |
|------|--------|
| Google search | google-ads-audit, search-term-mining, wasted-spend-finder, quality-score-breakdown, keyword-cannibalization-check, ad-extension-audit, bid-strategy-recommendations, account-structure-review |
| Meta | meta-ads-audit, creative-fatigue-detection, audience-overlap-analysis, frequency-cap-recommendations, retargeting-window-analysis, competitor-creative-analysis |
| Other ad platforms | tiktok-ads-audit, microsoft-ads-search-audit, linkedin-ads-audit, reddit-ads-audit |
| Diagnostics and reporting | cpa-diagnostics, anomaly-detection, pacing-monitor, day-hour-performance-breakdown, geo-performance-analysis, device-performance-split, weekly-account-summary, client-report-narratives |
| Budget and measurement | budget-scenario-planner, roas-forecasting, channel-mix-optimizer, ad-spend-allocator, attribution-model-comparison, conversion-path-analysis, performance-benchmarking, utm-tracking-generator, campaign-naming-convention-builder |
| Creative, tests and pages | ad-copy-variant-generator, ab-test-analyzer, landing-page-audit, competitor-teardown, icp-research-assistant, email-sequence-writer, content-repurposer |
| SEO | e2e-seo-assistant, programmatic-seo-builder, programmatic-seo-playbook |
| AI visibility | ai-visibility-audit, citation-source-gap-finder, content-aeo-optimizer, brand-answer-monitoring |

## What changed in v2

- The repo moved to [Ryze-AI-Adgent/marketing-engineering-skills](https://github.com/Ryze-AI-Adgent/marketing-engineering-skills). Old links and clone URLs redirect here.
- Every skill rewritten to the standard above: input contract, reconcile step, written thresholds, fixed output.
- New: tiktok-ads-audit and microsoft-ads-search-audit.
- Merged duplicates: landing-page-audit-39 into landing-page-audit, ab-test-setup-and-analysis into ab-test-analyzer.
- Current platform practice: no Aggregated Event Measurement for Meta web conversions, only the attribution models GA4 still offers, fatigue judged per ad under Advantage+ delivery, no SKAG restructures, no generic industry benchmarks as verdicts.
- Every skill opens with a short Setup step: it checks for the Ryze MCP and asks you to connect it before it runs.

---

## Common questions

**What is marketing engineering?** Running marketing work as defined procedures: fixed inputs, checks that the data reconciles, explicit rules and a fixed output, so the result does not depend on who (or which model run) did it.

**How do I install the skills in Claude Code?** `claude plugin marketplace add Ryze-AI-Adgent/marketing-engineering-skills` then `claude plugin install marketing-engineering-skills@ryze`. Or copy the `skills/` folders into `~/.claude/skills/`.

**Do the skills need the Ryze MCP?** No. They run on pasted exports too. With the free connector (`claude mcp add ryze --transport http https://connector.get-ryze.ai/mcp`) Claude reads your live Google Ads, Meta Ads, GA4 and Search Console data itself.

**Do they work in Cursor, ChatGPT or Claude Desktop?** Yes. The skills are plain Markdown and the connector URL is the same in every client.

**Can I change a threshold?** Yes, edit the number in the SKILL.md. That is the point: the rule is in the file, versioned in git.

**Are they free?** Yes, all 49, MIT licensed, no signup.

---

## Requirements

- Claude Pro, Max, Team or Enterprise at [claude.ai](https://claude.ai), or Claude Code / Cursor
- The free [Ryze MCP connector](https://connector.get-ryze.ai/mcp) for live account data (skills also run on pasted exports)

---

## Support

These skills are **100% free**.

Need help? Contact us at **hello@get-ryze.ai**

---

Built by [Ryze AI](https://www.get-ryze.ai/how-to-connect-claude-to-google-meta-ads-mcp?utm_source=github&utm_content=marketing-engineering-skills) — AI that runs your paid ads
