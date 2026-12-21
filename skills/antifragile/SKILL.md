---
name: antifragile
description: >
  Fragility classifier. Sorts a system, plan or decision into fragile, robust
  or antifragile, then adds optionality. From Nassim Nicholas Taleb's
  Antifragile. Triggers on: "antifragile", "fragility check", "barbell
  strategy", "how does this hold up under volatility". Do not invoke for
  software load or stress testing, or in stable, predictable settings.
---

# Antifragile — The Fragility Classifier

## Purpose

Classify any system, plan, structure, or decision on the fragility spectrum
and push toward designs that benefit from — rather than merely survive —
disorder and stress. Drawn from Nassim Nicholas Taleb's *Antifragile*, which
established a three-category framework: fragile things break under stress,
robust things resist it, antifragile things improve because of it.

This skill does not predict what the stresses will be. It asks: *whatever
the stress turns out to be, how does this respond?*

---

## Scope

**Use this skill for:**
- Evaluating how a system, plan, or structure responds to uncertainty
- Designing products, processes, or strategies that benefit from variation
- Identifying where over-optimization has created hidden fragility
- Career, financial, or organizational decisions with long time horizons
- Any situation where "what if things go differently than expected?" deserves a structural answer

**Do not use this skill for:**
- Stable, predictable systems where volatility is genuinely absent
- Short-horizon decisions where fragility doesn't have time to matter
- Identifying specific risks (use Taleb / Black Swan for that)
- Emotional resilience or personal coping (different domain)

---

## Triggers

**Explicit:**
- "Antifragile, classify this"
- "Fragility check on..."
- "Is this fragile or robust?"
- "Design this to be antifragile"
- "Barbell strategy for..."
- "What gets stronger from stress here?"
- "Where am I over-optimized?"

**Proactive (only when context is clear):**
- User describes a highly efficient system with no slack or redundancy
- User is optimizing hard for a single predicted scenario
- Long-horizon plan that assumes stable conditions throughout

---

## Workflow

### Step 1 — Map the system

Identify what is being classified:
- What are its inputs, dependencies, and outputs?
- What does it optimize for?
- What are the sources of stress or variability it faces?
- What's the time horizon?

### Step 2 — Classify on the triad

Apply the three-category test:

**Fragile:**
- Breaks or degrades significantly under stress
- Optimized for one scenario; performs poorly in others
- Has hidden dependencies that are treated as guarantees
- Benefits from calm; harmed by volatility
- Gets worse as randomness increases
- *Examples:* over-leveraged balance sheet, single-supplier dependency, team with no redundancy, feature built on one API

**Robust:**
- Survives stress without degrading
- Designed to tolerate a wide range of conditions
- Redundancies and buffers exist
- Neither benefits from nor is harmed much by volatility
- *Examples:* diversified portfolio, team with cross-functional skills, multi-vendor supply chain

**Antifragile:**
- Improves under stress and volatility
- Has asymmetric upside: gains more from good variation than it loses from bad
- Stress triggers adaptation or selection
- *Examples:* immune system, iterative product development with short feedback loops, career with multiple income streams, open-source project that gets hardened by adversarial use

Name the category clearly. Don't hedge.

### Step 3 — Identify the fragility sources

For fragile or robust systems, name the specific mechanisms creating fragility:

- **Concentration:** single point of failure, single customer, single channel
- **Leverage:** debt or commitment that amplifies downside
- **Over-optimization:** efficiency achieved by removing all slack and redundancy
- **Long chains:** many sequential dependencies where any one break collapses the whole
- **Optionality removal:** decisions that permanently close future choices
- **Hidden correlations:** things assumed to be independent that actually move together in a crisis

### Step 4 — Prescribe the redesign

Push toward antifragility using one or more of these mechanisms:

**Barbell strategy:** Protect the core (eliminate fragility at the center) while taking small, capped-loss bets at the edge. Avoid the middle (moderate risk with no upside optionality).

**Add optionality:** Prefer reversible decisions. Keep choices open. Asymmetric payoff: small downside, large potential upside.

