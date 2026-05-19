# Changelog

All notable changes to the Solana Growth Operator skill.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] — 2026-05-19

### Added

- Initial release.
- 14 operating commands: `/find-alpha`, `/find-memes`, `/analyze-tweet`, `/generate-viral-post`, `/generate-thread`, `/generate-replies`, `/generate-meme`, `/trending-now`, `/solana-news`, `/growth-strategy`, `/engagement-audit`, `/narrative-tracker`, `/daily-content-pack`, `/weekly-solana-brief`.
- Tweet Quality Score (TQS) — 100-point rubric across 7 dimensions.
- Narrative Momentum Score (NMS) — 100-point rubric across 5 signals.
- Six reference modules: tweet-analysis, viral-hooks, meme-engine, narrative-tracker, growth-playbook, ct-culture.
- Three asset templates: tweet, thread, daily content pack.
- Routes `/run growth` from `universal-company-operator-plugin` to `/growth-strategy`.
- MCP-ready architecture for future X, Helius, and pump.fun integrations.

### Design

- Progressive disclosure: SKILL.md under 260 lines; references loaded on-demand.
- Universal by default; brand context applied via memory only.
- Live-data commands web-search before generating to avoid fabrication.
- Hard rules against AI-flavored, corporate, and outsider-coded content.
