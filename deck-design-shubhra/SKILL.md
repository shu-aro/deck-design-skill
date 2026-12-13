---
name: deck-design-shubhra
description: Design system and slide-making judgment reverse-engineered from Shubhra Arora's Figma work (client decks, case-competition decks, proposals, brochures, SOP decks, LinkedIn carousels, A4 reports, PM assignment one-pagers). Load this whenever building a deck, one-pager, brochure, carousel, or consulting/PM document, so the output looks and reasons like his.
---

# Deck design: the Shubhra system

This is not a theme. It is a way of deciding what goes on a page.

Derived from sixteen Figma files: the Amex Campus Challenge product deck, two Infosys client decks, a ProdWars/IIT-Delhi case-competition deck, the BPCC Deck Proposals template and Outreach Brochure, a BPCC credentials deck, two orientation decks, the CaseQuesta 2026 event deck, an Actioneer PM assignment deck, two LinkedIn PM carousels (Rapido, Lovable), a 14-page A4 strategy report, a client invoice, and a set of stakeholder-interview guides.

---

## 0. The one rule everything else serves

**A page is an argument, not a container.** If you can't say what the page proves in one sentence, the page isn't ready — and that sentence goes *on* the page, not in the speaker notes.

Four consequences that show up in every file:

1. Every content page has a **title plus a one-line qualifier**. The title names the topic; the qualifier states the claim.
2. Every content page has an explicit **so-what** — a summary bar, a dashed strip, a centred closing line. The reader never has to infer.
3. Every content page carries **orientation furniture**. There is no such thing as a naked page.
4. **Bold and colour mark the load-bearing phrase inside a sentence** — not the whole sentence, and never nothing at all.

That fourth one is the most-copied and least-understood habit. He writes a full sentence, then bolds or colours only the three or four words that do the work: *"we help you break into **new segments, geographies, or verticals**"*; *"**Aware value-rejection outnumbered genuine unawareness by 28 cases to 3**"*; *"Build a **volunteer tracking system** and plan out a nationwide **Online Safety Hackathon**"*. The reader can skim the bolded spans alone and still get the argument.

---

## 1. Pick the register first

Eight systems, chosen by audience and never by mood. Commit to one; never blend two.

| # | Register | Use for | Display | Body | Ground | Structure | Accent |
|---|---|---|---|---|---|---|---|
| **A** | **Brand-band client deck** | Paid client work, case comps, competition submissions | Inter Bold / Manrope ExtraBold | Inter / Manrope | `#FFFFFF` | the **client's own brand colour** as a top band (`#016FD0` Amex, `#0C8CE9` comp) | second brand tone + `#16A34A` |
| **B** | **Corporate serif** | Formal client decks, boardroom | Georgia Bold, UPPERCASE | DM Sans + *Italic* | `#E9E9E9` | `#01375D` / `#183352` | `#005E9D` |
| **C** | **Proposal / outreach** | Brochures, credentials, sponsorship, events | Georgia Regular, **sentence case, centred** | Manrope | `#EEE9DF` cream *or* `#E9E9E9` + navy left panel | `#000000` or `#01375D` | `#FBBF81` / `#FFB162` apricot |
| **D** | **Process / SOP** | Playbooks, delivery handbooks | Poppins ExtraBold | SF Pro / Inter | `#E9E9E9` | `#01375D` | `#207AC6` |
| **E** | **Colour-rail** | Portfolio walkthroughs, orientation | Manrope ExtraBold | Manrope SemiBold | `#FFFFFF` | black rails | **one hue per client** — `#3D84C4` `#EE2C3C` `#60D67F` `#674AFC` |
| **F** | **Minimal green** | PM assignments, analytical one-pagers | Arial/Helvetica Bold | Arial/Helvetica | `#FFFFFF` | `#000000` hairlines | `#75C472` green, used surgically |
| **G** | **Social carousel** | LinkedIn deep dives | Koulen / condensed caps | Montserrat | sampled from the subject's brand | subject brand dark | subject brand bright |
| **H** | **Report / memo** | A4 strategy docs, invoices | DM Sans Bold | DM Sans / Manrope | `#FFFFFF` | `#1A3D71` band | semantic pastels (§6) |

Notes that matter:

- **A is the strongest work in the corpus.** Taking the *client's* brand colour as your band, then running very dense, very rigorous content underneath it, is what makes the Amex deck read as a real consulting artifact rather than a student submission.
- **C is the money-maker** — it's the register used to actually win business. Cream ground, apricot accent, centred serif titles in sentence case (not caps — that's B).
- **F is the one a PM will reach for most.** White, Arial, hairline-outlined cards, and green spent on maybe six words per page.
- **E is the most inventive.** See §7.

