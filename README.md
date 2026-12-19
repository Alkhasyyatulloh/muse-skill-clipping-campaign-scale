# Clipping Campaign Scale

Scale legitimate clipping campaigns with daily caps, geo and brief checks, sub-30-minute submission, and strict anti-spam discipline.

## Tier: Overpower

This is an **Overpower-tier** Muse skill: the advanced, multi-agent level above single-agent prompt skills. Instead of one agent doing everything, it defines a coordinator, specialized workers, a QC gate, and a shared ledger, so parallel work stays differentiated, verifiable, and honest. Use it when the workload is daily, parallel, and easy to miscount.

## When to use it

You join clipping or content-reward campaigns at volume and need every clip to be eligible, on-brief, and submitted inside its counting window.

Clipping at scale fails quietly: clips posted to the wrong region, outside the submit window, or past a daily cap earn nothing while looking like progress. This skill checks eligibility before production.

## What is inside

- `SKILL.md` — the complete skill: architecture, workflow, anti-duplicate and anti-supersede rules, QC gate, report format, and guardrails.
- `examples.md` — short example prompts with the expected shape of the output.
- `LICENSE` — MIT.

## Install and use as a Muse skill

1. Copy this folder into your Muse skills directory (for example `~/workspace/custom-skills/muse-skill-clipping-campaign-scale/`), keeping `SKILL.md` at the folder root.
2. Start a session and invoke the skill by name, or describe the task so Muse matches the skill description in the `SKILL.md` frontmatter.
3. Give the coordinator your constraints up front: targets, caps, deadlines, budget (default zero spend), and what must never be touched.
4. Expect a plan first, parallel worker output second, and a money-and-status report last. If a report ever mixes stock with published work, points with money, or entries with earnings, send it back against the report format in `SKILL.md`.

No scripts are included or required. The skill is text-only by design.

## Topics

claude-skill, multi-agent, clipping, campaigns, anti-spam, quality-control, workflow

## License

MIT. See `LICENSE`.


## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!


When Muse installs this skill, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
