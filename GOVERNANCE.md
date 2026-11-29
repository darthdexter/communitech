# Governance

## Where decisions get made

Right now, Dexter (darthdexter) is the sole maintainer across all Communitech
repos. That's a starting condition, not the design goal. This document exists
to make the project's continuation **not depend on any one person**,
including him.

## What makes a project survivable without its founder

1. **The license is the real continuity plan.** Every project repo carries an
   open license (see each repo's `LICENSE`). That means if Dexter disappears
   tomorrow — no response, no commits, nothing — anyone can still legally
   fork the repo, keep building, and publish their own version, with no
   permission needed from anyone. This is deliberate and is the single
   strongest guarantee in this whole document.
2. **Docs are written for a stranger, not a successor.** Each project repo's
   README states its current status, what's been decided, what's still
   open, and what domain expertise (if any) is still needed before publishing
   claims — see the [safety framework](./docs/safety-regulatory-framework.md)'s
   tier and practitioner-gate system. The goal is that someone with no prior
   context can read one repo and know exactly where it stands.
3. **Anyone can become a maintainer.** There's no formal application. Sustained,
   good-faith contribution to a project repo (several merged contributions,
   or demonstrated domain expertise relevant to that project) is enough grounds
   to request write access on that repo. This mirrors the anti-capture rules in
   the safety framework: credentials gate competence, not identity, and no single
   institution or person gets to be the sole gate for a domain.
4. **No repo is allowed to go dark silently.** If a project repo has had no
   maintainer activity (merges, issue responses) for 6 months, any contributor
   can open an issue flagging it as unmaintained. That issue itself is enough
   signal for a new contributor to fork and continue under the same license —
   no one needs to wait for a formal handoff.
5. **Ownership is moving to a GitHub organization, not staying on one personal
   account.** Repos currently live under `github.com/darthdexter` as an interim
   step. Once a `Communitech` GitHub organization exists, repos transfer there
   (a non-destructive operation — history, issues, and stars carry over), and
   admin access on that org is meant to be held by more than one person over
   time.

## Review and anti-capture

Project-specific review (safety tiers, practitioner sign-off) follows the
[safety & regulatory framework](./docs/safety-regulatory-framework.md),
including its anti-capture rules: published criteria, no exclusivity for
practitioners or institutions who collaborate, independent second review on
request, and public hold/rejection-rate statistics once there's real
submission volume.

## What this document is not

This is a working governance draft for a project still in its conceptual
phase. It is not a legal entity's bylaws, and Communitech is not currently
incorporated as a non-profit or any other legal structure. Treat it the same
way the safety framework treats itself: a serious starting policy, revisited
as the community gets real contributors and real submissions.
