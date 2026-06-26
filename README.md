# ⚓ Anchor

**A private, on-device mental-health check-in companion for teens.**
Type how you feel — Anchor spots the unhelpful thinking patterns behind it, gently helps you reframe, and shows your mood trend over time. No account. No internet needed. Nothing ever leaves your device.

> Built for **Youth Code × AI — Track 03: AI That Actually Helps People**

### 🔗 [**Try the Live Demo →**](https://shree-aru.github.io/Anchor/)

---

## 📸 Screenshots

### Hero — Breathing Orb & Landing
![Hero](screenshots/01_hero_landing.png)

### Check-in Interface — Mood + Journal Entry
![Check-in](screenshots/02_checkin_interface.png)

### CBT Analysis — Detected Thinking Patterns & Reframe
![CBT Analysis - School Stress](screenshots/03_cbt_analysis_school_stress.png)

### Alternative Scenario — "Left Out" Analysis
![CBT Analysis - Left Out](screenshots/04_cbt_analysis_left_out.png)

### How It Works — Features & Impact Stats
![Features](screenshots/05_how_it_works_features.png)

### Stats & Footer
![Stats](screenshots/06_stats_and_footer.png)

---

## 🌊 The problem

- **1 in 5** teens experiences a mental-health condition each year, and **~50%** of all lifetime mental illness begins by age 14.
- Existing apps demand sign-ups, mood data, and constant connectivity — which means **surveillance, stigma, and a paywall** stand between a struggling teen and help.
- In a tough moment, you don't need a 40-minute course. You need something that helps you **name the feeling and take one small step** — in 60 seconds, privately.

## 💡 The idea

Anchor is **not a chatbot**. It's an on-device *reflection engine*:

1. **You check in** — pick a mood + write what's on your mind, like texting a friend.
2. **Anchor reads it** — scores the emotional load and matches your words against **8 cognitive distortions from CBT** (the thinking traps therapists help people unlearn: all-or-nothing thinking, catastrophizing, mind-reading, labeling, "should" pressure, and more).
3. **It reflects back** — names the pattern (not a fact about you), offers a *gentler frame*, and suggests **one small thing to try** (box breathing, grounding, reaching out…).
4. **It shows your trend** — your week's moods, stored only on your device, so you can see the storm pass.

## 🔒 Why privacy is the feature

Every analysis runs **100% in the browser** — no server, no API call, no tracking. A teen can use Anchor on a cheap phone, offline, with **zero risk** of their words leaking. For mental health, *that trust is the product.*

## ✨ Highlights for the judges

| Criterion | How Anchor delivers |
|---|---|
| **Original idea** | A CBT *distortion-detection* engine, not another mood-journal or generic chatbot. |
| **Social value** | Free, anonymous, offline, accessible — built for the people who need help most. |
| **UI/UX** | A calming "night-sea to dawn" world with a living breathing orb; reduced-motion + keyboard focus supported. |
| **Presentation** | One-button demo that works live every time — no keys, no network. |

## ▶️ Run it

It's a single self-contained file. Just open it:

```bash
# clone, then:
open index.html        # macOS
# or double-click index.html anywhere
```

No build step, no dependencies, no internet.

## 🧠 How the engine works (tech)

- **Tone scoring** — weighted positive/negative lexicons + your mood selection produce an emotional-load score (0–100).
- **Distortion matching** — regex patterns map your language to CBT distortions and their reframes.
- **Coping router** — picks a context-appropriate grounding action from the themes in your entry.
- **Local trend** — entries are kept in-memory (swap to `localStorage` outside a sandbox) and rendered as a 7-day chart.

### Want a real LLM?
The code includes a clearly marked **swap-in hook** inside `analyze()`. Point it at any endpoint that returns `{ heaviness, distortions, reframeQ, reframe, action }` and the UI + trend keep working — the privacy-first on-device path stays the default.

## ⚠️ Important
Anchor is a supportive companion, **not** a clinical tool or a substitute for professional care. If you're in crisis, in the US call or text **988** (Suicide & Crisis Lifeline).

## 📁 Structure
```
anchor/
└── index.html   # the entire app — UI + reflection engine, zero dependencies
```

---
*Made with care for Youth Code × AI.*
