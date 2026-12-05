# apidojo Agent Skills

**100 agent skills for web scraping and data extraction — all verified against real apidojo actors.**
Works with Claude Code, Cursor, Gemini CLI, Codex, and any SKILL.md-compatible AI agent.

---

## What This Is

Your AI agent can now scrape the web — without you writing a single line of code.

Say *"find restaurant leads in Austin"* and your agent finds them, scores them, and hands you a CSV. Say *"scrape all tweets about #AI this week"* and it runs the scraper, waits, downloads, and formats the results — automatically.

These skills tell AI agents exactly when and how to use [apidojo's Apify actors](https://apify.com/apidojo) across 6 platforms. Two layers:

- **Primitives (24 skills):** Raw data access. `scraping-tweets-by-keyword`, `scraping-tiktok-comments`, `scraping-youtube-trending-videos`, etc. For developers who just want the data.
- **Intent skills (76 skills):** Niche x use case. `finding-tiktok-creators-by-location`, `discovering-tiktok-creators-by-niche`, `tracking-youtube-trending-topics-by-niche`, etc. For everyone else.

---

## Install

Install all 100 skills:

```bash
npx skills add apidojo-io/apidojo-skills
```

Install a single skill:

```bash
npx skills add apidojo-io/apidojo-skills --skill scraping-tweets-by-keyword
```

Install multiple specific skills:

```bash
npx skills add apidojo-io/apidojo-skills --skill scraping-tweets-by-keyword --skill finding-fitness-brands-on-tiktok
```

Preview available skills before installing:

```bash
npx skills add apidojo-io/apidojo-skills --list
```

### Claude Code
```bash
/plugin marketplace add https://github.com/apidojo-io/apidojo-skills
/plugin install apidojo-skills
```

### Cursor / Windsurf
Add to `.cursor/settings.json` or `.windsurf/settings.json`:
```json
{
  "skills": ["https://github.com/apidojo-io/apidojo-skills"]
}
```

### Gemini CLI
Automatically detected via `gemini-extension.json` — just clone the repo into your Gemini skills directory.

### Manual (any agent)
Clone this repo and point your agent at `skills/` or `AGENTS.md`:
```bash
git clone https://github.com/apidojo-io/apidojo-skills
```

---

## Prerequisites

1. **Apify account** — [apify.com](https://apify.com) (paid plan required for full results)
2. **API token** — get yours at [console.apify.com/account/integrations](https://console.apify.com/account/integrations)
3. **Node.js 18+** — for `run_actor.js`

Add your token to a `.env` file in your project root:
```
APIFY_TOKEN=apify_api_xxxxxxxxxxxx
```

---

## Quick Start

Once installed, just talk to your agent naturally:

```
"Find fitness brands on TikTok I can pitch our SaaS to"
→ skill triggers: finding-fitness-brands-on-tiktok
→ runs: apidojo~tiktok-scraper
→ returns: brand accounts scored by followers + engagement, ready to export

"Scrape all tweets mentioning our brand this week"
→ skill triggers: scraping-tweets-by-keyword
→ runs: apidojo~tweet-scraper
→ returns: full tweet dataset, exportable to CSV
```

Or run actors directly with the included script:
```bash
node scripts/run_actor.js \
  --actor "apidojo~tweet-scraper" \
  --input '{"searchTerms":["#AI since:2024-01-01"],"sort":"Latest","maxItems":200}'

node scripts/run_actor.js \
  --actor "apidojo~tiktok-scraper" \
  --input '{"keywords":["fitness creator"],"sortType":"MOST_LIKED","maxItems":200}' \
  --output results.csv --format csv
```

---

## Skills

### Primitives (24 skills)

Raw data access, no assumed intent.

| Skill | Actor | What it returns |
|-------|-------|----------------|
| `scraping-tweets-by-keyword` | tweet-scraper | Tweet text, likes, retweets, timestamps |
| `scraping-tweets-from-account` | tweet-scraper | Full tweet timeline for any account |
| `scraping-twitter-profiles` | twitter-user-scraper | Follower count, bio, verified status |
| `scraping-twitter-profile-tweets` | twitter-profile-scraper | Tweets from a specific profile with engagement |
| `scraping-twitter-list-members` | twitter-list-scraper | All member profiles from a Twitter list |
| `scraping-tiktok-videos-by-hashtag` | tiktok-scraper | Videos, views, likes, author per hashtag |
| `scraping-tiktok-profile-data` | tiktok-profile-scraper | Follower count, total likes, video count |
| `scraping-tiktok-comments` | tiktok-comments-scraper | Comment text, likes, timestamps |
| `scraping-tiktok-user-data` | tiktok-user-scraper | Full profile and follower/following data |
| `scraping-tiktok-posts-by-location` | tiktok-location-scraper | Posts tagged at any TikTok location |
| `scraping-tiktok-posts-by-music` | tiktok-music-scraper | Posts using a specific audio/sound |
| `scraping-instagram-posts-by-hashtag` | instagram-hashtag-scraper | Posts, captions, likes, author |
| `scraping-instagram-profile-data` | instagram-scraper | Follower count, bio, post count |
| `scraping-instagram-comments` | instagram-comments-scraper | Comment text, likes, commenter info |
| `scraping-instagram-users-by-keyword` | instagram-user-scraper | Profiles, bios, follower counts, emails |
| `scraping-instagram-location-posts` | instagram-location-scraper | Posts tagged at any location |
| `scraping-youtube-videos-by-keyword` | youtube-scraper | Videos, views, likes, channel |
| `scraping-youtube-channel-data` | youtube-scraper | Subscribers, total views, video catalog |
| `scraping-youtube-channel-info` | youtube-channel-scraper | Channel metadata, subscriber count, tags |
| `scraping-youtube-comments` | youtube-comments-scraper | Comment text, likes, timestamps |
| `scraping-youtube-trending-videos` | youtube-trending-scraper | Trending videos by country and category |
| `scraping-youtube-playlist` | youtube-playlist-scraper | All videos in a playlist |
| `scraping-google-search-results` | google-search-scraper | URLs, titles, snippets, SERP features |
| `scraping-urban-dictionary-definitions` | urbandictionary-scraper | Slang definitions, examples, votes |

### Intent Skills (76 skills)

Niche x use case. The agent picks the right skill, sets defaults, scores and ranks output.

| Cluster | Skills |
|---------|--------|
| B2B Lead Gen — Generic | `building-twitter-prospect-lists`, `finding-ecommerce-brands-for-outreach` |
| B2B Lead Gen — Industry | `finding-restaurant-brands-on-instagram`, `finding-fitness-brands-on-tiktok`, `finding-digital-agencies-via-google-search`, `finding-real-estate-professionals-on-twitter`, `finding-hospitality-brands-on-instagram`, `finding-healthcare-practices-via-google-search`, `finding-law-firms-via-google-search`, `finding-saas-company-leads-twitter` |
| Influencer & Creator — Core | `discovering-tiktok-creators-by-niche`, `benchmarking-instagram-influencer-engagement`, `finding-youtube-micro-influencers`, `tracking-twitter-thought-leaders`, `analyzing-tiktok-hashtag-performance`, `finding-tiktok-creators-by-location` |
| Influencer & Creator — Deep | `finding-tiktok-ugc-creators-for-brands`, `discovering-tiktok-shop-sellers-by-niche`, `finding-instagram-ugc-creators-for-brands`, `finding-brand-collaborations-on-tiktok`, `finding-youtube-sponsorship-candidates`, `finding-food-bloggers-and-creators`, `finding-gaming-content-creators`, `finding-instagram-creators-by-location`, `finding-tiktok-creators-using-trending-sounds` |
| Brand & Reputation — Core | `monitoring-brand-mentions-on-twitter`, `tracking-competitor-social-media-growth`, `analyzing-competitor-tiktok-content-strategy` |
| Brand & Reputation — Deep | `monitoring-instagram-brand-mentions`, `analyzing-competitor-instagram-content-strategy`, `tracking-brand-sentiment-across-platforms`, `finding-brand-ambassador-candidates`, `monitoring-tiktok-mentions-of-brand`, `analyzing-competitor-youtube-content-strategy` |
| Recruiting & Talent | `finding-software-engineers-on-twitter`, `finding-designers-and-creatives-on-twitter`, `finding-marketing-professionals-on-twitter`, `finding-data-scientists-on-twitter`, `finding-startup-employees-for-recruiting`, `finding-freelancers-by-skill-on-twitter`, `tracking-hiring-signals-from-company-tweets` |
| Content & SEO | `finding-trending-twitter-topics-for-content`, `discovering-viral-tiktok-content-trends`, `extracting-google-paa-questions-for-seo`, `monitoring-instagram-hashtag-trends`, `finding-content-gaps-from-google-serp`, `tracking-youtube-trending-topics-by-niche`, `discovering-viral-youtube-videos-by-category` |
| E-commerce | `finding-tiktok-shop-trending-products` |
| Research & Analytics — Core | `tracking-google-serp-rankings`, `analyzing-twitter-sentiment-for-topic`, `scraping-instagram-location-content`, `building-journalist-outreach-list-from-twitter`, `extracting-tiktok-comments-for-research`, `researching-internet-slang-and-cultural-trends` |
| Research & Analytics — Deep | `monitoring-google-news-coverage-for-brand`, `finding-podcast-hosts-for-outreach`, `extracting-youtube-comments-for-research`, `building-twitter-industry-watchlist`, `monitoring-trending-topics-twitter-by-niche`, `finding-industry-event-coverage-google` |
| VC, Startups & PR | `tracking-startup-founders-on-twitter`, `monitoring-vc-investor-activity-on-twitter`, `discovering-pre-launch-startups-on-twitter`, `tracking-product-launch-buzz-on-twitter`, `monitoring-tech-acquisition-news-google`, `finding-affiliate-marketers-on-social-media`, `discovering-brand-ambassadors-across-platforms`, `finding-speaking-opportunities-on-twitter`, `analyzing-competitor-twitter-profile-content` |
| YouTube & Misc | `analyzing-youtube-competitor-channel-strategy`, `finding-youtube-channels-by-growth-rate`, `tracking-sports-team-fan-sentiment-twitter`, `finding-twitter-spaces-hosts-by-topic`, `building-full-social-audit-for-brand`, `monitoring-twitter-for-competitor-job-posts` |

---

## run_actor.js

The repo includes a single shared runner script. No external dependencies — pure Node.js.

```bash
node scripts/run_actor.js --actor "apidojo~tweet-scraper" --input '{...}'
node scripts/run_actor.js --actor "apidojo~tiktok-scraper" --input '{...}' --output out.csv --format csv
node scripts/run_actor.js --actor "apidojo~instagram-scraper" --input '{...}' --output out.json --format json
```

| Flag | Description | Default |
|------|-------------|---------|
| `--actor` | Actor slug e.g. `apidojo~tweet-scraper` | required |
| `--input` | JSON input string | required |
| `--output` | Output file path | print to console |
| `--format` | `table` / `csv` / `json` | `table` |
| `--timeout` | Max wait in seconds | `300` |
| `--limit` | Max items to return | all |

---

## Repository Structure

```
apidojo-skills/
├── scripts/
│   └── run_actor.js              ← universal actor runner, no dependencies
├── skills/
│   ├── primitives/               ← 24 raw data-access skills
│   │   └── <skill-name>/SKILL.md
│   └── intent/                   ← 76 scored intent skills
│       └── <skill-name>/SKILL.md
├── evals/                        ← trigger evaluation tests
├── AGENTS.md                     ← single-file index for agents (Codex, Gemini)
├── gemini-extension.json         ← Gemini CLI auto-detection
├── package.json
└── README.md
```

---

## Contributing

Every skill must include:
- Description ≤ 1024 chars, third person, ≥ 5 trigger phrases
- Input table with defaults for every optional parameter
- Deterministic scoring formula (weights sum to 1.0) — intent skills only
- Tiered classification with domain-specific labels — intent skills only
- Edge-case handling block (≥ 5 scenarios)

---

## License

Apache-2.0 — see [LICENSE](LICENSE)

---

*Built by [Api Dojo](https://apidojo.io)*
