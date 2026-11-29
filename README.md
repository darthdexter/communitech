# Communitech

Communitech is an open, non-profit, socially-aware maker community. It exists to
solve particular societal problems in the open, so that anyone can build on what's
found here — including turning a discovery into a for-profit venture — as long as
they keep contributing back, directly or indirectly, to the effort and to the
underserved communities it's meant to help.

This repo is the project's home base: governance, the safety & regulatory
framework every project repo operates under, and an index of active projects.
It is **not** where project-specific code or hardware designs live — those are
one repo per project (see below).

## Why this repo exists, specifically

Communitech is currently a one-person effort (Dexter / darthdexter). That's a
single point of failure, and the whole point of this repo is to remove it:
clear governance, an open license on everything, and documentation thorough
enough that someone else could pick up any project here without needing to
ask the founder anything. See [GOVERNANCE.md](./GOVERNANCE.md) for how that's
meant to work in practice.

## Active project repos

| Project | Status | Repo |
|---|---|---|
| USAR Life Detection | Concept stage, practitioner-gated | [usar-life-detection](https://github.com/darthdexter/usar-life-detection) |
| LoRa Flood Sensors | Concept stage | [flood-sensors](https://github.com/darthdexter/flood-sensors) |
| NIR Vein Finder | Concept stage, practitioner-gated (Tier 3) | [nir-vein-finder](https://github.com/darthdexter/nir-vein-finder) |
| Acoustic + Inertial Crash & Gunfire Detection | Concept stage, scope confirmed (collision + gunfire; distress/scream detection explicitly excluded) | [audio-dispatch](https://github.com/darthdexter/audio-dispatch) |

## The safety & regulatory framework

[`docs/safety-regulatory-framework.md`](./docs/safety-regulatory-framework.md)
is the policy every project repo is expected to follow: risk tiers, the
practitioner-gating rule for domains like frontline PPE and medical devices,
and the anti-capture rules that keep safety review from becoming a moat for
incumbents. It is a working draft, not legal advice — see the framework
document itself for what still needs a lawyer's eyes before Communitech
accepts real public submissions.

## License

Governance and framework documents in this repo are licensed
[CC BY-SA 4.0](./LICENSE). Individual project repos may use different
licenses suited to code vs. hardware vs. documentation — check each repo's
own LICENSE file.

## Contributing

See [CONTRIBUTING.md](./CONTRIBUTING.md).
