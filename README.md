# ChatGPT UI Style Guide

Copy the below into a file like instructions/openai_design.md and reference when styling

```md
# 🧭 ChatGPT UI — Simplified Design Guide (Light & Dark)

## 🎨 1. Overall Look

* **Style:** clean, minimal, calm.
* **Shape:** rounded corners (8–16px).
* **Grid:** 8px spacing system.
* **Layout:**

  * Left sidebar (nav)
  * Main content (chat or page)
  * Optional right sidebar (citations/tools)

---

## 🌗 2. Color Basics

**Accent color:** `#10A37F` (teal-green)

| Role             | Dark Mode | Light Mode |
| ---------------- | --------- | ---------- |
| Background       | `#131316` | `#FFFFFF`  |
| Surface / Panels | `#1E1E21` | `#F7F7F8`  |
| Elevated surface | `#2A2A2E` | `#EDEDED`  |
| Divider          | `#2F2F33` | `#DADADA`  |
| Text main        | `#E8E8EB` | `#1C1C1C`  |
| Text secondary   | `#A3A3A8` | `#555555`  |
| Link             | `#5E8BE0` | `#2A7FE8`  |

---

## ✍️ 3. Typography

* **Font:** `Inter, system-ui, sans-serif`
* **Mono (code):** `IBM Plex Mono, Menlo, monospace`
* **Sizes:**

  * Body: 15–16px
  * Small UI text: 13–14px
  * Headings: 18–24px
* **Weights:** 400–600
* **Style:** No shadows, no caps, clear hierarchy.

---

## 📐 4. Spacing & Layout

Use **8px steps**:
`4 / 8 / 16 / 24 / 32`

* Button padding: `8px 16px`
* Card padding: `16–24px`
* Modal padding: `24px`
* Keep margins generous and balanced.

---

## 🪟 5. Components

### Buttons

* Rounded: 8px
* Primary: teal background + white text
* Secondary: neutral background
* Hover: slightly brighter
* Click: small scale (0.97)

### Inputs

* Rounded 8px
* Subtle gray background
* Green focus ring (`#10A37F`)
* Smooth transition on focus.

### Cards / Panels

* Rounded (12px)
* Subtle shadow (dark mode darker, light mode faint)
* No borders, just contrast.

---

## 💬 6. Chat Area

* No bubbles — use padding and color to separate messages.
* User messages = slightly lighter tone.
* AI messages = neutral background.
* Code blocks = rounded, scrollable, monospace font.
* Icons (copy, like, etc.) appear on hover.

---

## ⚙️ 7. Motion

* Subtle transitions (150–200ms, ease-in-out)
* Examples:

  * Hover → slight brightness up
  * Modal → fade + scale
  * Sidebar → slide in/out

---

## 🌞 / 🌙 8. Light vs Dark Tips

| Element    | Light Mode          | Dark Mode           |
| ---------- | ------------------- | ------------------- |
| Background | White               | Near-black          |
| Shadows    | Very light          | More visible        |
| Text       | Black               | Light gray-white    |
| Accent     | Same teal (#10A37F) | Same teal (#10A37F) |

---

✅ **Summary checklist for matching ChatGPT’s style:**

* Inter font, teal accent.
* 8px spacing grid.
* Rounded corners (8–16px).
* Subtle shadows, minimal borders.
* Clean, calm contrast.
* Smooth short animations.
```
