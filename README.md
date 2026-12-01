# FOXLISI

A calm, private web app that helps you understand how you feel and find a short practice that fits the moment.

FOXLISI is built around one idea: you do not need more advice, you need a small, precise next step. Five quick questions lead to three practices chosen for your state, your goal, and the time you actually have.

> The source code lives in a private repository. This repository is the public description of the product: no application code is published here.

## How it works

1. **Check in.** Answer five questions about mood, energy, tension, your goal, and available time.
2. **Get your map.** Receive one primary practice and two alternatives, each with a short explanation of why it was chosen.
3. **Practice.** Follow a timed, step-by-step guided session with a countdown timer, pause and resume, and optional browser narration.
4. **Reflect.** Share how you feel afterwards and see a gentle before/after summary.
5. **Notice patterns.** View your activity, a calendar of completed practices, experience charts, and plain-language insights.

## What is inside

- **Nine practices** across three directions: BREATH, BODY, and MIND.
- **Deterministic recommendations** — the same answers always produce the same result, with no hidden randomness.
- **Text Mode by default**, with optional narration through the browser's Web Speech API. No audio files, no speech sent to a server.
- **Honest feedback:** subjective before/after values, never a claim that a practice caused a change.
- **Personal history:** activity, calendar, charts, preferences, and insights that appear only when there is enough data.
- **Real accounts:** email and password sign up and sign in, optional anonymous use, automatic merging of earlier anonymous history, password change, sign out, and permanent account deletion.
- **Plain-language Privacy and Terms** pages written for a real person, not a lawyer.
- **Premium preview:** a description of what a future plan could add. Nothing is sold, and no prices or dates are promised.

## Privacy stance

- Anonymous use is the default; no account is required to start.
- Personal answers never appear in the address bar.
- No advertising, no third-party analytics, no tracking pixels.
- Nothing is sold. The app collects no payment details.

## Screens

| Landing | Check-in |
| --- | --- |
| ![Landing page on desktop](screenshots/landing-desktop.jpg) | ![Check-in on desktop](screenshots/checkin-desktop.jpg) |
| ![Landing page on mobile](screenshots/landing-mobile.jpg) | ![Check-in on mobile](screenshots/checkin-mobile.jpg) |

## Technology

Next.js App Router, React, TypeScript, Tailwind CSS, Supabase (Postgres and Auth), Vitest and React Testing Library. Server-only data access, httpOnly session cookies, and row-level security.

## Status

The prototype covers the full journey: landing, check-in, personal map, practice player with narration, feedback, accounts, account deletion, progress, legal pages, and the Premium preview. Payments and a larger practice library are deliberately out of scope for now.

## Access

The code is private by design. If you are interested in the implementation, collaboration, or a walkthrough, contact the maintainer through GitHub.