---

## 2. Canvas and grid

| Artifact | Size | Notes |
|---|---|---|
| Deck | 1920 × 1080 | Margins 40–60 px; content 60–1860 |
| Assignment one-pager | 1440 × 810 | Tighter, denser, footer-anchored |
| LinkedIn carousel | 800 × 1000 | Footer strip locked at y≈895 |
| Report / brochure / invoice | 595 × 842 (A4) | Full-bleed header band, 87 px tall |
| Working diagram | 1093 × 712 | Vertical rule at ~57% splits work from objectives |

Content sits on **3, 4, 5, or 6 equal columns** — never a ragged count. A stray item that breaks the rhythm gets pushed past a vertical rule and treated as an aside.

---

## 3. The header lockup

```
┌──────────────────────────────────────────────────────┐
│ ▌ TITLE                                    [client]  │  ← 40–65px
│   one-line qualifier that states the claim           │  ← 24–28px
│   ────────────────────────                           │  ← rule, accent
```

**Per register:**

- **A** — a filled band in the client's brand colour across the top ~110 px. White title, white qualifier beneath it, client logo top-right. No rule needed; the band *is* the rule.
- **B** — navy vertical pipe left of an uppercase Georgia Bold title, client logo top-right, own logo bottom-right.
- **C** — Georgia Regular, **sentence case, centred** at the top of the frame. Often with no qualifier at all, because the body carries it.
- **D** — Poppins ExtraBold title, light qualifier, accent rule, stage nav at the foot.
- **F** — a tiny uppercase eyebrow (`TASK 01`), then the title, then a one-line brief in small grey. Three lines, tight leading, no rule.

**The rule under the qualifier is exactly as wide as the qualifier text.** Not full-bleed, not the title's width. Vary the sentence, the rule varies with it. This is the single most identifiable tic in the corpus.

**Title voice:**
- Registers B, C, D, H → **topic titles**: `Preventing Duplication`, `Our Working Principle`, `Retention`.
- Registers A, F → **full-sentence claims**: `The Term Insurance Market in India is on the verge of a major shift`; `Data exists; access doesn't`. The qualifier then carries the *because*.
- Never a section name alone (`Analysis`, `Overview`). If that's the best title available, the page has no argument yet.

---

## 4. Primitives, grouped by the job they do

Pick by what the content *is*, not by what looks good.

### 4a. Sequence

**Node chain** — filled navy circles in a row (Ø ≈ 265 px on 1920), accent line joining them at the midpoint, a short stub dropping from each to an **outlined** card. Solid circle = the step; outlined card = the explanation. Never fill both. Three or four nodes.

**Pinned milestone timeline** *(register C)* — a horizontal black rule with accent dots on it; from each dot a small downward triangle pins into a rounded apricot card holding `01` over a two-line label. Five fit comfortably. Use when the steps have names and no detail.

**Numbered stage rail** *(register A)* — circled numbers on a horizontal rule, each dropping into an outlined card of running text. **Outline the problem stage in red** while the rest stay brand-blue: the diagram diagnoses as well as describes. The best single device in the Amex deck.

**Ghost numeral columns** — four columns each opening with an oversized numeral (`01`–`04`, ~55–65 px, cropped at the baseline by the label sitting over it), then the step name in accent, then grey body. The numerals read as structure, not content.

### 4b. Comparison

**Header block + body card** — filled navy block above, outlined card below, 2–4 across. For *alternatives*, not steps. Thin vertical dividers when the options are mutually exclusive.

**Case-study matrix** *(register C — steal this one)* — leftmost column is a rail of client logos; then three columns headed `Requirement · Our Contribution · Impact`, each cell a rounded apricot card, thin connector lines running between cells across the row. One row per client. It turns a portfolio into an argument about capability.

**Brand-tinted client rows** *(register C)* — each project row takes the *client's own* brand colour: logo left on a lighter panel, bolded lead-in and bullets right in the brand's darker tone. Origin Medical blue, Visit purple, Belgian Waffle yellow. Instantly legible, zero legend required.

**Chevron ribbon** *(register A)* — five arrow blocks across the top shifting colour along the sequence, each heading a column of tinted cards whose text leads with a bolded noun phrase. The money slide; spend it once.

### 4c. Quantity

**Stat tile** — number at 2–3× the label size, label directly beneath in regular weight. Four in a 2×2 or a row.

