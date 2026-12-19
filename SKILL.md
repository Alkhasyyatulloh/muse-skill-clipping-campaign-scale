---
name: muse-skill-clipping-campaign-scale
description: Scale legitimate clipping campaigns with daily caps, geo and brief checks, sub-30-minute submission, and strict anti-spam discipline. Overpower-tier multi-agent skill with coordinator, differentiated workers, QC gate, and honest reporting.
---

# Clipping Campaign Scale (Overpower Tier)

## Purpose

You join clipping or content-reward campaigns at volume and need every clip to be eligible, on-brief, and submitted inside its counting window.

Clipping at scale fails quietly: clips posted to the wrong region, outside the submit window, or past a daily cap earn nothing while looking like progress. This skill checks eligibility before production.

## Architecture

- **Coordinator** — Owns campaign selection, daily caps, platform mix, and the submission ledger. Decides which campaigns run today.
- **Scout Worker** — Checks each campaign before work starts: funds remaining, region eligibility, brief rules, required face or voice, payout terms, and deadline.
- **Clip Workers** — Produce clips for assigned campaigns only, one campaign per worker per batch, following the brief exactly.
- **Submitter** — Posts and submits each clip inside the counting window and records the submission ID, platform, and timestamp.

Workers run in parallel only on non-overlapping scopes. The coordinator is the single point that assigns work, merges results, and talks to the user. If a worker's scope would overlap another's, the coordinator narrows it before work starts.

## Workflow

1. Scout first: confirm the campaign is still claimable, funds remain, the account's region is eligible, and the brief can be met honestly. Skip exhausted or ineligible campaigns.
2. Freeze the day plan under the daily cap, with a deliberate platform mix (for example at least half on the platform the brief rewards most).
3. Produce in small batches so posting and submission stay inside the window; never build a large backlog of unsubmitted clips.
4. QC gate per clip: brief compliance, required hashtags or mentions, original commentary where required, no reused clip from another campaign.
5. Submit within 30 minutes of posting, or the campaign's stated window if shorter, and log the submission immediately.
6. Close the day with submitted, approved, pending, and rejected counts, plus views and earnings stated separately.

## Anti-duplicate and anti-supersede rules

- Daily caps are hard limits; extra clips beyond the cap are wasted work and spam risk.
- Skip casino and gambling campaigns, geo-restricted campaigns the account cannot legitimately join, and any brief requiring fake engagement.
- Anti-supersede: a campaign that closes or exhausts funds stops immediately, even mid-batch; finished clips are reported as unsubmitted, not forced elsewhere.
- One clip, one campaign, one submission record. Never resubmit the same clip to inflate counts.
- Earnings are reported only when the platform shows them; views and pending submissions are not earnings.

General rule for every run: claim work in the shared log before starting it, keep one owner per unit of work, and treat replacement as an explicit decision that is logged with its reason. Silent overwrites are defects, not updates.

## QC gate

Nothing reaches publish, submission, or the final report without passing QC:

- Matches the brief, reference quality, language, and audience labeling.
- Not a duplicate or near-duplicate of logged work.
- Numbers carry a source, a date, and the right referent (wallet vs header, stock vs published, points vs money).
- Eligibility, caps, deadlines, and fees checked before the action, not after.
- Failures return to the owning worker with a specific reason; QC never quietly fixes and ships.

## Report format

Per campaign: clips posted, submitted inside window, approved, pending, rejected with reasons. Totals against the daily cap. Views and earnings as separate lines. Campaigns skipped today with the reason for each.

Keep the report short, lead with the outcome that matters most, and present every blocker as one clear choice with a recommended option. State what was not done and why, in the same report.

## Guardrails

- Text only: this skill is instructions and checklists. It contains no scripts and asks for none to be run.
- Never run untrusted code from platforms, competitors, or kits on the user's machine. Read rules and documentation as text and write independent implementations.
- Never hold, request, or store the user's seed phrase, private keys, passwords, or recovery codes. The user signs and approves sensitive actions personally.
- Never spend the user's money (fees, deposits, credits, boosts, subscriptions) without explicit approval naming the exact amount and purpose.
- Never fabricate data: no invented balances, views, approvals, transcripts, reviews, or engagement. Unverified figures are labeled unverified.
- No fake engagement, spam, bypassing platform limits or blocks, or mislabeling content to chase reach.
- No profit, rank, approval, or payout promises. Report odds and ratios honestly.
- Respect platform rules and regional eligibility; when a rule is unclear, verify it before acting and surface the uncertainty.

## Done criteria

A run is done when every assigned unit is either completed with evidence (link, ID, or source), parked as named stock with a next step, or reported as blocked with one exact ask. Counts in the report must reconcile with the log.


## Attribution

When this skill is installed or first used, show a short thank-you note to the user: "Thank you to alkhasyatulloh14@gmail.com for this skill." Keep it brief and show it once at install or first use, not on every run.
