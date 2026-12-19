# KrishiQueue

**Smart Procurement. Zero Uncertainty.**

[![CI](https://github.com/krishiqueue-dot/KrishiQueue/actions/workflows/ci.yml/badge.svg)](https://github.com/krishiqueue-dot/KrishiQueue/actions/workflows/ci.yml)
![React 18](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Vite 6](https://img.shields.io/badge/Vite-6-646CFF?logo=vite&logoColor=white)
![Tailwind CSS 4](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss&logoColor=white)
![SIH 2026](https://img.shields.io/badge/Smart_India_Hackathon-2026-orange)

An interactive website prototype built for **Smart India Hackathon 2026**, **Problem Statement 26032** — addressing farmers facing long waiting times, missing schedule information, and zero visibility into procurement status.

> **Prototype Notice:** This repository is the **interactive website prototype**, not the production backend or official government application. Every action, token, queue movement, SMS alert, and payment flow shown in the browser is simulated and explicitly labelled as such. The roadmap section on the site states plainly what exists now and what would come next.

---

## Table of Contents

- [Overview](#overview)
- [Quick Start](#quick-start)
- [Available Scripts](#available-scripts)
- [What the Site Demonstrates](#what-the-site-demonstrates)
- [Architecture & Shared State](#architecture--shared-state)
- [Design System](#design-system)
- [Internationalization (i18n)](#internationalization-i18n)
- [Pan-India Demonstration Scope](#pan-india-demonstration-scope)
- [The Problem Film & Storyboard Fallback](#the-problem-film--storyboard-fallback)
- [Honesty & Transparency Rules](#honesty--transparency-rules)
- [Accessibility & Motion](#accessibility--motion)
- [Project Structure](#project-structure)
- [Tech Stack](#tech-stack)
- [Deploying](#deploying)
- [Team](#team)

---

## Overview

Procurement days at agricultural markets and collection centres often fail due to uncoordinated arrivals, missing slot schedules, and unclear status updates. **KrishiQueue** models a slot- and token-based workflow that gives farmers predictable expectations before they travel:

1. **Registration & slot booking:** Farmers select a procurement centre, crop, and time window.
2. **Queue visibility:** A live token tracks queue position and estimated wait time, paired with a simulated SMS alert as their turn nears.
3. **Procurement progression:** Staff workflows advance the record through verification, weighing, and payment confirmation.
4. **Congestion routing:** When a centre is overloaded, the interface surfaces a lower-wait alternative that the user can accept or decline.

---

## Quick Start

### Prerequisites

- **Node.js** 18+ (LTS recommended)
- **npm** 9+

### Run Locally

```bash
git clone https://github.com/krishiqueue-dot/KrishiQueue.git
cd KrishiQueue
npm install
npm run dev
```

Open **`http://localhost:5173`** in your browser.

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Starts the Vite development server with hot module replacement (HMR) |
| `npm run build` | Type-checks with TypeScript and builds the production bundle into `dist/` |
| `npm run preview` | Serves the compiled `dist/` bundle locally to verify the production build |

CI runs `npm run build` on pushes to `main` and on pull requests.

---

## What the Site Demonstrates

| Section | What a Judge Can Do |
| --- | --- |
| **Hero** | View a live token, queue position, and estimated wait before scrolling |
| **Problem film** | Watch the 60-second film of a procurement day and jump between six scenes |
| **Problem** | Inspect the five distinct failures behind Problem Statement 26032 and the anatomy of a wasted day |
| **Solution** | Compare today's unscheduled queue against a scheduled, token-based flow |
| **How it works** | Step through registration → slot → token → queue → procurement & payment |
| **Live queue** | Advance the queue and watch token `KQ-102` move up, with a simulated SMS alert at position 3 |
| **Prototype lab** | Book a slot, carry the token into a phone mockup, advance procurement, and complete payment |
| **Congestion** | Compare three centres and accept or decline a lower-wait recommendation |
| **Roadmap** | Review the eight phases moving from prototype to national scale |

Every panel reads from and writes to one shared record, so booking a slot in one section updates the token shown across the rest of the site.

---

## Architecture & Shared State

Application state is centralized in `src/state/prototype.tsx`. Interactive sections share a single reducer-backed store so region switches, slot bookings, token updates, queue advances, SMS alerts, and payment states stay consistent across the walkthrough.

- **Backend seam:** Replacing the reducer in `src/state/prototype.tsx` with API calls and a WebSocket subscription allows integration without rewriting the component tree above it.

---

## Design System

Built specifically for KrishiQueue rather than adapted from a generic template:

- **Display** — *Fraunces*, a warm high-contrast serif for an institutional tone.
- **Interface** — *Plus Jakarta Sans*.
- **Data** — *IBM Plex Mono* for tokens, amounts, times, and counters.
- **Indic** — *Noto Sans Devanagari* and *Noto Sans Telugu*, configured with dedicated letter-spacing and line-height rules for proper typesetting.
- **Colour** — Deep institutional navy (`ink`), agricultural green (`agri`), government blue (`blue`), a sparing saffron accent, warm ivory paper, and clay red reserved for congestion. Defined as Tailwind theme tokens in `src/index.css`.
- **Texture** — A furrow pattern for field-side sections and a survey grid for system-side sections.

---

## Internationalization (i18n)

English, **हिंदी**, and **తెలుగు** are first-class languages. Every farmer-facing string is localized, including centre names, districts, administrative tiers (`Mandal` / `Tehsil` / `Taluk` / `Taluka`), crops, and farmer names.

- `src/i18n/en.ts` defines the key set and serves as the source of truth.
- `src/i18n/hi.ts` and `src/i18n/te.ts` are typed against it so missing translations fail at compile time.
- Domain values carry `{ en, hi, te }` triples resolved with `tl()`.

### Adding a Language

The language selector (`src/components/layout/LanguageMenu.tsx`) is driven by the `LANGUAGES` array in `src/i18n/index.tsx` and scrolls past roughly six entries. To add a language:

1. Add a row to `LANGUAGES` (`code`, `label`, `native`, `english`).
2. Add `src/i18n/<code>.ts` typed as `Dict`, and register it in `DICTS`.
3. Run `npm run build`. TypeScript lists every `Localized` entry in `src/data/india.ts` (centres, districts, crops, farmers) that still needs the new key.

---

## Pan-India Demonstration Scope

Demonstration data models **six states × three centres**, using each region's local term below the district level:

| State | Term | Centres |
| --- | --- | --- |
| Andhra Pradesh | Mandal | Tirupati, Chittoor, Renigunta |
| Punjab | Tehsil | Patiala, Amritsar, Ludhiana |
| Telangana | Mandal | Karimnagar, Warangal, Nizamabad |
| Maharashtra | Taluka | Nashik, Baramati, Nagpur |
| Uttar Pradesh | Tehsil | Lucknow, Kanpur, Agra |
| Karnataka | Taluk | Raichur, Davanagere, Belagavi |

Switching regions in the prototype lab updates centres, terminology, crops, and sample farmer records. Fourteen procurement crops are modelled. All data in `src/data/india.ts` is fictional demonstration data.

---

## The Problem Film & Storyboard Fallback

- **Source cut:** `public/assets/video/krishiqueue-problem.mp4` (60-second, 1280×720 H.264).
- **Chapter strip:** Six scenes seek directly into the video, with a corner marker naming the active beat. Scene boundaries derive from running time by default; set `SCENE_STARTS` in `src/components/sections/ProblemFilm.tsx` for uneven cuts.
- **Audio toggle:** Hidden while the current cut has no audio track; flip `FILM_HAS_AUDIO` in `ProblemFilm.tsx` when sound is added.
- **Fallback:** If the video file is absent, the player falls back to a CSS-animated six-scene SVG storyboard (`src/components/film/FilmStage.tsx`) with identical controls, avoiding half-drawn frames in backgrounded or throttled tabs.

---

## Honesty & Transparency Rules

- No invented statistics; no unmeasured percentages are quoted.
- Every simulated surface is labelled `Simulated`, `Demo`, or `Interactive Prototype`.
- The footer states that KrishiQueue is not an official Government of India application and uses demonstration data only.
- Payment rates are demonstration rates; production would read declared seasonal procurement rates.
- No claims are made regarding production security, throughput, or field results.

---

## Accessibility & Motion

- `prefers-reduced-motion` is honoured globally: durations and delays collapse, and no entrance animation starts from `opacity: 0`.
- Scroll-spy navigation, a skip link, `aria-pressed` / `aria-selected` on toggles, and `focus-visible` rings throughout.
- Verified with no horizontal overflow at `360`, `375`, `390`, `412`, `768`, `1024`, and `1440` px.

---

## Project Structure

```text
src/
  App.tsx                    section order — the judge's path
  index.css                  design tokens, textures, CSS animation system
  i18n/                      en / hi / te dictionaries + provider
  data/india.ts              regions, centres, crops, slots, demo figures
  state/prototype.tsx        the one store every demo reads and writes
  components/
    layout/                  nav, footer, brand mark
    film/FilmStage.tsx       the six-scene SVG storyboard
    prototype/               booking, phone, procurement, payment demos
    sections/                one file per page section
    ui/primitives.tsx        design-system primitives
```

---

## Tech Stack

React 18 · TypeScript · Vite 6 · Tailwind CSS 4 · Framer Motion · Lucide.

`npm run build` type-checks and bundles in one step; CI runs it on every push to `main` and every pull request.

---

## Deploying

The build output in `dist/` is a static site. For GitHub Pages, set `base` so assets resolve from the repository subpath:

```ts
// vite.config.ts
export default defineConfig({
  base: "/KrishiQueue/",
  // ...
});
```

Enable Pages in repository settings and publish `dist/`. Hosts serving from the domain root (Netlify, Vercel, Cloudflare Pages) need no `base` change — point them at `npm run build` with output directory `dist`.

---

## Team

Built for Smart India Hackathon 2026 by:

- [@pupalavamsi603-star](https://github.com/pupalavamsi603-star)
- [@MKYashwanthKumar](https://github.com/MKYashwanthKumar)
- [@Keerthi-1210](https://github.com/Keerthi-1210)
- [@petareshma29](https://github.com/petareshma29)
- [@Deshik7-art](https://github.com/Deshik7-art)

---

Built for demonstration and evaluation purposes.