**Circle stat badge** *(register C)* — apricot filled circle with the number in large white inside, black bold label beneath the circle. Warmer than a tile; use on credentials and about-us pages.

**Inline bar chart** *(registers A, F)* — horizontal bars with the value printed **inside** the bar, category labels left, and an italic grey source note underneath (*"Data as % of 450 Platinum charge user threads analysed"*). The source note is not optional; it's what makes the chart evidence.

**Outlined-pill ranking** *(register F)* — horizontal pills, all hairline-outlined, **only the winner filled** in the accent, percentages to the right of each. Cheapest possible ranking chart and it encodes the answer in the fill.

**Data table** *(register A)* — real bordered table, header row, one idea per column (`Behaviour Metric · Business Outcome · Ladders To`). Use it when the content genuinely is tabular; don't dress a table up as cards.

**Never leave a number inside a sentence when it could be a tile, a badge, or a bar.**

### 4d. Relationship

**Overlapping circle cluster** *(register B/C)* — six circles staggered across two rows, deliberately overlapping, each a different step down a navy→teal ramp, italic white labels inside. Arrows run out from individual circles to tinted description cards above and below. Use for a service suite or capability map where the pieces genuinely bleed into each other.

### 4e. Attribute

**Label-row grid** — the workhorse. Left cell short, bold, structural; right cell longer, italic or regular, explanatory. Full-width rows stacked. In the A4 report every initiative uses the *same four rows* — **Timeline / Owners / Milestones / Success Metrics** — so the reader learns the shape once and afterwards reads only the deltas. Fix a row schema per document and never vary it.

**Three-card triad** *(register E)* — `They asked · What we did · Impact`, three outlined cards, tiny regular label at the card's top-left, then large bold body with the load-bearing phrases in the client's brand colour, then a single accent-coloured line beneath: `4 first year students · 6 weeks`. The cleanest case-study unit in the corpus.

### 4f. Argument

**The Root** *(register A)* — a filled brand-colour box with centred white text naming the *single* root cause behind everything above it. Deploy once per deck, on the diagnosis slide.

**Honest Finding** *(register A)* — a labelled outlined box that states the strongest argument **against** your own recommendation, with the numbers. `The Vulnerability: … The Reality: … Downside Levers: …`. This is the most senior move in the whole corpus. Include it whenever recommending anything with real money attached.

**Oversized answer** *(register F)* — when the page exists to answer one question, set the answer enormous in the accent colour (`MediBuddy` at 141 px in green) with the reasoning in small text beneath, and a *sensitivity check* line in grey below that.

---

## 5. The so-what device

Every content page closes its own loop. Match it to the register:

| Register | Device |
|---|---|
| A | Full-width brand-colour bar at the bottom, centred white text, 2–3 lines. Or the dashed strip: `Strategic Takeaway: Sell advice today, insurance tomorrow` |
| B | A plain sentence at the bottom set **bold** while the line above it is regular. The weight contrast *is* the emphasis |
| C | A single centred sentence at the foot: *"You focus on decisions. We take care of everything else."* |
| D | The stage nav itself, lit at the current stage |
| E | One accent-coloured line beneath the cards: `6 first year students · 15 weeks` |
| F | A bold anchoring line plus a small grey provenance note: *"Presented live to the Actioneer team. Revised for ICP defense and a single CTA."* |
| G | Dark bar, asterisk glyph, one or two bold white lines |

Write these as claims with a verb. *Simplicity isn't design, it's conversion.* Not *Key takeaways*.

---

## 6. Colour

**Structure palette**
```
Navy        #01375D   primary structure       Navy alt  #183352 · #1A3D71 · #294269
Accent      #207AC6   connectors, active      Accent alt #0560C7 · #0C8CE9 · #005E9D
Ground      #E9E9E9   warm grey deck canvas
Cream       #EEE9DF   proposal/outreach ground
Apricot     #FBBF81 · #FFB162   proposal accent
Green       #75C472   minimal-register accent   ·   #16A34A  positive in brand-band
Ink         #000000 · #1E1E1E · #111213        Muted  #6C6C6C · #343434
```

**Client-colour rails** *(register E)* — `#3D84C4` blue · `#EE2C3C` red · `#60D67F` green · `#674AFC` purple. One per client, used for that client's rail *and* for the emphasis spans inside their body copy.

**Semantic pastels** *(A4 report only, used literally)*
```
#81C6EE phase   #E76969 / #EE8181 problem   #98AD79 / #ACD07E fix
#79AD9E timeline   #C9ACF1 owners   #EECB81 milestones   #F375A9 accent
```

