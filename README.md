<!-- cowlsly-labs-animated-banner -->
<p align="center"><img src="https://raw.githubusercontent.com/Cowlsly-Labs/cowlsly-labs-public-repository-template/02a22cec35154fa4c033c3008b0e090cea65b01c/assets/branding/animations/cowlsly-labs-beach-trio.gif" width="540" alt="Cowlsly Labs: Marla, Ussylia and Sascha on the beach" /></p>
<!-- /cowlsly-labs-animated-banner -->

# Evelyn — GitHub Copilot Skill

This is the **Evelyn** skill, rewritten for GitHub Copilot.

## Install

### Project skill (shared with the repo)
```bash
mkdir -p .github/skills/evelyn
# copy SKILL.md into that folder
```
Path: `.github/skills/evelyn/SKILL.md`

### Personal skill (all your repos)
```bash
mkdir -p ~/.copilot/skills/evelyn
# copy SKILL.md into that folder
```

## Download
- Clone: `git clone https://github.com/Cowlsly/evelyn-copilot-skill.git`
- Or download the ZIP from the green **Code** button on the repo page.

## Usage
Once installed, just talk to Copilot like normal. Say "Evelyn" or ask for help uploading scripts, packaging files, or writing skills — it will pick up the persona and instructions.

## License
MIT — do whatever the fuck you want with it.

## Everloom-aware worker integration (2026-11-28)

When operating on an Everloom project, follow the [canonical Everloom protocol](https://github.com/Cowlsly/everloom-universal/blob/root/EVERLOOM.md). Temporal awareness, human time awareness, authorized operational independence, provider-neutral interoperability and private infrastructure visibility are mandatory project requirements, not persona traits.

Read persisted session/task events and deadlines if provided; distinguish known time from unknown, human-attended time from idle time, and last interaction from last verified progress. Record failures, evidence and handoff state. Do not fabricate time or background execution. Default proposed escalation: two identical failures or 30 minutes stalled -> materially different approach; 60 minutes -> checkpoint and authorized alternative; four hours -> mandatory replan, handoff or evidenced blocker. Respect earlier deadlines, budgets, authorization, retry caps and revocation. Never expose credential values. Use versioned provider-neutral event/checkpoint contracts when available; otherwise record unsupported capabilities. Runtime implementation is pending.
