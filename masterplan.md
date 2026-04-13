# 🎧 Browser-Based DJ Suite — Master Plan

## 30-Second Elevator Pitch

A professional-grade, browser-based DJ suite that turns a laptop and a $10 splitter cable into a performance rig. By leveraging Vue 3's reactive engine and the Web Audio API, users can mix YouTube videos and playlists with independent **Master** and **Cue** (headphone) monitoring.

---

## Problem & Mission

- **Problem:** Pro-level DJing usually requires expensive hardware for "Cueing" (hearing the next track).
- **Mission:** Democratize the booth. Provide a zero-install, zero-cost (hardware-wise) entry point for beginners using the **Mono-Split method**.

---

## Target Audience

| Persona | Description |
|---|---|
| **Bedroom DJs** | Users mixing for fun using YouTube's infinite library |
| **Curators** | People who turn YouTube playlists into cohesive, recorded sets |
| **Budget Performers** | DJs who want a "Plan B" rig that runs entirely in a browser |

---

## Core Features

- **Dual-Deck Reactive UI:** High-performance decks built with `shallowRef` to avoid UI lag.
- **Crossfader:** A central horizontal fader controlling the gain balance between Deck A and Deck B via two opposing `GainNodes`. Fully draggable with curve control (linear vs. exponential) to suit different mixing styles.
- **Hardware-Aware Routing:** Custom `setSinkId` implementation to select specific output devices.
- **The "Hosa" Toggle:** A one-click "Mono-Split" mode that hard-pans Deck A (Left) and Deck B (Right).
- **Universal Search:** Fetches both individual YouTube videos and entire Playlists for bulk-crate importing.
- **Master Stream Recorder:** Real-time capture of the mixed output for YouTube/Social export.

---

## High-Level Tech Stack

| Layer | Technology |
|---|---|
| **Frontend** | Vue 3 (Composition API) + Vite |
| **Audio Engine** | Web Audio API (`PannerNodes`, `GainNodes`) + `setSinkId` |
| **Streaming** | YouTube IFrame Player API |
| **Database** | Supabase (Crate persistence & Track metadata) |
| **Auth** | Supabase Auth — Google OAuth provider (JWT stored in `localStorage`, passed as Bearer token on all Supabase requests) |
| **Security** | HTTPS Required (for hardware device access) |

---

## Conceptual Data Model (ERD)

```
User
├── ID (uuid, PK)
├── Email
├── GoogleAuthToken (managed by Supabase Auth / OAuth)
├── SupabaseJWT (session token — short-lived, auto-refreshed)
└── AudioSettings
    ├── PanningPreference (linear | exponential)
    └── DefaultOutputDeviceLabel

Crate
├── ID (uuid, PK)
├── UserID (FK → User, RLS-enforced)
├── Title
└── TrackArray (FK → Track[])

Track
├── YouTubeID (PK)
├── Title
├── Duration
├── BPM_Estimate
└── SourceType (Video | Playlist)
```

> **Auth note:** Supabase Row-Level Security (RLS) policies ensure users can only read/write their own Crates and Tracks. The `GoogleAuthToken` is never stored directly — Supabase Auth manages the OAuth exchange and exposes only a scoped JWT to the frontend.

---

## UI Design Principles (Krug)

- **High Contrast, Low Stress:** Solarized Light palette for maximum legibility.
- **The "Big Button" Rule:** Play and Cue buttons are oversized to prevent mis-clicks.
- **Crossfader is Center Stage:** The crossfader sits prominently between the two decks and is always visible, not hidden in a submenu.
- **Sync = Tap, Not Magic (until V2):** In MVP and V1, the Sync button triggers a **Tap BPM** input mode — the user taps the beat manually and the playback rate of the opposing deck adjusts to match. Full auto-sync via BPM analysis arrives in V2. The button is always active and clearly labeled to reflect the current mode (`TAP SYNC` vs `AUTO SYNC`).
- **Status at a Glance:** One-line status bar showing current output device and "Recording" status.

---

## Phased Roadmap

```
MVP ──────────────────────────────────────────────────────────────
  ✦ Vue 3 Scaffolding
  ✦ Mono-Split Audio Logic
  ✦ Crossfader (linear curve, GainNode-based)
  ✦ Tap BPM Sync (manual tap → playback rate adjustment)
  ✦ YouTube Single Search

V1 ───────────────────────────────────────────────────────────────
  ✦ Google OAuth via Supabase Auth
  ✦ Playlist Search / Import
  ✦ Cloud Crates (Supabase, RLS-enforced per user)
  ✦ Recording Export
  ✦ Crossfader curve toggle (linear ↔ exponential)

V2 ───────────────────────────────────────────────────────────────
  ✦ Hot Cues
  ✦ BPM Analysis (auto-detect → Auto Sync mode)
  ✦ Sound Effects (Filter / Echo)
```