Rules:
- **The ground is chosen per register, not by default.** `#E9E9E9` for the navy/serif registers (B, D), cream for C, **white for A, E, and F**. Do not apply "never white" globally — white is deliberate in the brand-band, colour-rail, and minimal registers, and it's what lets the client's brand colour do the work.
- **Two colours carry meaning per page.** Everything else is grey.
- The accent is spent on *one* thing per page — the active stage, the connector, the winning bar, the one number that matters. If two things are accented, neither is.
- In registers A, E, and G the accent is **borrowed from the subject**: the client's brand, the competition's brand, the company being analysed. Sample it; don't approximate it.
- Red is reserved for **diagnosis** — the broken stage in a rail, the problem column in the report. Never decorative.

---

## 7. Orientation furniture

One per deck, on every content page.

- **Colour-rail spine** *(register E — the most inventive device in the corpus)*: each project gets a hue. As the deck advances, finished clients' rails stack up along the **left** edge and upcoming ones wait along the **right**, each rail capped with that client's logo in a small box at the bottom. Progress becomes a bar chart made of clients. Steal this for any portfolio walkthrough.
- **Stage nav** *(D)*: a footer rule carrying the value chain — `Outreach · Enrollment · Skilling · Placement · Post-Placement` — current stage accent-coloured, underlined, prefixed with a link glyph. When a page spans two stages, **both** light up.
- **Page tab** *(A)*: rounded accent tab bottom-right with a zero-padded number, above a hairline rule. Appendix pages add a small `APPENDIX` label beside it.
- **Left title panel** *(B/C)*: full-height navy panel 330–505 px wide. Georgia Regular in white, centred, stacked over 2–3 short lines (`Roadmap / to / Results`, `Flagship / Projects`) for client-facing work; bold sans left-aligned for internal.
- **Rule-flanked centre heading**: a short heading centred with horizontal rules running out left and right, stopping short of the text. Sections a dense page without adding a box.
- **Footer line** *(F)*: author · ID on the left, client · `02 / 07` on the right, both small and grey.

**Co-branding**: client logo top, own logo bottom-right, on every page. Covers use a split — client mark and own mark stacked with a literal `X` between them on the light half, title on the navy half. Closing slides mirror it: contacts on the light half, the tagline set large in Georgia on the navy half.

---

## 8. Shape language

```
Corner radius   20  cards and filled blocks (deck default)
                15  event register        10  chips and small tiles
                 0  A4 report and register F — squared, hairline stroke
Stroke weight    3  connectors, standard card outline
                 5  emphasis, event register
                 2  fine rules, dividers        1  hairline cards (A, F)
```

- Outlined cards have **transparent fill** — the ground shows through. Don't fill them white on a grey ground.
- Icons are single-weight line pictograms, ~90–110 px on 1920, one per card, inside the filled block rather than floating.
- Photographs: real people in **circular crops**, often **overhanging the top edge** of the card they belong to, with the three cards in a row set at *staggered* vertical offsets so they don't share a baseline. Contact pages mirror alignment — first person photo-left/text-right, second person text-left/photo-right.
- Photographic backgrounds bleed off the left edge with content on the right (never behind the text).
- Shadows: carousel register only, as a stacked ramp (offsets 0/2/7/17/31/48) plus a hard offset edge on stat tiles. Nowhere else.

---

## 9. Type scale

**1920 × 1080** — title 40–65 · section 30–36 · card header 28–30 · body 20–28 · footer 24
**1440 × 810** *(register F)* — title 32–38 · eyebrow 10–13 caps · claim line 17–19 · body 14–15 · the oversized answer 141
**800 × 1000 carousel** — cover 122–128 · card title 48–64 · stat 48 · body 20–24
**A4** — page title 40 · section 25 · body 15 · micro 8–10

Rules that outrank the numbers:
- **Three type sizes per page, maximum.** Density comes from tighter columns, never more sizes.
- Sub-detail under a heading goes **italic** in register B, **light grey** elsewhere. Never smaller *and* lighter *and* italic at once.
- Card body is **centred** when the card is a peer in a row, **left-aligned** when it's a full-width block. He is consistent about this and it's why the grids read as tidy.
- Bold marks the load-bearing phrase *inside* a sentence (§0), and also the noun phrase that opens a card (`The Persona`, `The Problem :`, `Expected Outcome`). Both are correct; a fully-bold paragraph is not.
- Micro-labels (`01 LANDSCAPE`, `STEP 1`, `TASK 03`) are uppercase, 10–13 px, tracked, and always regular weight — never bold.

---

