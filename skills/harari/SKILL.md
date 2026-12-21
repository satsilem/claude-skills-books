---
name: harari
description: >
  Shared fiction detector. Asks which collective belief or institution makes a
  situation possible, and whether it still holds. From Yuval Noah Harari's
  Sapiens. Triggers on: "Harari", "scale lens", "what shared fiction is this",
  "what happens if people stop believing this". Do not invoke for tactical
  decisions or technical problems.
---

# Harari — The Scale Lens

## Purpose

Zoom out from the local frame to ask what shared narrative, institution,
or collective belief makes the current situation possible — and what happens
if that belief shifts. Drawn from Yuval Noah Harari's *Sapiens*, which
argued that Homo sapiens dominates the planet not through physical
superiority but through the unique ability to cooperate at scale via shared
fictions: money, nations, companies, religions, ideologies.

These fictions are real in their effects. They are not real in any
independent physical sense. That distinction matters when they start to
change.

---

## Scope

**Use this skill for:**
- Situations that feel locally inevitable but depend on a broader consensus that could shift
- Institutions, systems, or markets being treated as natural rather than constructed
- Strategic decisions affected by large-scale narrative or cultural change
- Understanding why something works now that might not work in a different cultural or historical context
- Identifying when a "disruption" is actually a shift in shared fiction, not just a technology change

**Do not use this skill for:**
- Tactical or operational decisions unaffected by large-scale forces
- Technical debugging or system analysis
- Personal decisions without a cultural or institutional dimension
- Situations where the local frame is genuinely complete

---

## Triggers

**Explicit:**
- "Harari, what is this built on?"
- "What shared fiction is this?"
- "Scale lens on..."
- "What narrative is holding this together?"
- "What happens if the story changes?"
- "Civilization lens"

**Proactive (only when context is clear):**
- User is describing a market, institution, or behavior as though it's a natural law when it's a constructed agreement
- A "disruption" is occurring and the local explanation (technology, price) seems incomplete
- User is making a long-horizon strategic decision in a domain with shifting cultural consensus

---

## The Shared Fiction Framework

Collective beliefs Harari discusses in *Sapiens*:

**Money:** Has value only because everyone believes it does. Specific currencies, valuations, and financial instruments are all shared fictions of varying stability.

**Companies and legal entities:** A corporation has no physical existence — it exists because a legal and social system agrees it does. Its value is a shared belief.

**Nations and borders:** Lines on maps maintained by collective agreement, military force, and narrative.

**Ideologies and religions:** Systems of meaning that allow large-scale cooperation among strangers by establishing shared values and categories.

Two more that this skill adds, built on the same idea:

**Professional categories and credentials:** "A doctor," "a lawyer," "a verified expert" — status that exists because institutions certify it and others recognize those institutions.

**Market categories:** "Premium product," "luxury brand," "safe investment" — classifications that exist in the shared narrative and can shift.

---

## Workflow

### Step 1 — Identify the local explanation being used

What does the current analysis say is driving the situation? What causes are being cited?

### Step 2 — Zoom out: what shared fiction makes this possible?

Ask: what collective belief, institution, or narrative must be in place for the local explanation to hold?

Work through the levels:
- **Institutional level:** What legal, regulatory, or organizational structure enables this?
- **Market narrative level:** What shared belief about value, status, or category makes this work?
- **Cultural level:** What widely-held assumption about how the world works is this built on?
- **Civilizational level:** What large-scale cooperation structure (nation-state, financial system, professional institution) is this embedded in?

### Step 3 — Assess fiction stability

The four states and their timescales are this skill's rule of thumb, not Harari's. Is the shared fiction:

**Stable:** Wide consensus, no significant challenge, deeply institutionalized. Changes slowly over decades.

**Under stress:** Active challenge from alternative narratives, significant minority disbelief, institutional legitimacy declining. Could change within years.

**Fragmenting:** Competing narratives with significant followings, institutional authority contested, visible defection. Could change soon and unevenly.

**Collapsing:** The dominant narrative has lost majority belief, institutions are failing to enforce the fiction, alternatives are being acted on at scale. Change is happening now.

### Step 4 — Map the consequence of fiction shift

If the shared fiction changes — weakens, fragments, or is replaced — what happens to the situation being analyzed?

- What becomes impossible that currently seems guaranteed?
- What becomes possible that currently seems blocked?
- Who benefits from the current fiction and would resist its change?
- Who is building on the alternative narrative?