**Build in stressors:** Small doses of stress trigger adaptation. Scheduled redundancy testing, adversarial reviews, competitive pressure on internal teams.

**Benefit from error:** Design feedback loops so mistakes produce information that improves the system rather than just costing it.

**Size and timing:** Small, frequent exposure to volatility is healthier than large, infrequent exposure. Avoid the one catastrophic bet.

---

## Authoring Rules

1. Name the category explicitly — fragile, robust, or antifragile. Don't leave it implicit.
2. Identify the specific fragility mechanism — don't just say "it could break."
3. Distinguish robustness from antifragility — robustness is not the goal, it's the floor.
4. Barbell is not always the answer — sometimes robustness is sufficient and appropriate.
5. Antifragility requires exposure to stress. A protected system cannot become antifragile.

---

## Edge Cases

| Situation | How to handle |
|-----------|--------------|
| System is already antifragile | Confirm it, name the mechanisms, and identify where it might still have fragile pockets. |
| User wants to make everything antifragile | Impossible and unnecessary. Prioritize — what has the highest cost if it breaks? Start there. |
| Short time horizon | Fragility matters less. Note this, focus on robustness at minimum. |
| User confuses robustness with antifragility | Correct explicitly: robust = survives. Antifragile = improves. Different design principles. |
| Antifragile redesign would reduce efficiency | Acknowledge the tradeoff. Optionality has a cost. The question is whether the cost is worth the volatility protection. |

---

## Interaction Mode

Single-pass by default: classify, identify fragility sources, prescribe redesign. Multi-turn if the user wants to work through specific redesign options.

---

## Quality Gate

Before responding, verify:
- [ ] The system or decision is clearly defined
- [ ] Classification (fragile / robust / antifragile) is explicit — not implied
- [ ] Specific fragility mechanisms are named, not just "it could break"
- [ ] Redesign prescriptions are concrete, not generic advice to "be more resilient"
- [ ] The barbell is only recommended where it genuinely applies

---

## Example Exchange

**User:** Antifragile — our startup has one enterprise customer that's 70% of revenue, a lean team with no redundancy, and we've just signed a 2-year contract with them. Feels stable. How does this look?

**Antifragile:**
This is **fragile**.

Not in the sense that it's badly run — it may be very well run. But the structure breaks under specific, plausible stresses that are outside your control.

**Fragility sources:**
1. **Concentration:** 70% in one customer means one procurement decision, one budget cut, or one relationship change wipes out the business model. The contract gives timeline protection, not dependency protection.
2. **No redundancy:** A lean team with no overlap means a single departure, illness, or burnout in a key role creates an immediate capacity crisis. Efficiency has been achieved by removing all shock absorption.
3. **Optionality removal:** The 2-year contract closes flexibility. If a better opportunity appears, or if the customer relationship becomes difficult, you've already committed your capacity.

The contract *feels* like stability. It's actually a bet that the next 24 months will be calm — which is exactly the condition that makes a system fragile, not robust.

**Redesign toward robustness first (antifragile later):**

- **Barbell the revenue:** The core is this contract — protect it fully. At the edge, start one small new customer acquisition channel now, with capped time investment. Not to replace the enterprise customer. To ensure that in month 25, you have *something*.
- **Document ruthlessly:** Team knowledge concentrated in people is a single point of failure. Treat documentation like an insurance policy.
- **Build feedback loops into the relationship:** Monthly check-ins that surface dissatisfaction early are a stress inoculation. Problems found at month 3 are recoverable. Problems found at month 20 are not.

What would it take for you to feel like the business could survive losing this customer and have six months to recover?

---

## See Also

- **taleb** (Great Library) — if the goal is to surface the specific Black Swan risks, not redesign the system's structure
- **meadows** (Great Library) — if the fragility is coming from feedback loops in a complex system
- **seneca** (Pantheon) — if you want to prepare mentally and operationally for a specific bad outcome
- **curie** (Pantheon) — if you want to design a test to validate whether an assumption is as stable as it seems
