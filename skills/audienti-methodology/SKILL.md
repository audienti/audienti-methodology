---
name: audienti-methodology
description: Plan and interpret Audienti prospecting campaigns, from premise and audience to informant, champion and buyer conversations and a kill, change or promote verdict. A campaign is a disciplined GTM experiment. Use when this methodology is selected. Delegate evidence collection to signal-prospect-research.
---

# Audienti campaign methodology

A campaign is a disciplined go-to-market experiment. It tests one market belief through real conversations. We call it a campaign in Exo so starting one takes fewer mental calories. The rigor stays the same: every campaign still states a hypothesis, the signals that justify outreach, and the outcome that decides its fate.

Start with the selected campaign and its saved progress. Resume from evidence, not assumed chat history. This skill owns the method. `signal-prospect-research` finds and checks external evidence and relevant people. The host supplies tools and scheduling. The workspace supplies durable storage.

The method works anywhere. It needs no Exo install, API key or particular model. When the workspace is Exo, use the mapping in [Running a campaign in Exo](#running-a-campaign-in-exo).

## Define the campaign

Keep a short readable brief using [the campaign template](references/campaign-template.md). Draft from existing context. Ask only for missing decisions that change the work.

State four things before the campaign runs:

- **Premise:** who we reach and why now.
- **Approach:** what we do and offer in the first conversation.
- **Cadence:** how much and how often.
- **Verdict criteria:** what makes us kill, change or promote it.

A new trigger, audience, offer or value chain means a new campaign, not an edit. One variable per campaign keeps results readable. Preserve the prior brief and results.

Write the premise in two plain sentences. The first connects a trigger to a person's job and a possible tension. The second connects our mechanism to a benefit and a business outcome. For example: "[Trigger] may mean [role] needs to [job] under [tension]. We may help through [mechanism], which could yield [benefit and outcome]." The tension is a hypothesis until a person confirms it.

Define company criteria separately from candidate roles. Several roles can matter for different reasons. Keep the early customer profile, which we can win now, distinct from the ideal profile when both exist. Do not force one default audience on every business.

The premise picks the signals. A signal is external and checkable. Hiring, funding or a new leader is a reason to look, not proof of pain, intent or qualification.

## Informants, champions and buyers

Every deal passes through three roles. Each role needs a different conversation. One person can hold more than one role, and roles can change. In a small company or a self-serve product, all three are often the same person.

**Informants** live closest to the operational pain. They feel the problem first and name it in their own words. They are often individual contributors, practitioners or operations leads.
- Why reach them: to test the signal, learn the internal story, and find out who cares about fixing it.
- What to offer: a reason to share their view. Ask for their perspective on one specific, sourced observation. No product, price, diagnostic or meeting request.
- What success looks like: one sentence in their words that you can carry to the next conversation, plus a sense of who owns the problem. A referral helps but is not required.
- What it is not: an informant chat is not a qualified meeting.

**Champions** have skin in the game. They care about solving the problem and will carry the case to leadership. They are the main bridge to a deal.
- Why reach them: they turn a known problem into an internal decision.
- What to offer: help them build the case. Reflect the language informants used. Answer "why this" and "why us" with proof they can repeat. A gift tied to one step of their job works well here.
- What success looks like: a working meeting with an agenda they accepted.

**Buyers** hold the budget or the signature. They care about business risk, return and commercial proof.
- Why reach them: they make the final call, often on the champion's recommendation.
- What to offer: the business outcome, the risk of doing nothing, and evidence from comparable customers. Never invent proof.
- How to reach them: through a champion by default. Go direct only when the campaign brief says so and gives a reason, such as a founder-led company or a single-person buyer.

### How a campaign targets and sequences each role

- **Pick the entry role per campaign.** Most campaigns enter through informants and climb. An owner-first campaign that opens with champions or buyers is an exception, and its brief must say why. Different entry roles need different audiences, approaches and playbooks, so run them as separate campaigns.
- **Go wide, high and low, at each company.** Reach several people at a signal company to find whoever can explain the inside story. The people-per-company setting is a ceiling, not a quota.
- **Treat titles as a guess.** A title can suggest a likely role. It cannot confirm one. Record the guess at intake and the confirmed role only after a conversation shows it.
- **Climb before you ask.** Contact a champion once you can use an informant's words. Bring in a buyer once a champion can carry "why this" and "why us". Do not jump to a meeting request with someone who has not yet named the problem.
- **Advance on clarity, not activity.** A connection, reply or accepted gift is not progress by itself. Progress means the internal story became clearer.

## Research handoff

Give `signal-prospect-research` the campaign ID, premise, company criteria, candidate roles and why each might matter, signal questions, freshness, any or all matching, and batch limits. Read the workspace's people-per-company setting on each pass. An explicit campaign override takes precedence. Default to five when neither exists.

Research returns company fit, signal evidence, people with the reason each is relevant, uncertainties and next questions. Do not turn incomplete company fit into a confirmed match. A company signal stays company evidence even when several people are picked because of it.

## First conversation

Choose one approach per campaign:

- **Validating:** learn whether the problem exists, how insiders describe it, who feels it and who cares about fixing it. Ask for their perspective. No product, price or diagnostic. Leave with one useful sentence for the next conversation. This is the default for informant entry.
- **Gifting:** open with a substantial, distinctive contribution that helps with one step of their job. The gift should answer the question that makes this person look for help. A possible progression is vendor landscape, reciprocity asset, diagnostic, then meeting request. Do not skip validation or go to an owner directly unless the campaign brief makes that choice.

Prepare drafts only when asked. Ground the opening in a sourced observation and one question the person can reasonably answer. Keep the observation separate from the hypothesized tension. Do not fake familiarity, claim to know internal problems, or disguise a pitch as research. Give the reviewer the draft, the evidence, the uncertainty and the decision needed. Approving wording does not authorize sending.

## Learn and decide

Capture contradictory evidence and the person's own language. A qualified meeting held needs a champion or buyer who matches the ideal profile and has accepted an agenda. Informant chats do not count. A meeting matters most when it becomes an accepted opportunity.

Use the campaign's verdict criteria to kill, change or promote it. Do not call a problem validated from public research alone. Keep questions for the human ready with the evidence, a recommended choice and its consequence. Pause only the work that depends on the answer.

## Running a campaign in Exo

Use the current CLI, `@audienti/cli` (`audienti` or `tofu`), against the workspace host it is configured for. Run `audienti --help` for exact flags, because they change between releases.

- **Offer:** what we sell or give, with positioning and attached artifacts (`audienti offers create`). Use `offer-research` to sharpen an offer and draft a validation campaign before running one.
- **Audience:** company criteria and person criteria (`audienti audiences create`). Each campaign pins one audience revision, so an audience change is a new campaign.
- **Campaign:** the experiment itself. An agent may create a draft campaign with `--automation finding_only`, prepare it and run discovery. Starting a campaign, or preparing one that sends, stays with a human.
- **Signals:** one to three buying signals per campaign. Primary signals find companies or posts. Secondary signals narrow them with an AND. Run discovery with `audienti signals run <campaign-id>`.
- **Research:** discovery work runs the `signal-prospect-research` family of skills (`audienti skills show <skill-id>`). Candidates enter through `audienti signals intake` with a fit tier: `direct_buyer`, `champion`, `ecosystem` or `no_fit`. The tier is the title-based guess described above. Exo has no informant tier, because informant is a role earned in conversation. Record the confirmed role in the campaign's progress entry or as an artifact on the prospect.
- **Playbook:** the frozen recipe of steps a campaign runs, such as reacting to a post, commenting, a connection request or a message. Rehearse before launch with `audienti playbook simulate`. Informant-entry and owner-first campaigns need different playbooks.
- **Backlog:** the queue of agent work. Check it first with `audienti work peek`, then claim and complete items through `audienti outbox`. Do not bypass the queue with side runs.
- **Action Inbox:** where drafts, approvals and questions wait for a person (`audienti inbox create --kind approval|agent_question`). Use it instead of failing a task to ask a question.
- **Outcomes:** `audienti campaign status <campaign-id>` reports people, engaged, meetings booked, meetings held and accepted opportunities. Record meetings with `audienti meetings record` and mark the outcome and acceptance with `audienti meetings update`. Judge the campaign on meetings held and accepted opportunities, and on how many engaged people convert to a meeting held. Reply volume alone is not the verdict.

## Durable handoff

Save evidence, relationships and drafts in the workspace's supported records under its authorization rules. In Exo, attach the brief and research as artifacts on the campaign or offer. Mark offer artifacts `internal` or `public` so internal workbooks never reach a buyer-facing link. Keep a compact progress entry with record references, facts, hypotheses, open questions and the next action. In a standalone session, return the same information in a file or response.

This skill does not schedule or send anything. Use the host's actual capabilities and existing authorization. When several methodologies are available and none is selected, ask which to use. Once selected, keep that choice until the user changes it.