## 10. Content skeletons

**Brand-band client deck (A)**
`Cover: competition/client name + solution title + one-line thesis + team → User journey with the gap → Personas with real spend data → The concept → The mechanics → Success metrics, economics & governance → Honest Finding → Appendix with wireframes`

The Amex deck's cover is worth copying exactly: competition name in brand blue, then the solution name in black bold with a one-line thesis beneath it (*"Exclusivity belongs to the account. Utility belongs to the family."*), then the team with full emails, client logo bottom-left, and a large brand-line graphic bleeding off the right edge.

**Proposal / outreach (C)**
`Gradient cover: logo + tagline only → About the institution + circle stat badges + photo bleeding off the left → Our Working Principle (motto chain + ghost numerals) → What Our Process Looks Like (pinned timeline + "Where you come in") → Capstone Projects matrix → Flagship Projects in client colours → Solutions Suite circle cluster → Our Alumni → Our Team → Contact + testimonials → Closing split with the tagline`

Two structural moves to keep: the process page shows **the client's own role** in a second row (`Set Direction · Enable Progress · Decide & Champion`), and the contact page pairs each named contact with a **testimonial card** carrying the client's logo and the speaker's title.

**Corporate serif (B)**
`Cover: client X us → Problem → Understanding the gaps → What we read → Practices/options → Recommendation → Project timeline (Gantt) → Thank you`

*What we read* is worth copying wholesale: three columns — Industry Reports / Case Studies / Research Hub — each a stack of **bold source name** plus *"italic verbatim quote"*, separated by vertical rules, with a QR to the annotated bibliography under the third. Desk research as evidence, not as a reading list.

**Colour-rail portfolio (E)**
`Cover: logo + one-line positioning on the left, client logo grid on black to the right → one page per client, each: Project Brief header, They asked / What we did / Impact triad, team-and-duration line → close on the same logo grid`

**PM assignment one-pager (F)**
`Eyebrow + title + brief → six numbered cards in a 3×2 grid, arrows between them, each with a micro-label, a bold claim line carrying one green phrase, and three lines of reasoning → a bold anchoring line → a small provenance note → footer`

**LinkedIn carousel (G)**
`Cover → "Why X deserves a PM's attention" + 4 stat tiles + takeaway bar → N lesson slides → three big takeaways → Found it useful?`

Each lesson slide: `The Problem :` / `X's Solution :` / `The Impact :`, bold coloured lead-ins, image between the first and second, takeaway bar at the foot. **The impact line always contains a number.**

**A4 strategy report (H)**
Navy band title, running body, then per initiative the same four rows: Timeline / Owners / Milestones / Success Metrics. Problems get three colour-coded columns: Phase (blue) → Problems (red) → Changes (green).

**Stakeholder interview guide**
Primary questions down the left joined by `↓`, probes to the right joined by `→` in a second colour, and an `Objectives` list past a vertical rule. Use for any discovery script.

---

## 11. Rejection list

- Bulleted lists as a page's main body. Lists become label-row grids, node chains, triads, or cards.
- A number left inside a sentence when it deserved a tile, badge, or bar.
- A chart without a source note.
- More than two hues carrying meaning on one page.
- Drop shadows outside the carousel register.
- Decorative gradients behind content. Gradients appear on covers, closers, and full-bleed dividers only — never under text you have to read.
- A title that names a section instead of making a point.
- Stock photography. Images are product screenshots, wireframes in phone mockups, real event photos, real team portraits, or brand logos — always evidence, never mood.
- Mixed corner radii on the same page.
- Numbered markers on content that isn't a sequence.
- Approximating a client's brand colour instead of sampling it.
- Recommending something expensive without an Honest Finding.

---

## 12. Pre-flight checklist

- [ ] Register picked, and only one.
- [ ] Title states the topic (or the claim); the qualifier below states the claim (or the because).
- [ ] The accent rule under the qualifier matches the qualifier's width.
- [ ] The page's so-what is written on the page, with a verb.
- [ ] Bold/colour marks the load-bearing phrase inside sentences — not whole sentences, not nothing.
- [ ] Orientation furniture present and correct for this register.
- [ ] Columns count 3–6, equal widths.
- [ ] Solid blocks are labels; outlined blocks are detail. Never both solid.
- [ ] Exactly one thing on the page is accent-coloured.
- [ ] Three type sizes or fewer.
- [ ] Every number that carries weight is a tile, badge, or bar.
- [ ] Every chart has a source note.
- [ ] Client colour sampled, not guessed.
- [ ] Client logo top, own logo bottom-right.
