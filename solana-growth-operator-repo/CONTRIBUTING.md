# Contributing

Thanks for considering a contribution. The Solana Growth Operator works because its references are tight and current. PRs that keep them that way are welcome.

## Ground rules

- **Keep SKILL.md under 500 lines.** Add depth in reference files, not in the entry point.
- **Show, don't claim.** Voice changes need before/after example tweets.
- **Cite when adding patterns.** New hook formats and memes should reference at least one tweet that demonstrates the pattern in the wild (just the URL or handle in the PR description — not in the skill itself, since CT moves fast and links rot).
- **Stay universal.** Don't hardcode GWAP, ecosystem, or persona-specific content unless it goes behind a memory check.

## Areas where contributions land cleanly

| Area | What's valuable |
|---|---|
| `references/viral-hooks.md` | New hook patterns observed in wild posts |
| `references/meme-engine.md` | New formats as they emerge, lifecycle updates |
| `references/narrative-tracker.md` | New persistent archetypes, sharper signals |
| `references/ct-culture.md` | New outsider tells, slang shifts, faction updates |
| `references/growth-playbook.md` | Cadence data, archetype refinements |
| `assets/` | Better scaffolds — must include a "rules for use" section |
| Eval prompts | Realistic prompts that stress-test voice |

## Voice change PRs

If you're changing how the skill writes, your PR must include:

1. The prompt you tested with
2. The output before your change
3. The output after your change
4. One sentence on why the new output is closer to native CT voice

PRs without all three will be asked for them.

## Code of conduct

Don't ship anything that turns the skill into a tool for:

- Harassment campaigns
- Coordinated inauthentic behavior
- Pumping specific tokens / shilling
- Doxxing
- Financial advice dressed up as content

The skill exists to help operators grow real influence. That's the whole bar.

## Releasing

Releases are tagged `vX.Y.Z` matching CHANGELOG.md entries. The CI workflow builds and attaches the packaged `.skill` file to the GitHub release.
