# Communitech Safety & Regulatory Framework

*Drafted Sept 2026. This is a working policy document, not legal advice — before Communitech accepts real submissions, have a lawyer review the liability language and, for any bio/health/food-related category, a domain safety expert review the review process itself.*

## Bottom line

Communitech should launch with (1) a risk-tiered content system so oversight scales with actual danger instead of one-size-fits-all disclaimers, (2) a hard no-go list for categories where even "try at your own risk" framing is irresponsible, and (3) disclaimers that travel with the content itself (not just live on the site) since social sharing strips context. The single biggest risk is not liability language — it's the platform *implicitly endorsing* an experiment by publishing or featuring it. Endorsement, not hosting, is where "hosting a community" turns into "the community's fault."

## What existing communities already learned (why the fence is there)

- **DIYbio / Genspace / biosafety community**: decades of amateur-science precedent (ham radio, rocketry) shows self-regulating communities work when they pair codes of conduct with real access to expertise — DIYbio runs an "Ask a Biosafety Expert" service rather than relying on disclaimers alone. Lesson: for higher-risk categories, route to a human with relevant knowledge before publishing, don't just post a warning label. [DIYbio Safety](https://diybio.org/safety/), [DIYbio Codes](https://diybio.org/codes/), [Genspace Biosafety Handbook](https://www.genspace.org/community-biology-biosafety-handbook)
- **Open source hardware / OSHWA / "as-is" licensing**: standard practice is explicit as-is, no-warranty, no-liability language, but the Open Source Guide itself stresses this is not a substitute for real legal review, and courts have increasingly tested how far these disclaimers hold up when a platform actively curates content. Lesson: disclaimer language is necessary but not sufficient, and gets weaker the more the platform "does" with the content (features it, ranks it, badges it "verified"). [Open Source Guide: Legal Notices](https://opensource.guide/notices/), [cos(h) disclaimer](http://cos-h.cc/education/disclaimer/)
- **Section 230 / platform liability**: protects platforms from liability for merely hosting third-party speech, but does **not** protect against product-liability or physical-harm claims, and offers less protection the more a platform's own conduct (editorial curation, algorithmic promotion, "featured" labels) contributes to the harm. Lesson: keep any "featured/verified" labeling tied to an actual review, or don't use those labels at all — an unearned badge of trust is the legal and ethical failure mode, not the underlying user content.
- **FDA / FTC health & disease claims**: any claim that something diagnoses, treats, prevents, or cures a disease — or that food/water is safe to consume — is regulated regardless of who makes it (a company, a user, or the platform indexing it). Lesson: the platform's own copy, categories, and search/tag language must never restate a contributor's claim in a way that reads as the platform's own assertion.

## Risk tiers (MECE across content types, not domains — "mixed/undefined" domain means the system has to work for whatever gets submitted)

| Tier | Examples | Publishing path | Required disclaimer |
|---|---|---|---|
| **Tier 0 — Documentation & data** | Sensor readings, measurements, observations, open data, write-ups with no build/consume/apply instructions | Publish immediately | Standard site-wide disclaimer only |
| **Tier 1 — Physical builds, general** | Electronics, 3D printing, mechanical devices, off-grid energy rigs, tools | Publish immediately, contributor self-tags safety notes (voltage, moving parts, heat) | Standard disclaimer + tier-specific safety checklist shown on the page |
| **Tier 2 — Elevated physical risk** | Combustion, high voltage/current, chemistry (non-controlled substances), structural/load-bearing builds | Held for one community safety reviewer sign-off before publishing | Prominent red-banner disclaimer, required at top of the write-up and embedded in any auto-generated share image |
| **Tier 3 — Biology, health, food, water** | DIY bio, anything ingested/applied to the body, water filtration/potability, food preservation, medical/assistive devices | Held for review by a contributor with relevant domain background (not just "community" review); if none available, published as "unreviewed — data only," explicitly stripped of any efficacy/safety claim | Prominent red-banner disclaimer + explicit "not evaluated by a regulatory body, not a substitute for professional advice" line |
| **Blocked — no publishing path** | Weapons/explosives instructions, controlled-substance synthesis, pathogen enhancement or "gain of function"-style work, anything claiming to diagnose/treat/cure/prevent disease, potable-water or food-safety claims without independent lab verification | Not accepted; flagged submissions are removed and the submitter is told why | — |

Contributors self-tag a tier at submission; moderators can re-tier. The blocked list is enforced regardless of tag.

## Practitioner-gated domains (orthogonal to the tiers above)

The tiers above answer "how much review before this publishes." A separate gate answers a harder question: for some categories, the community doesn't have standing to design alone, because the people who'll depend on the result in the field hold knowledge — often encoded in decades of injury data and formal standards — that a hobbyist community cannot reconstruct from first principles. Work in a practitioner-gated domain is blocked from publishing **at any tier** until a named professional from the relevant field has been involved from the start of the design work, not brought in to review a finished prototype.

**Worked example — a firefighting helmet.** Before design work starts: permission from the department or union to begin at all, not a conversation with one off-duty contact. Close, ongoing collaboration through the build — active firefighters and rescue workers in the design sessions themselves. An honest citation of the standard the design targets (NFPA 1971 in the US, EN 443 in the EU) or an explicit statement that it does not yet meet one. No claim that the result "reduces heat stress," is "field-ready," or is otherwise safe for real use publishes without the practitioner's written sign-off and their name on the entry as a co-author, not a footnote.

**Starting list of practitioner-gated domains** (expand as the community takes on new categories):
- Firefighting, rescue, and other frontline-responder personal protective equipment
- Medical and assistive devices, including anything worn or implanted
- Structural components meant to bear real loads in public or shared spaces
- Water potability and food-safety systems serving a community rather than an individual household

**What makes this mutually beneficial, not extractive:**
1. **Ask why the current design looks the way it does, first.** Frontline gear is usually shaped by injury data and hard-won standards, not tradition — Chesterton's fence applies to the equipment itself, not just to Communitech's own policies. Understand what the existing design already solves before proposing to change it.
2. **Make it worth the practitioner's time.** Co-authorship and public credit, first look at every prototype, and — as importantly — a standing channel for the practitioner to bring their *own* unsolved field problems to the community, so the relationship isn't one-directional volunteer labor for a hobby project.
3. **Never let the practitioner carry the liability alone.** Their name on an entry documents that their expertise shaped the design; it does not make them personally responsible if a builder elsewhere executes it badly. That responsibility stays with Communitech's review process and the individual builder.
4. **Route through the institution, not just an individual.** Contact the department, union, professional association, or credentialing body — not only a sympathetic individual practitioner — both because it surfaces the right domain knowledge and because it avoids putting one person in the position of informally vouching for the whole community's use of their profession's name.

## Guarding against gatekeeping and regulatory capture

Safety review and expert sign-off are exactly the tools regulatory capture is made of — an incumbent doesn't have to outcompete an open alternative if it can get the review process to sit on it instead. Communitech's tiers and practitioner gates catch real harm; these rules keep them from quietly becoming a moat:

1. **Published criteria, written reasons.** Every tier and gate is public, not left to reviewer discretion. A hold or rejection comes with an entry-specific written reason, never a bare "policy" citation.
2. **No exclusivity.** Partnering with a practitioner, department, or company on an entry grants credit — never a veto, an exclusive license, or a patent claim over the underlying idea. Anyone else can pursue the same problem in parallel.
3. **Independent second review on request.** A contributor who is held or rejected can request review by someone who wasn't part of the original decision and has no relationship to an incumbent player in that space.
4. **Credential requirements gate competence, not identity.** Where practitioner sign-off is required, the bar is relevant demonstrable knowledge — never a specific employer, degree, or membership that would let one institution act as sole gatekeeper for an entire domain.
5. **The commons stays a commons.** No submission may attach terms letting one party enclose it. Every published entry stays buildable by anyone — for profit or not — under the same "keep contributing back" terms the whole project runs on.
6. **Review timing and outcomes are measured and published.** Aggregate hold/rejection-rate statistics are public, so a pattern that favors incumbents or stalls independent/open contributors is visible before it becomes entrenched practice.

A review process that slows a compliant open alternative to shield a proprietary incumbent has failed exactly as badly as one that lets something genuinely dangerous through — treat the two failure modes as equally serious, not as a tradeoff where safety always wins by default.

## Practical rules that follow from this

1. **Never let the platform's own language upgrade a claim.** Category names, search filters, and "trending/featured" modules describe what something *is* (a build log, a dataset), never what it *does* (works, cures, is safe).
2. **No unearned trust badges.** "Verified" or "featured" only appears on content that actually went through the Tier 2/3 review path — otherwise it's absent, not defaulted to "unverified."
3. **Disclaimers travel with the content, not just the page.** Any auto-generated social preview card, PDF export, or share image embeds a one-line safety disclaimer in the image itself, since a screenshot or repost strips surrounding page context.
4. **A visible, easy reporting/flagging path** for community members to flag content that's mis-tiered, unsafe, or crosses into the blocked list — reviewed within a stated turnaround (e.g., 48 hours for flags on Tier 2/3 content).
5. **Jurisdiction humility.** Communitech is open and international; safety norms, legal thresholds, and what's regulated vary by country. The framework defaults to the most conservative common denominator (e.g., US FDA-style claim restrictions + EU product-safety norms) rather than assuming one jurisdiction's rules.
6. **Real legal review before scaling.** This document is a defensible starting policy, not a substitute for a lawyer reviewing the actual Terms of Use once the community has real traffic and real Tier 2/3 submissions.

## Open items to revisit once the community has real content

- Who are the actual Tier 2/3 reviewers, and how are their credentials/relevant background represented to the community (without overstating them as "official" regulators)?
- What's the appeals process when a submitter disagrees with a tier or a block?
- Should Tier 3 (bio/health/food) require a cooling-off/expert-triage step even before "unreviewed — data only" publishing, given FDA/FTC exposure is broader than other tiers?
