# Prompt Engineering Methodology

## Project

**AI Haldi Jewellery — 10-Second Cinematic Instagram Reel**

This document explains the **prompt-engineering methodology** used to develop the video without publishing the complete production prompt.

> **Note:** The full production prompt is intentionally kept private. This case study exposes the creative logic and technical approach rather than the exact reusable prompt.

---

## 1. Start With the Creative Objective

The prompt begins with a clear emotional objective rather than a tool-specific instruction.

### Core objective

Create a short cinematic experience where an artificial flower becomes associated with a lasting memory.

### Emotional targets

- Haunting
- Emotional
- Intimate
- Mysterious
- Premium
- Reflective
- Goosebumps-inducing

This prevents the generation from drifting toward a conventional jewellery advertisement.

---

## 2. Define the Product as a Hard Constraint

The supplied jewellery reference is treated as the source of truth.

### Product constraints

- Preserve the exact design
- Preserve flower shapes
- Preserve colours
- Preserve the number of flowers
- Do not add elements
- Do not remove elements
- Do not substitute the jewellery

### Why this matters

Generative video models can reinterpret reference products. Explicit constraints reduce unwanted redesign and help keep the product visually consistent.

---

## 3. Control the Subject Hierarchy

The prompt establishes a clear priority:

**Jewellery → Emotion → Environment → Person**

The woman is deliberately treated as a supporting visual element.

### Restrictions

- Face never visible
- No fashion-model posing
- No smiling beauty-commercial shots
- No unnecessary body emphasis
- Jewellery remains the visual hero

This keeps the creative focus on the product.

---

## 4. Build the Reel as Four Narrative Beats

Rather than describing the entire video as one continuous scene, the concept is divided into four controlled beats.

| Time | Beat | Primary Purpose |
|---|---|---|
| 0–2.5s | Mystery | Capture attention |
| 2.5–5s | Dialogue | Introduce the thought |
| 5–7s | Contradiction | Create emotional tension |
| 7–10s | Payoff | Deliver the memory message |

This makes the short runtime intentional instead of visually rushed.

---

## 5. Prompt Camera Behaviour Explicitly

The camera direction focuses on cinematic restraint.

### Techniques requested

- Extreme macro
- Slow push-in
- Shallow depth of field
- Controlled focus pull
- Natural handheld micro-movement
- Slow-motion movement
- Realistic lens breathing

### Techniques intentionally excluded

- Fast zooms
- Spinning jewellery
- Flashy transitions
- Random camera movement
- Excessive particles
- Generic commercial movement

The goal is controlled cinematography rather than visual spectacle.

---

## 6. Use Lighting to Control Emotion

Lighting is treated as part of the storytelling.

### Opening

Almost complete darkness with a narrow warm-golden beam.

**Purpose:** mystery and curiosity.

### Haldi sequence

Warm natural sunlight with cream and muted-yellow surroundings.

**Purpose:** intimacy and cultural context.

### Final shot

Warm highlights travel naturally across the pink petals.

**Purpose:** emotional resolution and product appreciation.

---

## 7. Protect the Portrait Composition

The video is designed specifically for:

**9:16 — 1080 × 1920**

The jewellery is kept inside the central visual safe area.

This is important because a video designed horizontally and simply cropped to portrait can lose the product.

The prompt therefore treats vertical composition as a **creative requirement**, not merely an export setting.

---

## 8. Voiceover Is Part of the Story

The dialogue is deliberately written and directed as narration rather than advertising copy.

### Opening thought

> “Artificial flower hi toh hai…”

### Contradiction

> “…lifetime thodi na rahega.”

### Emotional resolution

> “Par jis pal pehna tha… woh lifetime yaad rahega.”

The delivery is specified as calm, intimate and almost whispered, with intentional pauses.

---

## 9. Anticipate AI Generation Failure Modes

The prompt includes preventive constraints for common generation problems.

### Problem → Prompt response

**Product changes**  
→ Explicit product-preservation constraints

**Woman becomes the focus**  
→ Face hidden + jewellery-first hierarchy

**Generic wedding advertisement**  
→ Explicitly reject beauty-commercial styling

**Too much visual activity**  
→ Restrict particles, sparkles and decorations

**Poor portrait framing**  
→ Explicit 9:16 composition and central safe area

**Emotion feels artificial**  
→ Use restrained movement, silence and natural lighting

**Video becomes too fast**  
→ Slow camera movement and deliberate shot timing

---

## 10. Iterative Refinement Strategy

AI video generation should be treated as an iterative process.

### Recommended loop

**Generate**

↓

**Inspect product accuracy**

↓

**Inspect composition**

↓

**Inspect motion**

↓

**Inspect emotional tone**

↓

**Identify failure**

↓

**Refine the relevant prompt section**

↓

**Generate again**

The important principle is to change the **specific failing variable** rather than rewriting everything randomly.

---

## 11. What This Project Demonstrates

This project demonstrates more than the ability to generate an AI video.

It demonstrates:

- Creative problem framing
- Prompt architecture
- Visual constraint design
- Product consistency management
- Cinematic direction
- Narrative timing
- AI generation iteration
- Short-form content strategy
- Visual quality control

---

## 🔒 Why the Full Prompt Is Private

The exact production prompt contains project-specific creative decisions and detailed generation instructions.

For portfolio purposes, the methodology is more valuable than publishing a copy-paste prompt.

The public repository therefore demonstrates **how the problem was approached and solved**, while the complete production prompt remains private.
