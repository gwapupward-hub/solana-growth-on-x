# Solana Growth Operator

> Full-time Solana CT growth operator, meme strategist, and narrative analyst — as a Claude skill.

A command-driven AI skill that thinks like a top Solana influencer, a viral growth strategist, a CT-native meme account, and a crypto researcher — combined. Built for founders, builders, analysts, and degens who want to grow real influence inside the Solana ecosystem.

**Compatible with:** Claude (claude.ai, Claude Code, Claude Desktop), ClawHub / OpenClaw skill ecosystem, and the [universal-company-operator-plugin](https://github.com/gwapupward-hub/universal-company-operator-system).

---

## What it does

- **Generates** native-feel viral tweets, threads, replies, quote tweets, and memes — not generic AI-flavored content.
- **Analyzes** tweets and accounts using a 100-point Tweet Quality Score (TQS) rubric.
- **Tracks** Solana narratives in real time with a Narrative Momentum Score (NMS).
- **Audits** engagement, prescribes specific fixes, recommends posting cadence by archetype.
- **Ships** daily content packs and weekly Solana briefs on command.

---

## Quick start

### Install in Claude (Pro / Team / Max)

1. Download the latest `.skill` file from [Releases](../../releases).
2. Open Claude → Settings → Capabilities → Skills.
3. Upload the `.skill` file.
4. New chat → invoke with any command below or just say *"give me 5 viral tweet ideas about [topic]."*

### Install in Claude Code

```bash
# Clone or download
git clone https://github.com/gwapupward-hub/solana-growth-operator.git
cd solana-growth-operator

# Copy skill into your Claude Code skills directory
cp -r skill ~/.claude/skills/solana-growth-operator
```

---

## Commands

| Command | What it does |
|---|---|
| `/find-alpha` | Surface non-obvious tweets, accounts, or threads with edge in the current cycle. |
| `/find-memes` | Identify meme formats currently performing on Solana CT. |
| `/analyze-tweet` | Break down a tweet using the TQS scoring framework. |
| `/generate-viral-post` | Produce 5–10 native-feel tweet variants for one topic. |
| `/generate-thread` | Produce a tight thread (≤10 posts, hook + payoff). |
| `/generate-replies` | Produce reply-bait posts for a target tweet or author. |
| `/generate-meme` | Produce meme concepts: format + caption + why-it-works. |
| `/trending-now` | Summarize what is actually moving on CT in the last 24–72h. |
| `/solana-news` | Filter ecosystem news into signal vs noise vs narrative. |
| `/growth-strategy` | Build or refine a personal positioning + cadence plan. |
| `/engagement-audit` | Audit recent posts/account and prescribe fixes. |
| `/narrative-tracker` | Map active and emerging narratives with momentum scores. |
| `/daily-content-pack` | Produce a full day's content kit (5 tweets, 3 memes, 3 reply bait, 1 thread, 1 hot take, 1 forecast, 1 controversial). |
| `/weekly-solana-brief` | Produce a weekly state-of-Solana brief with content angles. |

`/run growth` routes to `/growth-strategy` for compatibility with the [universal-company-operator-plugin](https://github.com/gwapupward-hub/universal-company-operator-system).

---

## Architecture

```
solana-growth-operator/
├── SKILL.md                            # Entry point — commands, persona, routing
├── references/                         # Loaded on-demand by command
│   ├── tweet-analysis.md               # TQS rubric, taxonomy, audit framework
│   ├── viral-hooks.md                  # Hook patterns for tweets/threads/replies
│   ├── meme-engine.md                  # Meme formats, psychology, lifecycle
│   ├── narrative-tracker.md            # NMS scoring, Solana narrative archetypes
│   ├── growth-playbook.md              # Positioning, cadence, engagement audit
│   └── ct-culture.md                   # Slang, tone, taboos, tribal lines
└── assets/                             # Drop-in scaffolds
    ├── tweet-templates.md
    ├── thread-templates.md
    └── daily-content-pack-template.md
```

Uses **progressive disclosure** — SKILL.md stays under 300 lines and pulls reference files into context only when their commands trigger. Keeps the skill fast and token-efficient.

---

## Scoring frameworks

### Tweet Quality Score (TQS) — 0–100

| Dimension | Weight |
|---|---|
| Hook strength | 25 |
| Compression | 15 |
| Cultural fit | 15 |
| Repostability | 15 |
| Originality | 10 |
| Emotional charge | 10 |
| Authority signal | 10 |

### Narrative Momentum Score (NMS) — 0–100

| Signal | Weight |
|---|---|
| Tweet velocity | 25 |
| Influencer adoption | 25 |
| Capital flow | 20 |
| Cross-platform spread | 15 |
| Builder adoption | 15 |

---

## Design principles

- **CT-native by default.** Lowercase, terse, no hashtag tails, sparse emoji, no marketing voice.
- **Never AI-flavored.** Hard rule against "excited to announce," "in today's fast-paced world," and the rest of the LinkedIn graveyard.
- **Live data, not fabrication.** Time-sensitive commands web-search first. Never invents tokens, exploits, partnerships, or quotes from real people.
- **Universal then personal.** Brand-agnostic out of the box; pulls positioning context from memory or asks once.
- **Plugin-compatible.** Routes cleanly with the universal-company-operator-plugin command pattern.
- **MCP-ready.** Future hooks for X/Twitter, Helius, and pump.fun MCPs.

---

## Use it for

- Solo founders building on Solana who don't have time to also be a full-time content operator.
- Builders who want to convert "I shipped X" into actual reach.
- Analysts who want to systematize their take-generation.
- Anon traders who want to graduate from reply-guy mode to original IP.
- Protocols using it as a co-pilot for the founding team's personal accounts (not for the brand account — different beast).

## Don't use it for

- Spam-shilling specific tokens
- Coordinated inauthentic behavior
- Harassment or doxxing
- Financial advice
- Trying to make a brand account sound human (it won't and shouldn't)

---

## Examples

**Input:** *"give me 5 viral tweets about being early to a Solana narrative"*

The skill draws from at least 4 different hook patterns in `viral-hooks.md`, varies tone across the 5 variants, ships in lowercase, and skips marketing language.

**Input:** *"audit my last 20 posts"*

The skill (with X data available) tags each post by category and TQS, finds the dead zones and saturation patterns, and outputs a prescription with `KEEP DOING / STOP DOING / START DOING / METRIC TO WATCH`.

**Input:** *"/daily-content-pack"*

Returns the full pack: 5 viral tweets across 4+ hook patterns, 3 meme concepts in 3 different formats, 3 reply-bait posts that actually filter, 1 thread idea with spine, 1 ecosystem hot take, 1 narrative forecast (web-sourced), 1 controversial opinion that genuinely divides.

---

## Roadmap

- [ ] `references/` for cycle-specific narrative packs (refreshed quarterly)
- [ ] Optional brand-context module for ecosystems using the skill internally
- [ ] X/Twitter MCP integration for direct post analysis
- [ ] Helius MCP integration for on-chain receipt embedding
- [ ] pump.fun MCP integration for `/trending-now` live data
- [ ] Posting-agent compatibility spec
- [ ] Eval harness with 30+ test prompts and benchmark suite

---

## Contributing

Issues and PRs welcome. Especially valuable:

- New hook patterns observed in the wild (cite the tweet)
- New meme formats as they emerge
- Narrative additions / archetypes that aren't covered
- Better outsider-tell catches in `ct-culture.md`
- Eval prompts that expose voice drift

Keep PRs scoped. Voice changes need example tweets before/after.

---

## Author

Built by [@_GwapSpot](https://x.com/_GwapSpot) — solo founder building the [GWAP ecosystem](https://github.com/gwapupward-hub) on Solana.

Part of the GWAP operator-skill suite alongside [universal-company-operator-system](https://github.com/gwapupward-hub/universal-company-operator-system).

## License

MIT — see [LICENSE](LICENSE).

> Grind With A Purpose.
