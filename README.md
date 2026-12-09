# Audienti methodology

One independently installable skill for planning Audienti campaigns and learning from prospect conversations. A campaign is a disciplined GTM experiment: a premise, the signals that justify outreach, an approach, a cadence and a kill, change or promote verdict. Exo calls it a campaign so starting one takes fewer mental calories; the rigor stays the same.

Signal Research is a separate plugin for evidence collection and minimal fit research. Offer Research is a separate plugin for sharpening an offer and drafting a validation campaign. Exo is the workspace for records and UI.

## Install

After this repository and its marketplace entry are published, install `audienti-methodology` from the `audienti` marketplace in your agent environment. For local use, load `skills/audienti-methodology/SKILL.md`. The skill needs no API keys or Exo installation. Manifests ship for Claude Code (`.claude-plugin`), Codex (`.codex-plugin`) and Grok (`.grok-plugin`).

## What the skill covers

- Defining a campaign with the [campaign template](skills/audienti-methodology/references/campaign-template.md): premise, audience, signals, approach, cadence and verdict.
- Informants, champions and buyers: who each is, what each needs, and how a campaign sequences outreach from one to the next.
- Running the method in Exo with `@audienti/cli`: offers, audiences, campaigns, signals, playbooks, the Backlog, the Action Inbox, and outcomes measured as meetings held and accepted opportunities.

It preserves uncertainty and discovers roles through conversation rather than guessing them from titles. It does not send messages or schedule work.

## Ownership

Edit methodology here. Consumers may ship a pinned, unmodified snapshot for offline onboarding, recording this repository and commit. Do not maintain a separate authored copy in Exo.
