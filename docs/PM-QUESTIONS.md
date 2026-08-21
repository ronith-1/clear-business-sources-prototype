# Questions for PM — Related parties

Everything we had to assume to build the "Related parties" card. Each item says
what we assumed, what we built meanwhile, and what breaks if the assumption is
wrong — so you can skim for the ones that actually matter and skip the rest.

Companion file: `RELATED-PARTIES-ASSUMPTIONS.md` (the full assumption ledger,
numbered; refs like §1.5 point there). Prototype: `index.html` on branch
`related-parties-card`.

**Status:** all ten open as of 2026-08-21.

---

## Blocking — we guessed at domain facts we can't derive

### 1. Which CLEAR sections are business-only, and which are person-only? (§4.3)
You said a person won't have rows like "Business Overview". We need the full split
of the 18 sections.

Our placeholder drops **6** for a person:
Business Overview · Associated Executives · SEC Filing · UCC Filings ·
Licenses · Marijuana Related Business Records → leaving 12.

And drops **nothing** for a business — so a business still shows Death Record,
which may be wrong.

*What breaks if wrong:* the person view shows sections CLEAR never populates, or
hides ones reviewers need. This is the one question we genuinely cannot answer
from the design side.

### 2. What does CLEAR actually return for a person-only entity? (§4.3)
Same record types as a business (liens, judgements, criminal, bankruptcy), or a
different set entirely? Question 1 assumes it's a subset of the same 18. If it's
a different schema, the person view is a different component, not a filtered one.

### 3. When a business has no known owner, does anything change? (§4.5)
*Assumed:* no — an owner-less business keeps all 18 sections, it's just a
missing-data case. But sections that reason about owners (Associated Executives,
Criminal Record) may be meaningless or empty when there's no owner to check.

---

## Structural — changes how much we build

### 4. Can the applicant itself be a person? (§1.5)
*Assumed:* no. The subject of an application is always a business; people appear
only in the related-parties list.

*What breaks if wrong:* the top CLEAR Analysis card also needs a person mode —
person inputs, filtered outputs, no owner tabs. Meaningfully more work, and it
changes whether "Related parties" is even the right frame.

### 5. Is the flagged count one number across both types, or two queues? (§2.2)
*Assumed:* one. `Related parties 14 | 2 flagged` means 14 parties and 2 flagged
parties, whatever kind they are.

*What breaks if wrong:* this decides whether one of the three variations is
viable at all — the **Split cards** variation forces two separate counts by
construction. If reviewers work businesses and people as one queue, that
variation is wrong on principle, not just on taste.

### 6. Are the old A–F navigation variations still live for anyone? (§6.4)
The prototype carries six earlier navigation explorations (temp tabs, breadcrumb,
triage banner, banner switcher, pinboard). The Related parties card replaces all
of them for the CLEAR module.

*Assumed:* the card is the committed direction. We've **parked** A–F rather than
deleting them, so this is reversible — but say the word if any are still in play.

---

## Naming and language

### 7. Is "Related parties" the right product term? (§5.2)
"Associated businesses" becomes factually wrong the moment the count includes
people — that's what forced a rename, not a preference.

We picked **Related parties** because it's the KYB/AML term of art covering both
natural persons and legal entities. Rejected: "Associated entities" (engineering
language in the UI), "Associated records" (says nothing about who), "Connections"
(loses the compliance register).

*Question:* does product language elsewhere in the app already fix a different
word for this?

---

## Deferred decisions worth revisiting

### 8. Should the list be organized by relationship instead of flag status? (§2.3)
Deferred on 2026-07-22 pending your input; still open.

*Current behaviour:* the menu groups **Flagged / No flags**. Relationship
(linked owner · frequent transactions · unknown) is shown as metadata on the
selected party, not used to group.

*The alternative:* organize by "what else does this person own?" — group by
owner. We deliberately didn't build it. Worth a decision now, since we're
touching this list anyway.

### 9. What should an empty state say? (§3.5)
*Assumed:* zero related parties → the card doesn't render at all.

*Counter-argument:* for an audit trail, an explicit "CLEAR returned no related
parties" is stronger evidence than an absent card — a reviewer can't tell the
difference between "none found" and "not run".

### 10. Volume ceiling with people included? (§2.6)
The earlier constraint was 1–10 typical, up to ~30 max. Was that a business-only
figure? Does adding people raise the ceiling, and if so to what — the menu's
scroll behaviour and the "show all" threshold depend on it.

---

## Already answered — recorded so we don't re-ask

| Q | Answer | Date |
|---|---|---|
| Can a person-only row also be an owner listed under a business in the same set? | **No — always disjoint.** People in the list have no companies in the set. | 2026-08-21 |
| Typical mix of people vs businesses? | **Varies wildly** — some applications all businesses, some mostly people. Neither is the default. | 2026-08-21 |
| Is each related party a full peer (own inputs, full outputs, own drawer)? | **Yes.** | 2026-07-22 |
| Is the reviewer flow read-only? | **Yes** — one flag per party, no per-party triage state. | 2026-07-22 |
