# Prospect: Superpatch

**Last updated:** December 11, 2026
**Stage:** Demo complete: second Wayroo demo, 2026-12-11. Superpatch is reviewing internally and is due to reply **around Wednesday 2026-12-16**. Autumn to propose a follow-up on widget selection and the Essentials turn-on timeline.
**Owner:** Autumn Fowers (demo lead) · Dan Lang (account) · Sam Atieh (product)
**GTM Segment:** **Land-and-Expand: existing ByDesign client on Revolution Pro** (Wayroo free to reps and corporate). Also a **retention play**: flagged internally as a churn risk (`strategic-inputs.md` §8, internal only, never in outbound). International field, which Wayroo's US-only launch does not cover (see Blockers).
**Lead source:** existing client; opt-in early-access client in `outputs/11-email-sequences-early-access-2027.md` Sequence B

> **Source:** the Teams auto-transcript of the 2026-12-11 call, read in full. Team OS keeps the role-only summary and the transcript: `RS-Product-Team-OS/product-development/product/customers/accounts/superpatch/calls/` (`summaries/2026-12-11.md`, `transcripts/2026-12-11.md`). Timestamps below refer to that transcript. Teams transcribes Chandan as "Shannon" in places.

---

## Company Profile

| Attribute | Detail |
|-----------|--------|
| Website | superpatch.com (email domain) |
| Vertical | Wellness patches (the brand's product line; not discussed on a call) |
| Active rep count | **~80,000 distributors** (`strategic-inputs.md` §8, May 2026). On the call Chandan used "100,000 affiliates" as a hypothetical. Not re-confirmed |
| Geography | **International.** CS team in Canada; US and Canada cart on Shopify; Chandan asked about a US rep selling to Germany. **US share of the field unknown** |
| Company stage | Established; scaled field |
| Cash & Carry? | **Partly; share unknown.** Reps hold inventory and sell in person (trade shows) through "I Love My Customer"; corporate is *"discussing internally"* letting reps sell stock they don't hold (dropship) |

---

## Tech Stack

| Layer | Current Solution | Notes |
|-------|-----------------|-------|
| Back office / commission engine | **ByDesign Freedom** + **Revolution Pro** (all reps) | Commission figures update hourly; the field wants ≤30 min |
| Ecommerce / storefront | **Shopify** (US and Canada, since Feb 2026) | Not discussed on this call |
| Rep payment tool | Not stated. Autumn assumed Square, Venmo or PayPal; nobody confirmed | |
| Rep inventory tracking | **"I Love My Customer"**: a quick link inside the ByDesign back office | Decrements rep inventory, emails a 30-day-money-back receipt. *"200 years old"* in UX terms. Reps cannot sell stock they don't hold |
| Content / training app | **Rallyware** (2–3 years, SSO to the back office) | Training and marketing materials only, no purchasing. **They intend to keep it** |
| Field comms | Not ByDesign autoresponders (for marketing). **Not on Zip Lingo** | |
| Other | Treel.ai evaluation (`strategic-inputs.md`, May 2026) | Did not come up on this call |

**Competitive context:** Rallyware is the incumbent mobile app, and Chandan framed it as a partner to keep, not a vendor to replace: *"we don't want to say goodbye to RallyWare, but we want value also."* No Fluid, Hussle, Exigo or Square signal from the client. The battlecard expects exactly this: `outputs/12-battlecard-rallyware.md` says to coexist ("Rallyware coaches them; we equip them").

---

## Interactions Log

| Date | Type | Attendees | Summary |
|------|------|-----------|---------|
| Earlier in Q4 2026 (date not captured) | Product demo (first) | Autumn Fowers, Superpatch (Flor attended) | First Wayroo demo; not captured in either repo |
| December 11, 2026 | Product demo (second, ~70 min) | **RS:** Autumn Fowers (lead), Dan Lang; Sam Atieh invited, did not speak. **Superpatch:** Chandan Choubey (exec sponsor), Flor Verstraelen (L3 support/admin; left ~01:00), Catherine Santos (CS: orders, pricing, promos), Taylor Norvell (CS: payments, commissions) | Digital Twin in Superpatch branding: Essentials, then selling tools, then dropship. Chandan asked for the recording for his tech teams, named in-person checkout and dropship as stand-outs, and said dropship is under internal discussion. Reply due ~2026-12-16 |

---

## Confirmed Pains (from conversations)

| Pain Category | Severity (1–5) | Speaker (Role) | Verbatim Quote | New / Updated |
|---------------|---------------|----------------|----------------|---------------|
| App fragmentation / tool sprawl (dated in-person tool) | 4 | Chandan (exec sponsor) | *"It's 200 years old in terms of the expectations of the UX of the people who are using it."* (00:06:20) | New |
| Rep can't sell stock they don't hold | 4 | Chandan (exec sponsor) | *"The current system, you cannot sell what you don't have."* (00:08:16) + *"this is actually being discussed internally at the corporate, so this is important actually."* (00:56:33) | New |
| Customer data ownership (refund and fraud protection) | 5 | Chandan (exec sponsor) | *"In their minds, the customer is still buying from the company ... you don't want to spend 5000 bucks fighting a legal case for a $25 item ... I don't even know if that's the right customer."* (00:47:20) | New. Raised unprompted, with a dollar example |
| Commission data freshness (field panic) | 4 | Chandan (exec sponsor) | *"I see the order, but not the impact on my commission numbers ... that's where they tend to panic. Is there a system glitch?"* (00:17:50) | New. A field request he relayed |
| Field comms can't be targeted | 3 | Chandan (exec sponsor) | *"And that corporate push notification can be customized by geography and ranks."* (00:15:15) | New |
| Content operations at scale (storage, private video, country/language/legal) | 4 | Flor (L3 support/admin) | *"Is it in the right language? Is it only applicable legally for this country?"* (00:20:38); *"then it needs to be public, but we don't want it public."* (00:23:23) | New |
| Integration / stack compatibility (Rallyware coexistence) | 3 | Chandan (exec sponsor) | *"Is that assumption correct that we can have a button to go from one app to the other app?"* (01:07:41) | New |
| Rep adoption capacity (cash-and-carry tooling) | 4 (as an objection) | Chandan (exec sponsor) | *"Using it for learning developments, forwarding the flyer ... is grade 7 skill. Using it for inventory management ... is a university skill."* (01:01:22) | New |

---

## Features That Resonated

| Feature | Enthusiasm | Signal | Speaker (Role) |
|---------|------------|--------|----------------|
| Mobile POS (barcode scanner, in-person payments) | **High** | Named first at close, unprompted: *"the in-person transaction smoothness and the scanning ability ... that's one request we've been getting a lot of times."* Asked whether the scan flow generates the receipt at a trade show | Chandan |
| Dropship (corporate fulfills) | **High** | Named second at close; *"being discussed internally at the corporate"*; follow-ups on a no-volume order type and cross-border selling | Chandan; Catherine raised the corporate-inventory invoice that led to it |
| Inventory scan-in + rep bundles | Medium–High | *"So good."* on bundles; Catherine asked how past wholesale orders migrate | Chandan, Catherine |
| Customer data capture (required fields, record to corporate) | High (as a control) | Three people asked: Catherine (customers in the admin back office?), Flor (created in ByDesign with de-duplication?), Chandan (turn off guest checkout) | Chandan, Catherine, Flor |
| Free for RevPro clients | Medium | *"That was an interesting one."* Chandan then raised, unprompted, that corporate could charge reps a small monthly fee | Chandan |
| Dashboard widgets + SSO into Revolution | Neutral–positive | *"I think it looks good."* Freshness was the only question | Chandan |
| Notification center | Medium, with a gap | Accepted the pitch; first question was segmentation | Chandan |
| Media library | Medium, judged against Rallyware | Detailed admin questions; storage cost and targeting not answered | Flor |
| Invoices with expiry and reminders | Neutral | Chandan checked it is for remote buyers only; Dan's "send me an invoice from the booth" use case got a "Yeah" | Chandan |
| Rep personal website | **Negative (declined)** | Chose "no website" (competes with corporate) | Chandan |
| Consultant cost reimbursement (sales tax) | Neutral | Explained their model (tax at wholesale, exemption on request); no reaction to the feature | Chandan |

## How the pitch lines landed

| Pitch line (Autumn unless noted) | Reaction |
|----------------------------------|----------|
| Digital Twin branded with Superpatch colours and products | Chandan asked to record *"because this could open up more discussions ... a very big value add."* |
| "Essentials can be on in 2–3 weeks; selling tools take longer (underwriting)" | No pushback |
| "Notifications are the cheapest, most effective way to reach the field; emails aren't read, texts cost money" | Accepted; went straight to segmentation |
| "All-or-nothing today, segmentation is on our roadmap; Zip Lingo is the workaround" | Not on Zip Lingo. ⚠ The roadmap claim is unverified (not in the Team OS feature index, 2026-12-11) |
| "We're cheaper than Square and PayPal" on processing | No reaction. Chandan instead flagged a deferred *"strategic"* question on reps holding merchant accounts |
| "Thousands of reps using this today in the wild" (to the adoption doubt) | Accepted politely. **No number or named reference given**, though Paparazzi (~4K MAU, $31M) and Jordan Essentials (28% in the launch weekend, nameable) were available |
| "Our goal is to eventually move Revolution into an app" (to "what still needs the web back office?") | *"Absolutely. Makes sense."* No list was offered |
| "It's free" (RevPro) | *"That was an interesting one."* |
| On Rallyware: *"I don't know enough about Rallyware ... technically it's possible"* | Chandan answered his own question optimistically. **The coexistence pitch in `12-battlecard-rallyware.md` was not used** |
| "US only today; international hopefully Q2 next year, loose; Canada may come quicker" | Accepted, but a structural problem for this account. ⚠ The date conflicts with `my-gtm-context.md` §2 (US-only, international deferred, no date) |

### Sam's feedback on the pitch (2026-12-11)

🔴 **The demo went into features without first saying what Wayroo is for.** Autumn opened on the dashboard widgets. Before any feature she needed to give the value prop at a high level: **Wayroo is the Square of direct selling.** Reps use too many apps just to sell. They manage their own inventory, by hand in Square or in a spreadsheet. They check stock in the back office, record their own sales, and juggle between apps. Wayroo solves all of that in one app, connected to the back office.

**Why it mattered on this call:** the executive's three doubts all came late: *"grade 7 vs. university skill"*, *"too many apps?"*, and *"what will I still need the back office for?"* Each is answered by that opening. Without it, Wayroo read as one more app with a long feature list.

**Recorded in:** `outputs/12-sales-call-script-land-and-expand.md` §1b (talk-track) and `outputs/07-demo-script.md` (home-office demo). Second time Sam has used this line (LivePURE, 2026-11-19); now adopted.

---

## Blockers

| Blocker | Type | Owner | Status |
|---------|------|-------|--------|
| **Wayroo is US-only**; Superpatch's field is international (Canada at least), and they asked about cross-border dropship | Product | Sam Atieh (timeline); Dan Lang (field split) | Open |
| **Rallyware coexistence**: they keep Rallyware and want an SSO hop between apps | Technical / Competitive | Sam Atieh | Open |
| **Dropship not built** (PRD-approved, Team OS `feature-index/dropship.yaml`, read 2026-12-11), yet it is one of the two reasons they're interested | Product | Sam Atieh | Open |
| **Adoption doubt + app fatigue** at the exec level | Stakeholder | Autumn Fowers / Dan Lang | Open |
| **Reps as merchant of record**: Chandan's deferred "strategic" question | Commercial | Dan Lang | Open (not yet asked) |
| Media library storage cost at scale and content targeting | Product | Autumn Fowers (spec), Sam Atieh (gaps) | Open |
| Commission freshness (hourly → ≤30 min) | Technical (back office) | Dan Lang | In progress |

---

## Key Quotes (Verbatim)

> "Internally, we have heard some great things about this conversation." — Chandan Choubey, executive sponsor (00:03:39)

> "A couple of things that stood out is obviously the in-person transaction smoothness and the scanning ability of the QR codes, because that's one request we've been getting a lot of times. Second is the dropship seems fairly straightforward." — Chandan Choubey, executive sponsor (01:07:11)

> "If I ask this to affiliates, they will go, awesome, we need this. Fantastic. We started and nobody uses it because they just, and they call customer service." — Chandan Choubey, executive sponsor (01:01:22)

> "Am I being requested by the corporate to manage too many apps?" — Chandan Choubey, executive sponsor (01:06:34)

> "If I don't have any data about the customer other than the order number, I don't even know if that's the right customer." — Chandan Choubey, executive sponsor (00:47:42)

> "Is it in the right language? Is it only applicable legally for this country?" — Flor Verstraelen, L3 support/admin (00:20:38)

---

## GTM Implications

### Which ICP/segment does this account confirm or challenge?
**Partial match to Land-and-Expand (RevPro installed base).** The commercial shape fits: free to reps and corporate, and the DSO resale option was raised by the client unprompted, which matches `my-gtm-context.md` (DSO resale option, 2026-10-06). It **complicates the US-only scope**. §2 already says most ByDesign clients are international and the addressable slice is smaller than 55 clients implies. Superpatch is a large, engaged, at-risk installed-base account where that becomes concrete: a Canadian operation asking about cross-border sales. Add **"What share of your field is in the US?"** to qualification for every installed-base Wayroo demo.

### What does this tell us about positioning?
- **Customer data capture lands as refund and guarantee protection, not only "data ownership."** The DSO pays for refunds on rep sales it never earned. That is a sharper DSO-side line than current copy (`06-*` frame it as visibility or ownership).
- **The in-person sale is the opener** (third account after LivePURE and the R1 evidence at Color Street and Jordan Essentials). Here the incumbent is a ByDesign screen, so the line is "replace the I Love My Customer link with an app," not "replace Square."
- **Media library loses when judged against Rallyware.** Pitch it as the commerce-attributed share (rep ID appended to links), not as content management. Rallyware wins content.
- **Rallyware coexistence must be in the seller's hands.** The buyer asked for it, and the battlecard already has the answer.

### What does this tell us about the product?
Gaps raised (Team OS summary has the full list): push segmentation by rank and geography; content targeting by country, language and legal scope; storage cost and private video at scale; a Rallyware ↔ Wayroo SSO hop; ≤30-min commission freshness (last-sync timestamp + pull-to-refresh as mitigation); first-touch customer attribution in the sync; a no-volume dropship order type; cross-border selling and Canada. Dropship demand from a second account, plus a third account asking for the customer record to reach corporate.

### What does this tell us about the sales motion?
- **DMU:** one economic buyer (Chandan) with an ops/admin influencer (Flor) and two CS end users (Catherine, Taylor) who check that their reporting and volume models survive. The CS questions were answered well; the admin's scale questions were not.
- **Objections to prepare for installed-base accounts:** adoption skill (*"grade 7 vs university"*), app fatigue, and the rep-as-merchant liability. Answer the first with numbers (Paparazzi MAU and GMV, JE's 28% launch weekend), the second with the Rallyware coexistence pitch, and the third with the returns/refunds story and the dropship route (corporate is merchant of record).
- **Purpose before features (Sam, 2026-12-11):** open every installed-base demo with what Wayroo is for ("the Square of direct selling": one app instead of many, inventory not kept by hand, sales not recorded by hand), then show features as answers. This call skipped it.
- **Over-commitment risk:** two roadmap claims (international "Q2 next year", push segmentation "on our roadmap") were made live without a source. Same pattern as the improvised price ladder (Sciteria, LivePURE). Put a written roadmap-claims sheet in sellers' hands.
- **Forcing function:** none stated. The internal dropship discussion at Superpatch is the nearest thing; find its timing.

---

## Deal Status & Next Steps

| Action | Owner | Due |
|--------|-------|-----|
| Reply with next step after internal review | Chandan (Superpatch) | 2026-12-16 (stated) |
| Send the recording | Autumn Fowers | 2026-12-12 (proposed) |
| Media library spec, size limits, storage cost at scale | Autumn Fowers | 2026-12-16 (proposed) |
| Commission run time and frequency for Superpatch | Dan Lang | 2026-12-16 (proposed) |
| Field split: US vs Canada vs other | Dan Lang | 2026-12-16 (proposed) |
| Rallyware SSO-hop answer + coexistence pitch to Autumn | Sam Atieh | 2026-12-16 (proposed) |
| Verify international timeline, push segmentation, guest-checkout setting, receipt copy to rep | Sam Atieh | 2026-12-16 (proposed) |
| Follow-up call: widget selection, Essentials timeline; get the merchant-account question | Autumn Fowers | 2026-12-18 (proposed) |

---

## Anti-Patterns / Disqualifiers

- **Geography:** if most of the field is outside the US, Wayroo's selling tools have no answer before international ships. Essentials alone may still be worth turning on; confirm before promising selling tools.
- **Not a disqualifier, but watch:** an exec who doubts reps will use cash-and-carry tooling, and an incumbent app they intend to keep. Lead with Essentials and dropship, which don't depend on reps managing inventory.
