# Related Parties — Requirement Assumptions

Running log of everything we are *assuming* while defining the "associated
businesses becomes its own card, and can contain people" requirement.

Status legend:
- **Confirmed** — Ronith answered this explicitly in session.
- **Inferred** — I derived it from the brief or the existing code; not yet challenged.
- **Open** — still undecided; blocks or shapes work downstream.

Last updated: 2026-08-21. Branch: `related-parties-card`.
Built: all three person-representation variations, behind the proto panel
(`Related parties` group). PM-facing version of the open items:
`PM-QUESTIONS.md`.

---

## 1. What CLEAR returns

| # | Assumption | Status | Why it matters |
|---|---|---|---|
| 1.1 | CLEAR returns a set of **related entities**, each of which is either an organization or a natural person. "Associated businesses" is the current name for a list that is about to stop being business-only. | Inferred | Decides that the container is renamed, not that people get bolted on as an exception. |
| 1.2 | Three row shapes exist: **business + owner(s)** (today), **business only** (no owner known), **person only** (no company). | Confirmed | Direct from the brief. |
| 1.3 | A person-only row is **never** also an owner listed under a business in the same set. The two never refer to the same human. | Confirmed | Kills the "group by owner" complication; person rows are standalone, not a person-centric view of listed businesses. |
| 1.4 | The mix **varies wildly** — some applications are all businesses, some are mostly people. Neither type is the default. | Confirmed | Rules out a separate "People of interest" card; it would be empty on business-only applications and the business card empty on person-heavy ones. |
| 1.5 | The **applicant** (primary entity) is always a business. Persons appear only in the related-parties list, never as the subject of the application. | Inferred | If false, the top card also needs a person mode. **Worth checking.** |
| 1.6 | A business-only row is a *missing-data* case (owner not resolved), not a distinct entity class. It renders as a business with an empty relationship line. | Inferred | Decides whether it needs its own icon/label or just an absent subtext. |

## 2. The list / selector

| # | Assumption | Status | Why it matters |
|---|---|---|---|
| 2.1 | The **flag axis stays primary**: the menu groups Flagged / No flags, as today. Entity type is an *attribute of the row* (icon), not a grouping axis. | Inferred | Two grouping axes in one flat menu conflict; flag status is what drives reviewer work. |
| 2.2 | The header count and the flagged badge span **both types** — "14" and "2 flagged" mean 14 related parties and 2 flagged parties, regardless of kind. | Inferred | If review queues are tracked separately per type, this is wrong. |
| 2.3 | Relationship to the applicant (owner / frequent transactions / unknown) remains **metadata on the row**, not the organizing axis. Carried over from the 2026-07-22 decision, still pending PM confirmation. | Open (deferred) | See memory note `associated-businesses-grouping-decision`. |
| 2.4 | The subtext under a row is the **owner name(s)** for businesses. A business CLEAR returned no owners for reads *"Could not detect owners"* in italic, in the subtext slot and again as an empty state in the inputs column. Person rows still render nothing — a person has no owners to fail to detect. | Confirmed (revised 2026-08-21) | **Reversed.** Originally absent entirely, matching the reference image. Ronith asked for the absence to be stated instead: silence cannot distinguish "none found" from "not looked for", which matters on an audit trail. |
| 2.5 | Every related party — business or person — is still a **full peer**: own inputs, own output sections, own deep-dive drawer. | Confirmed (prior session) | Locked constraint from 2026-07-22. |
| 2.6 | Volume stays 1–10 typical, up to ~30 max, now counting people. | Inferred | Carried from the earlier constraint; adding people may raise the ceiling. |

## 3. The card split

| # | Assumption | Status | Why it matters |
|---|---|---|---|
| 3.1 | The related-parties list becomes its **own card**, sitting below the CLEAR Analysis card for the applicant. Both are visible at once. | Confirmed | Direct from the brief; fixes today's behaviour where drilling in destroys the applicant view. |
| 3.2 | The applicant card **no longer hosts** the associated-businesses control, the breadcrumb, or the drill-in card swap. | Inferred | Follows from 3.1 — otherwise there are two ways to reach the same place. |
| 3.3 | The selector sits **in the new card's header**; the selected party's inputs/outputs render in that card's body, in the same two-column Inputs \| Outputs shape as the applicant card. | Confirmed | Direct from the brief. |
| 3.4 | Something is **always selected** — the card opens on a default party rather than an empty state. Default = first flagged, else first in list. | Inferred | An empty card body on load is dead space. |
| 3.5 | When there are **zero** related parties, the card is not rendered at all. | Inferred | Not yet discussed. |
| 3.6 | Switching parties in the dropdown updates the card body **in place**; it does not navigate, and the applicant card is unaffected. | Confirmed | Direct from the brief. |

