# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

A single-file German flashcard ("Lernkarten") web app with spaced repetition, backed by Firebase Auth + Firestore. The entire app — markup, styles, and logic — lives in `index.html`. There is no build step, no package manager, no test suite, and no linter. UI strings and seeded card content are in German; keep new user-facing strings in German.

## Running the app

`index.html` is **not** a standalone static page you can just open from disk. The script at the bottom reads three globals that must exist on `window` before `DOMContentLoaded` fires:

- `__firebase_config` — JSON string passed to `JSON.parse` then `initializeApp`
- `__app_id` — namespace segment used in the Firestore path
- `__initial_auth_token` — optional; if absent, the app falls back to `signInAnonymously`

These come from the host environment (the app is designed to run inside a Google AI Studio / "Canvas"–style sandbox that injects them). To run locally you must inject equivalent globals via a wrapper page or dev shim before the module script executes; opening `index.html` directly will throw at `JSON.parse(__firebase_config)` and the loading screen will show "Fehler bei der Initialisierung."

## Architecture

### Data model (Firestore)

One document per card under:

```
/artifacts/{__app_id}/users/{userId}/flashcards/{cardId}
```

Fields: `front` (HTML string), `back` (HTML string), `createdAt`, `lastReviewedAt`, `level` (0..N). Card faces contain inline HTML (`<b>`, `<br>`) and are rendered via `innerHTML` — preserve that when editing seed content or adding card features.

### Spaced repetition

`repetitionIntervals` (index.html:199) is a Leitner-style array of hours: `[4, 8, 24, 72, 168, 336, 720, 2160]`. A card at `level` L is due `repetitionIntervals[L-1]` hours after `lastReviewedAt`. `level === 0` and `lastReviewedAt === null` are both treated as "due now." "Gewusst" increments level (capped at the array length); "Nicht gewusst" resets level to 0 **and** re-queues the card in the current session via `reviewQueue.push` so the user sees it again before the session ends.

### App lifecycle

1. `initFirebase()` (index.html:222) wires `onAuthStateChanged`. On first run with no user it signs in (custom token if available, else anonymous), which retriggers the listener.
2. `setupAppForUser()` (index.html:251) seeds `initialCards` if the user's collection is empty, then attaches a single `onSnapshot` listener. The unsubscribe handle is stored in module-scope `unsubscribe` and torn down before re-subscribing.
3. The snapshot callback is the single source of truth: it rebuilds `allCards`, calls `buildReviewQueue()` (which shuffles and calls `loadNextCard()`), and `updateView()` decides which of the four view states to show (add-card form, flashcard, "all done," or "empty deck").

### Seeded content

`initialCards` (index.html:202) is a hardcoded set of German bus-driving-instructor exam questions, inserted only when the user's Firestore collection is empty. Edits to this array affect only brand-new users, not existing ones.

### Styling

Tailwind is loaded via the Play CDN (`cdn.tailwindcss.com`), so `@apply` directives inside the inline `<style>` block (e.g. `.btn`, `.btn-primary`) work at runtime — they would not work in a normal static deploy without the CDN's JIT. Custom non-Tailwind CSS handles the 3D card-flip (`.card-inner` / `.is-flipped` / `rotateY(180deg)` with `preserve-3d` + `backface-visibility: hidden`).

## Conventions

- Keep everything in `index.html`. Splitting into modules would require introducing a bundler and break the sandbox-injected-globals deployment model.
- Firebase SDK is pinned to `11.6.1` via gstatic ESM URLs — bump all four imports together.
- DOM references are captured once at the top of the module script; follow that pattern rather than re-querying inside handlers.
- The Firestore path is duplicated in three call sites (`setupAppForUser`, `handleReview`, `handleAddCard`); if you touch one, touch all three.
