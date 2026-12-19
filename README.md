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

Agricultural procurement days often break down into long, unscheduled waits with little communication between centres and farmers. **KrishiQueue** demonstrates how a slot-based, token-driven workflow replaces uncertainty with clear expectations:

1. **Before arrival:** Farmers register, choose a nearby procurement centre, and book a time slot.
2. **During the queue:** A live token tracks queue position and estimated wait time, with simulated SMS notifications as their turn approaches.
3. **At the centre:** Procurement staff advance the status step-by-step through verification, weighing, and payment confirmation.
4. **Across regions:** If a centre is congested, the system surfaces a lower-wait alternative that the farmer can accept or decline.

---

## Quick Start

### Prerequisites

- **Node.js** 18+ (LTS recommended)
- **npm** 9+

### Run Locally

```bash
# Clone the repository
git clone [https://github.com/krishiqueue-dot/KrishiQueue.git](https://github.com/krishiqueue-dot/KrishiQueue.git)
cd KrishiQueue

# Install dependencies
npm install

# Start the development server
npm run dev