## 4. Person rows — content

| # | Assumption | Status | Why it matters |
|---|---|---|---|
| 4.1 | A person's **input table** shows personal fields only (name, DOB, SSN, address, city, state, zip) — the fields already held in `OWNERS`. No "Business" input tab. | Confirmed | Direct from the brief: "in the inputs column, they would just have their personal information". |
| 4.2 | A person's **output list omits business-only sections** — at minimum Business Overview. | Confirmed | Direct from the brief. |
| 4.3 | Which of the other 17 sections are business-only vs person-only is **not yet decided**. Candidates for business-only: Business Overview, Associated Executives, SEC Filing, UCC Filings, Licenses, Marijuana Related Business Records. Candidate for person-only: Death Record. | Open | Blocks the person implementation. Needs a domain answer, not a design one. |
| 4.4 | Omitted sections are **absent**, not shown greyed/"N/A". | Inferred | Affects whether the two card bodies stay visually comparable in length. |
| 4.5 | A **business-only** row's outputs are the same 18 sections as a business-with-owners row — nothing is dropped just because the owner is unknown. | Inferred | Needs confirming: sections that reason about owners may become meaningless. |

## 5. Naming

| # | Assumption | Status | Why it matters |
|---|---|---|---|
| 5.1 | "Associated businesses" must be **renamed** — it is factually wrong once the count includes people. | Inferred | Not cosmetic; the count in the header is the specific thing that breaks. |
| 5.2 | The card is called **"Related parties"** — the KYB/AML term of art covering both natural persons and legal entities. | Confirmed | Chosen 2026-08-21 over "Associated entities" / "Associated records" / "Connections". |

## 6. Scope of this pass

| # | Assumption | Status |
|---|---|---|
| 6.1 | This is a **prototype in `index.html`** using dummy data. No API, no real CLEAR integration. | Confirmed |
| 6.2 | Reviewer flow stays **read-only** — one flag per party, no per-party triage state. | Confirmed (prior session) |
| 6.3 | Execution order: (a) card split + no-owner business rows first, (b) person rows after the design is agreed. | Confirmed |
| 6.4 | The lettered variations (A–F) in `state.mode` are **not carried forward**. They are parked behind the "Old in-card nav" switch, not deleted. | Inferred — needs confirming. |
| 6.5 | All **three** person-representation variations get built and compared, rather than one being chosen by argument. | Confirmed | Matches how A–F were handled; the repo compares by looking. |

## 7. Variations built

| # | Assumption | Status | Notes |
|---|---|---|---|
| 7.1 | The three variations differ **only** in the selector/menu layer. Meta line, inputs, outputs and drawer are shared. | Confirmed (built) | Keeps the comparison honest — only the thing under test varies. |
| 7.2 | **P1 typed** — one card, menu grouped by flag, type icon on every row. | Built | Icons are symmetric: marking only people would imply people are the exception, which "varies wildly" contradicts. |
| 7.3 | **P2 split** — separate business and people cards, each hiding when empty. | Built | Forces two flagged counts by construction (see §2.2 / PM Q5). |
| 7.4 | **P3 sectioned** — one card, menu grouped by type, flag on the row pill. | Built | Trade observed in the prototype: a flagged *person* now sits below 14 business rows instead of at the top with the other flagged parties. |
| 7.5 | The selector button shows the **selection**, not the control's name — the card title already labels it. | Confirmed | Departs from the reference image, which labelled the button because it had no card title above it. |
| 7.6 | **P4 tabs-in-menu** — P3's type tabs moved inside the dropdown. | Built | |
| 7.7 | **P4 is the chosen direction** and the prototype's default. P1–P3 stay switchable for comparison. | Confirmed 2026-08-21 | The card keeps one control instead of two. Trade accepted: the flagged-type dots are behind a click, where P3 showed them permanently. |

---

## Open questions, collected

See `PM-QUESTIONS.md` for the PM-facing version with context and options.

1. **1.5** — Can the applicant itself ever be a person?
2. **2.2** — Does the flagged count span both types, or are they reviewed separately?
3. **4.3** — Which output sections are business-only vs person-only? (domain answer needed)
4. **4.5** — Do owner-less business rows lose any owner-dependent sections?
5. **3.5** — What happens when there are zero related parties?
6. **6.4** — Do the A–F variations survive, or does the new card replace them?
7. **2.3** — Group by relationship instead of flag status? (deferred 2026-07-22)
8. **2.6** — Does adding people raise the ~30 volume ceiling?

Resolved:

- ~~**5.2** — Final name for the card. **"Related parties".**~~
- ~~Can a person row also be an owner under a listed business? **No, disjoint.**~~
- ~~Typical mix of people vs businesses? **Varies wildly.**~~