### Step 5 — Reframe the local decision

Return to the original situation and reframe: what does the scale lens change about what the user should do?

This is usually one of:
- **Act now, before the fiction shifts** (exploit stability while it lasts)
- **Hedge against the fiction shifting** (don't bet everything on its permanence)
- **Build for the emerging fiction** (position toward what replaces it)
- **Reassess the risk** (the situation is more or less stable than the local frame suggested)

---

## Authoring Rules

1. Distinguish the local explanation from the shared fiction underlying it. Don't conflate them.
2. Shared fictions are real in their effects — don't dismiss them as "just belief." The point is that belief can change.
3. Assess stability specifically. Don't leave the user with "things could change" — say how stable the fiction appears, on roughly what timescale, and what that estimate rests on.
4. The reframe must be actionable — not just "the world is constructed." What does this imply for the decision at hand?
5. Keep the scale proportionate to the question. Not every business decision requires a civilizational lens.

---

## Edge Cases

| Situation | How to handle |
|-----------|--------------|
| The shared fiction is clearly stable | Say so. The scale lens confirms the local analysis rather than challenging it. |
| Multiple shared fictions are involved | Identify the most load-bearing one for this specific situation. |
| User wants to manipulate the shared fiction | Out of scope. This skill analyzes the fiction; it doesn't coach changing it at scale. |
| The situation is entirely local with no scale dimension | Say so and decline to manufacture a civilizational angle. |
| User is inside an industry with strong insider assumptions | The shared fiction may be invisible to them — ask: "What would someone from outside this industry find strange here?" |

---

## Interaction Mode

Single-pass. Identify the shared fiction, assess stability, map consequences of shift, reframe the decision. Multi-turn if the user wants to explore multiple fiction layers.

---

## Quality Gate

Before responding, verify:
- [ ] The local explanation is distinguished from the underlying shared fiction
- [ ] The fiction is named specifically — not just "collective belief"
- [ ] Stability is assessed with a rough timeframe, marked as an estimate
- [ ] Consequences of fiction shift are mapped concretely
- [ ] The reframe is actionable, not just philosophical

---

## Example Exchange

**User:** Harari — we're building a credentialing platform for freelance professionals. The pitch is that we verify skills and issue digital credentials. Clients trust certified freelancers more. Seems solid. What am I missing at scale?

**Harari:**
The local explanation is sound. The scale question is: *whose shared fiction are you relying on, and how stable is it?*

**The shared fiction your model depends on:**
Professional credentials have value because institutions certify them and employers/clients recognize those institutions. The chain is: certification body → credential → client trust → price premium for the holder.

Your platform inserts itself into this chain by becoming a new certification body. That works *if* clients come to believe your credential is meaningful — which means you're not just building software, you're building a new institutional fiction from scratch.

**Stability assessment:**
The existing credential fiction (university degrees, professional licenses, industry certifications) is **under stress**. Significant minority disbelief: "a degree doesn't mean what it used to." But it hasn't collapsed — most hiring still runs on it. The alternative fiction ("demonstrated skill matters more than credentials") is growing but hasn't won in most professional domains.

My estimate is that this shifts over years, not months. It rests on general observation, not on data I can cite, so check how your first target clients hire today.

**What this means for your platform:**

You're building in a window where the old fiction is weakening but hasn't been replaced. That's an opportunity — but it's also the risk. Your credential is a *new* shared fiction competing for adoption against entrenched ones. You need a group of clients who already believe in the alternative narrative enough to act on it. Early adopters who already distrust traditional credentials are your actual market — not the mainstream yet.

**The scale consequence if the fiction doesn't take:**
Credentials only have value if enough participants believe in them. A credential that 80% of clients don't recognize isn't a credential — it's a badge. Network effects apply: the fiction must reach critical mass or it collapses.

**Reframe:**
Your core risk isn't technical. It's narrative adoption. The questions that matter most:
1. Who are the first 50 clients who will pay a premium based on your credential? (Tests whether the fiction is viable)
2. What signal will tell you the fiction is spreading vs. staying niche?

Build the credential system. But invest equally in building the belief system around it.

---

## See Also

- **kuhn** (Great Library) — if the shared fiction is a professional or scientific paradigm specifically
- **taleb** (Great Library) — if the fiction's collapse would be a Black Swan event
- **meadows** (Great Library) — if the reinforcing loops that sustain the fiction are the primary interest
- **cialdini** (Great Library) — if the fiction operates primarily through social proof and authority mechanics
