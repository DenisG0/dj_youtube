# 🎛️ DJ Suite — UX & Navigation Design

> This document defines the site map, user roles, and primary user journeys. It is informed by the architecture decisions made in the [Master Plan](./dj-suite-master-plan.md) and the file structure defined in the [Implementation Plan](./implementation-plan.md).

---

## Site Map

```
dj-suite/
├── / ................................. Landing / Auth
├── /booth ............................ The Booth (Main App)
│   ├── Deck A + Deck B
│   ├── Crossfader + Mixer Controls
│   ├── Library Panel (slide-out)
│   └── Recording Overlay (conditional)
├── /crates ........................... Crate Manager
│   ├── Crate List
│   ├── Track Reordering (drag-and-drop)
│   └── Playlist Import Modal
├── /recordings ....................... Recordings Gallery
│   ├── Recorded Set List
│   └── Download / Delete Actions
├── /settings ......................... Settings
│   ├── Audio Routing (setSinkId)
│   ├── Mono-Split Toggle
│   └── Crossfader Curve (linear ↔ exponential)
└── /auth/callback .................... OAuth Redirect (Supabase)
```

> **Router note:** `/auth/callback` is a silent route handled by `src/router/index.js`. It reads the OAuth session from the URL hash and immediately redirects to `/booth`. Users never see it as a page.

---

## User Roles & Permissions

| Capability | Guest | DJ (User) | Admin |
|---|:---:|:---:|:---:|
| Browse the interface | ✓ | ✓ | ✓ |
| Search YouTube (videos & playlists) | ✓ | ✓ | ✓ |
| Load tracks onto decks & mix | ✓ | ✓ | ✓ |
| Use Tap BPM Sync | ✓ | ✓ | ✓ |
| Use Mono-Split / Cue monitoring | ✓ | ✓ | ✓ |
| Create & save Crates | ✗ | ✓ | ✓ |
| Import YouTube playlists into Crates | ✗ | ✓ | ✓ |
| Record & export sets | ✗ | ✓ | ✓ |
| Access Recordings Gallery | ✗ | ✓ | ✓ |
| Configure audio routing in Settings | ✓ | ✓ | ✓ |
| View API quota usage | ✗ | ✗ | ✓ |
| View site-wide performance logs | ✗ | ✗ | ✓ |

> **Auth implementation note:** Guest vs. DJ distinction is enforced by Supabase Row-Level Security (RLS). A guest simply has no active session — Supabase's anon key permits read-only YouTube searches, but all `INSERT`/`UPDATE`/`DELETE` operations on `crates` and `crate_tracks` require `auth.uid()` to be present. The Admin role is implemented as a Supabase custom claim on the JWT, checked server-side. See `supabase/migrations/001_initial_schema.sql`.

---

## Primary User Journeys

### Journey 1 — The "First Mix"
*Persona: Bedroom DJ or first-time visitor. Goal: get sound out of both decks as fast as possible.*

```
Step 1 — Search
  └── User types a song or artist into the universal search bar
      in the Library Panel (slide-out within /booth).
      ├── Results are grouped: Videos | Playlists
      └── Powered by: youtubeSearch.search() → YouTube Data API v3

Step 2 — Load
  └── User drags a result card onto the Deck A or Deck B drop zone.
      ├── Drop zone: DeckDropZone.vue emits `track-loaded`
      ├── Deck state updates: useDeckState.loadTrack(track)
      └── YouTube player pre-buffers the video silently

Step 3 — Perform
  └── User hits Play on Deck A, then loads a second track on Deck B.
      ├── Crossfader starts hard-left (Deck A audible on Master)
      ├── User optionally toggles Mono-Split for headphone pre-listen
      └── User drags the crossfader to blend into Deck B
```

**Key UI principle (Krug):** The Play button, crossfader, and Cue toggle must be reachable in under 2 seconds from page load. No modals, no required login, no onboarding wizard.

---

### Journey 2 — The "Crate Prep"
*Persona: Curator or working DJ planning a set in advance. Goal: organize a playlist into a rehearsed, sequenced crate.*

```
Step 1 — Import
  └── User navigates to /crates and clicks "New Crate."
      ├── Modal prompts for a Crate title and an optional YouTube playlist URL
      ├── On submit: playlistImporter.expandPlaylist(playlistId) is called
      │   └── Paginates through YouTube Data API playlistItems endpoint
      ├── Each video is upserted into the `tracks` table
      └── All tracks are inserted into `crate_tracks` with sequential positions

Step 2 — Sort
  └── User reorders tracks via drag-and-drop within the Crate Manager.
      ├── Drag source and drop target are within the same crate track list
      ├── On drop: useCrates.reorderTrack(crateId, youtubeId, newPosition)
      └── New positions are persisted to Supabase immediately (optimistic update)

Step 3 — Refine  [V2 feature — planned, not yet buildable]
  └── User loads a crate track onto a deck in /booth,
      navigates to a timestamp, and sets a Hot Cue marker.
      ├── Hot Cue data: { youtubeId, label, timestampSeconds }
      ├── Stored as a new `hot_cues` column in the `tracks` table (V2 migration)
      └── Displayed as visual markers on the deck's progress bar
```

> **Roadmap note:** Step 3 (Hot Cues) is a V2 feature per the Master Plan. The Import and Sort steps are V1. The Crate Manager route (`/crates`) is scaffolded in MVP but only becomes fully functional once Supabase auth ships in V1.

---

### Journey 3 — The "Record & Export"
*Persona: Curator or Budget Performer who wants a finished set file to upload to YouTube or SoundCloud.*

```
Step 1 — Arm
  └── User clicks the "Record Master" button in the main toolbar (/booth).
      ├── RecordButton.vue calls useRecorder().startRecording()
      ├── A MediaStreamDestinationNode is connected to masterGainNode
      │   in the Web Audio graph (useAudioEngine.js)
      ├── MediaRecorder begins buffering chunks locally (never leaves the browser)
      └── RecordingOverlay.vue appears: pulsing ● REC indicator + elapsed timer

Step 2 — Mix
  └── User performs the set as normal. No constraints on mixing during recording.
      ├── The crossfader, volume trims, and Mono-Split all function identically
      ├── The elapsed timer in the overlay ticks via setInterval in useRecorder.js
      └── Audio is accumulated in-memory as Blob chunks by MediaRecorder

Step 3 — Export
  └── User clicks "Stop & Download" in the RecordingOverlay.
      ├── useRecorder().stopRecording() finalizes the MediaRecorder
      ├── Blob chunks are assembled into a single file
      ├── A temporary object URL is created and an <a download> is triggered
      ├── File saves to disk as a .webm (Chromium) or .ogg (Firefox)
      └── RecordingOverlay dismisses; status bar confirms "Set saved."
```

> **Format note:** The original spec references `.wav` but the Web Audio `MediaRecorder` API does not natively produce WAV output in browsers — it records to `.webm` (Opus codec) on Chromium and `.ogg` on Firefox. A V2 improvement could add a client-side WebAssembly encoder (e.g., `ffmpeg.wasm`) to transcode to WAV/MP3 post-capture, but this is out of scope for V1. The status bar and export UI should label the file format accurately based on `MediaRecorder.mimeType` rather than hardcoding `.wav`.