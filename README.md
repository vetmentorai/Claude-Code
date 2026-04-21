# AI Teaching Carousel — LinkedIn Publishing System

**Quantum Leap Academy** | AI Education Content Automation

---

## What This Is

A complete automated pipeline to publish AI-education Instagram-style carousels to LinkedIn using **Canva** for design, **Make.com** for automation, and **Google Drive** for storage.

---

## Assets

| Asset | Location | Details |
|-------|----------|---------|
| Canva Carousel | [Edit in Canva](https://www.canva.com/d/rjchFr5LMg9tL5h) | 3 slides, 1080×1350px, Quantum Leap brand kit |
| Google Drive Copy | [Open in Google Slides](https://docs.google.com/presentation/d/1ZWUjg5ui3PGf-Bgjs4sXTovs-iF0uFfl0LscftXkVbQ/edit) | Google Slides copy for team collaboration |
| LinkedIn Post | [`linkedin-post.md`](./linkedin-post.md) | Full post text + hashtags |
| Carousel Content | [`carousel-content.md`](./carousel-content.md) | Slide-by-slide content & design system |

---

## Make.com Automation

### Scenario: AI Carousel LinkedIn Publisher
- **Scenario ID**: 4815562
- **Status**: Active ✅
- **Webhook URL**: `https://hook.us2.make.com/x2bmwatwd03sp86khkljk7xvyl2vhfwb`

### Flow
```
[Webhook Trigger] → [Canva: Export Design as PDF] → [LinkedIn: Share Post]
```

### How to Trigger

**Option 1 — Webhook (recommended)**
```bash
curl -X POST https://hook.us2.make.com/x2bmwatwd03sp86khkljk7xvyl2vhfwb \
  -H "Content-Type: application/json" \
  -d '{
    "post_text": "Your custom LinkedIn post text here..."
  }'
```

**Option 2 — Run from Make.com dashboard**  
Go to Make.com → Scenarios → "AI Carousel LinkedIn Publisher" → Run once

**Option 3 — Schedule it**  
Edit the scenario scheduling in Make.com to run on a recurring basis.

---

## Carousel Topic: Teaching AI in 2025

### 9-Slide Structure (Full Content)

| # | Slide | Core Message |
|---|-------|-------------|
| 1 | **Hook** | "Teaching AI in 2025: What Every Educator Must Know" |
| 2 | **The Problem** | 90% of students will work with AI, only 10% of schools teach it |
| 3 | **AI Literacy** | The 3 pillars every student needs |
| 4 | **5 Core Concepts** | Neural networks, bias, prompt engineering, ethics |
| 5 | **Prompt Engineering 101** | Weak vs. strong prompt comparison |
| 6 | **6 AI Tools** | ChatGPT, Khan AI, Canva AI, Curipod, MagicSchool, Diffit |
| 7 | **Myth vs. Reality** | Debunking 3 common AI education myths |
| 8 | **30-Day Plan** | Week-by-week action plan for educators |
| 9 | **CTA** | Save, share, follow Quantum Leap Academy |

---

## Design System

| Element | Specification |
|---------|---------------|
| Format | 1080×1350px (4:5 portrait — Instagram/LinkedIn) |
| Background | Navy `#0A0E27` → Purple `#2D1B69` gradient |
| Accent | Gold `#FFD700` |
| Font | Montserrat ExtraBold 800 (headlines), Regular 400 (body) |
| Brand Kit | Quantum Leap Academy (`kAGAaFV3gbY`) |

---

## LinkedIn Connections (Make.com)

| Connection | ID | Account |
|-----------|-----|---------|
| LinkedIn (Personal) | 144804 | Paul Hylenski |
| Canva | 145046 | My Canva connection |

---

## To Customize the Carousel

1. Open the Canva design: [Edit in Canva](https://www.canva.com/d/rjchFr5LMg9tL5h)
2. Edit slides, update branding, swap content
3. The Make.com scenario always pulls the latest version of design `DAHHfdLwV08`
4. Trigger the webhook to publish the updated carousel

---

## Files in This Repo

```
├── README.md              # This file — full documentation
├── linkedin-post.md       # LinkedIn post text + hashtags
└── carousel-content.md    # Full 9-slide carousel script & design system
```
