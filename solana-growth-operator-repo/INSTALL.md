# Install

## Option 1 — Claude.ai (Pro / Team / Max)

1. Download the latest `solana-growth-operator.skill` from [Releases](../../releases) (or build from source, see below).
2. Open Claude → **Settings** → **Capabilities** → **Skills**.
3. Click **Upload** and select the `.skill` file.
4. Start a new chat. Invoke with any `/command` or just describe what you want.

## Option 2 — Claude Code

```bash
git clone https://github.com/gwapupward-hub/solana-growth-operator.git
cd solana-growth-operator
mkdir -p ~/.claude/skills
cp -r skill ~/.claude/skills/solana-growth-operator
```

Restart Claude Code. The skill will be auto-discovered.

## Option 3 — ClawHub / OpenClaw

Push to your ClawHub workspace using their standard skill install flow. The repo includes `openclaw.manifest.json` with the required metadata.

## Build the .skill bundle from source

```bash
cd skill
zip -r ../solana-growth-operator.skill . -x "*.DS_Store"
```

The resulting `.skill` file is a standard zip — Claude unpacks it on upload.

## Pair with the universal-company-operator-plugin

If you already have the [universal-company-operator-plugin](https://github.com/gwapupward-hub/universal-company-operator-system) installed, `/run growth` will route to this skill's `/growth-strategy` mode automatically.

## First-run setup (optional but recommended)

Once installed, run this once so the skill knows your positioning:

```
remember: I'm [handle], building [product/category], targeting [audience], goal is [followers / builder cred / deal flow / token attention].
```

Then everything from `/daily-content-pack` to `/generate-viral-post` will be tuned to you without re-asking each time.

## Troubleshooting

**Skill doesn't trigger when expected.** The skill triggers on Solana / CT / growth keywords. If you're asking generically about content, mention "solana" or "ct" or use a `/command` directly.

**Voice still sounds AI-flavored.** Tell it: "make it more native, drop the marketing voice, lowercase." If it persistently misses, open an issue with the prompt + bad output — voice tuning is a primary contribution area.

**Skill fabricates a price/exploit/partnership.** Open an issue. The skill is supposed to search first or omit; if it didn't, that's a bug worth catching.
