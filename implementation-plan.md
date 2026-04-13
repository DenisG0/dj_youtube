# 🛠️ DJ Suite — Implementation Plan

> This document details the exact files to be created in each phase, what each file does, and why it exists. No code is written here — this is the blueprint before the build.

---

## Project Structure Overview

```
dj-suite/
├── public/
├── src/
│   ├── assets/
│   ├── components/
│   │   ├── deck/
│   │   ├── library/
│   │   ├── mixer/
│   │   └── studio/
│   ├── composables/
│   ├── services/
│   ├── stores/
│   ├── router/
│   ├── App.vue
│   └── main.js
├── supabase/
│   └── migrations/
├── .env.example
├── vite.config.js
└── package.json
```

---

## Phase 1: The Engine (Audio Logic)

**Goal:** Establish the Web Audio API foundation — device permissions, output routing, and stereo panning — before any UI or YouTube integration is layered on top. Everything in later phases depends on this working correctly.

---

### `src/composables/usePermissions.js`

**What it is:** A Vue composable that wraps the browser's `getUserMedia` and `enumerateDevices` permission flow.

**Why it exists:** Browsers require a `getUserMedia` call (even a dummy one) before `enumerateDevices()` returns human-readable device labels. Without this step, the Device Manager only sees anonymous device IDs like `"default"` and `"communications"` — useless for letting the user pick their headphone output.

**What it exposes:**
- `requestPermission()` — triggers the permission prompt; resolves once the user grants or denies
- `permissionGranted` (ref) — reactive boolean the UI can watch to show/hide device controls
- `permissionError` (ref) — holds any error message if the user denies or the browser rejects the request

---

### `src/composables/useDeviceManager.js`

**What it is:** A Vue composable that maintains a reactive list of available audio output devices.

**Why it exists:** This is the backbone of the Cue (headphone) monitoring feature. The DJ needs to route Deck A/B to the Master output (speakers) and the Cue channel to a separate device (headphones via the splitter). This composable provides the list of devices to choose from and keeps it updated if devices are plugged/unplugged mid-session.

**What it exposes:**
- `outputDevices` (ref) — reactive array of `{ deviceId, label }` objects
- `selectedMasterDevice` (ref) — the device ID chosen for master output
- `selectedCueDevice` (ref) — the device ID chosen for cue/headphone output
- `refreshDevices()` — re-calls `enumerateDevices()` and updates the list (called on `devicechange` events)

**Depends on:** `usePermissions.js` — must be called after permission is granted, otherwise labels are empty.

---

### `src/composables/useAudioEngine.js`

**What it is:** The central Web Audio API composable. Owns the `AudioContext`, creates and connects the node graph, and exposes controls for panning, gain, and output routing.

**Why it exists:** All audio manipulation — crossfader, mono-split panning, deck volume, cue send — flows through this single composable. Centralizing it here means the YouTube player components, the crossfader UI, and the recorder all talk to one shared audio graph rather than creating competing contexts.

**Audio node graph it constructs:**
```
[Deck A Source] → [GainNode: deckAGain] → [StereoPannerNode: deckAPanner] ─┐
                                                                              ├→ [GainNode: masterGain] → [AudioDestination: speakers]
[Deck B Source] → [GainNode: deckBGain] → [StereoPannerNode: deckBPanner] ─┘
                                                                              └→ [GainNode: cueGain]    → [AudioDestination: headphones (setSinkId)]
```

**What it exposes:**
- `audioContext` — the shared `AudioContext` instance
- `connectDeckSource(deckId, mediaElement)` — connects a `<audio>` or YouTube media stream into the graph
- `setCrossfader(value)` — 0–1 float; adjusts `deckAGain` and `deckBGain` inversely
- `setMonoSplit(enabled)` — toggles the "Hosa mode"; when `true`, hard-pans A to -1 (left) and B to +1 (right); when `false`, both panners return to center
- `setDeckVolume(deckId, value)` — per-deck volume trim
- `masterGainNode` — exposed for the MediaRecorder in Phase 4 to tap into
- `setCueOutput(deviceId)` — calls `setSinkId` on the cue destination node

---

### `src/composables/useTapBpm.js`

**What it is:** A composable that implements manual Tap BPM detection and applies the result as a playback rate adjustment to the opposing deck.

**Why it exists:** The Sync button must be functional from MVP. Without BPM analysis (which arrives in V2), the user taps the beat of the currently playing track. The composable calculates the average interval between taps, derives a BPM, compares it to the target deck's BPM estimate (stored in the track metadata), and sets `playbackRate` on the YouTube player accordingly.

**What it exposes:**
- `tap()` — call on each button press; records a timestamp
- `bpm` (ref) — reactive computed BPM from the last N taps (rolling average of last 8)
- `applySync(targetDeck)` — given a target deck's known or estimated BPM, computes the playback rate ratio and calls `setPlaybackRate()` on that deck's player instance
- `reset()` — clears tap history
- `syncMode` (ref) — `'tap'` in MVP/V1, will become `'auto'` in V2 when BPM analysis is added; the UI reads this to label the button correctly (`TAP SYNC` vs `AUTO SYNC`)

---

## Phase 2: The Player (YouTube Integration)

**Goal:** Wrap the YouTube IFrame Player API into Vue-idiomatic components and composables, and build the search service that populates the library.

---

### `src/components/deck/YouTubePlayer.vue`

**What it is:** A Vue component that encapsulates a single YouTube IFrame player instance.

**Why it exists:** The YouTube IFrame API is imperative and callback-driven — the opposite of Vue's declarative model. This component acts as the adapter layer: it creates the player on mount, listens to YouTube's event callbacks (`onReady`, `onStateChange`, `onError`), and translates them into Vue emits and reactive state that the rest of the app can consume cleanly.

**Props:**
- `videoId` — the YouTube video ID to load
- `deckId` — `'A'` or `'B'`; used to identify which audio engine channel to connect

**Emits:**
- `player-ready` — fired when the IFrame API signals `onReady`; passes the player instance up
- `state-change` — fired on play/pause/end; passes the new state constant
- `error` — passes YouTube error codes up for the UI to display

**Internal behavior:**
- On `player-ready`, calls `useAudioEngine().connectDeckSource(deckId, playerInstance)` to patch the player's audio output into the Web Audio graph
- Keeps a local `playerInstance` ref so parent components can call `play()`, `pause()`, `seekTo()`, `setPlaybackRate()` via a `defineExpose()`

---

### `src/composables/useYouTubePlayer.js`

**What it is:** A composable that manages the YouTube IFrame API script injection and player lifecycle.

**Why it exists:** The YouTube IFrame API requires a global `window.YT` object loaded from an external script. This composable ensures that script is loaded exactly once (even if multiple deck components mount), exposes a `createPlayer()` factory, and handles the `window.onYouTubeIframeAPIReady` callback in a Promise-friendly way.

**What it exposes:**
- `isApiReady` (ref) — reactive boolean; `true` once `window.YT.Player` is available
- `createPlayer(elementId, options)` — returns a Promise that resolves with the player instance once `onReady` fires

---

### `src/services/youtubeSearch.js`

**What it is:** A plain JavaScript service module (not a composable) that wraps the YouTube Data API v3 `search` endpoint.

**Why it exists:** Search is a pure async data-fetching operation with no reactive state of its own — it belongs in a service, not a composable. The composable layer (`useLibrary.js` in Phase 3) will call this service and manage the reactive state around the results.

**Functions it exports:**
- `searchVideos(query)` — calls `v3/search` with `type=video`; returns an array of `{ videoId, title, duration, thumbnail }` objects
- `searchPlaylists(query)` — calls `v3/search` with `type=playlist`; returns an array of `{ playlistId, title, itemCount, thumbnail }` objects
- `search(query)` — calls both above in parallel and returns `{ videos, playlists }` combined

**Environment dependency:** Reads `VITE_YOUTUBE_API_KEY` from `.env`.

---

### `src/composables/useDeckState.js`

**What it is:** A composable that owns all reactive state for a single deck — the currently loaded track, playback state, volume, BPM estimate, and sync status.

**Why it exists:** The YouTube player component is intentionally thin — it only knows how to talk to the IFrame API. This composable is the source of truth for what a deck *is doing* at any moment. It bridges the YouTube player's imperative callbacks (via emits from `YouTubePlayer.vue`) with the reactive Vue UI, and it coordinates with `useAudioEngine` for volume/panning and `useTapBpm` for sync.

**What it exposes:**
- `track` (ref) — the currently loaded `Track` object (`{ videoId, title, duration, bpmEstimate }`)
- `isPlaying` (ref), `currentTime` (ref), `duration` (ref)
- `volume` (ref) — synced to `useAudioEngine`'s deck gain
- `playbackRate` (ref) — set by `useTapBpm.applySync()`
- `loadTrack(track)` — loads a new video into the player
- `play()`, `pause()`, `seek(seconds)`

---

## Phase 3: The Library (Persistence)

**Goal:** Add Supabase-backed crate storage, YouTube playlist expansion, and the drag-and-drop UI for loading tracks onto decks.

---

### `supabase/migrations/001_initial_schema.sql`

**What it is:** The initial Supabase database migration defining all tables, relationships, and Row-Level Security policies.

**Why it exists:** Supabase migrations are the authoritative definition of the database schema. Storing this as a versioned migration file (rather than manual console edits) means the schema is reproducible, reviewable in Git, and deployable to any environment.

**Tables it defines:**

`users` — managed by Supabase Auth; extended with an `audio_settings` JSONB column for panning preferences and default device label.

`crates`:
- `id` uuid PK
- `user_id` uuid FK → `auth.users` (RLS: users can only select/insert/update/delete their own rows)
- `title` text
- `created_at` timestamptz

`tracks`:
- `youtube_id` text PK
- `title` text
- `duration_seconds` integer
- `bpm_estimate` float (nullable; populated in V2)
- `source_type` text — `'video'` or `'playlist'`

`crate_tracks` (join table):
- `crate_id` uuid FK → `crates`
- `youtube_id` text FK → `tracks`
- `position` integer — track order within the crate
- Composite PK: `(crate_id, youtube_id)`

**RLS policies it defines:**
- `crates`: `SELECT/INSERT/UPDATE/DELETE` where `user_id = auth.uid()`
- `crate_tracks`: inherits access via crate ownership
- `tracks`: `SELECT` public; `INSERT` for any authenticated user (tracks are shared metadata)

---

### `src/services/supabase.js`

**What it is:** The Supabase client singleton, initialized with the project URL and anon key from environment variables.

**Why it exists:** Centralizing client creation ensures every service and composable shares the same authenticated instance. It also makes swapping the Supabase project (e.g., staging vs. production) a single `.env` change.

**Exports:** The configured `supabase` client object.

**Environment dependency:** Reads `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY` from `.env`.

---

### `src/services/authService.js`

**What it is:** A service module wrapping Supabase Auth operations.

**Why it exists:** Auth is a distinct concern from data persistence. Isolating it here keeps `supabase.js` clean and gives the auth store (`useAuthStore.js`) a clean API to call rather than directly invoking Supabase auth methods throughout the codebase.

**Functions it exports:**
- `signInWithGoogle()` — initiates the Supabase Google OAuth flow
- `signOut()` — clears the session
- `getSession()` — returns the current session if one exists
- `onAuthStateChange(callback)` — subscribes to session changes; used by the auth store on app init

---

### `src/stores/useAuthStore.js`

**What it is:** A Pinia store that holds the authenticated user's session and exposes auth actions to the rest of the app.

**Why it exists:** Auth state needs to be globally accessible — the Deck UI, Library, and Recorder all need to know if a user is logged in (e.g., to enable Save to Crate). A Pinia store is the right place for app-wide reactive state. It calls `authService.onAuthStateChange()` on init to keep in sync with Supabase's session.

**State it holds:** `user` (ref), `session` (ref), `isLoggedIn` (computed)

**Actions:** `login()`, `logout()`, delegates to `authService.js`

---

### `src/composables/useCrates.js`

**What it is:** A composable that handles all crate CRUD operations against Supabase.

**Why it exists:** Components shouldn't talk to Supabase directly. This composable gives the Library UI a clean, reactive interface: load crates, create a new one, add tracks, remove tracks, and reorder them.

**What it exposes:**
- `crates` (ref) — reactive array of the user's crates with their tracks
- `loadCrates()` — fetches from Supabase on mount
- `createCrate(title)` — inserts a new crate
- `addTrackToCrate(crateId, track)` — upserts the track into `tracks`, then inserts into `crate_tracks`
- `removeTrackFromCrate(crateId, youtubeId)`
- `reorderTrack(crateId, youtubeId, newPosition)` — updates `position` in `crate_tracks`

---

### `src/services/playlistImporter.js`

**What it is:** A service that takes a YouTube `playlistId`, calls the YouTube Data API `playlistItems` endpoint (paginated), and returns a flat array of individual track objects.

**Why it exists:** The search service returns a playlist as a single item. To bulk-import it into a crate, each item in the playlist needs to be fetched individually and expanded. This is paginated (YouTube returns max 50 items per page), so the importer handles the `nextPageToken` loop and assembles the full track list before returning.

**Functions it exports:**
- `expandPlaylist(playlistId)` — returns a Promise resolving to `Track[]`

---

### `src/components/library/LibraryPanel.vue`

**What it is:** The main library UI component — search bar, results list, crate list, and the drag source for tracks.

**Why it exists:** This is where the user discovers and organizes music. It ties together the search service, crate composable, and drag-and-drop logic into a single panel.

**Key behaviors:**
- Calls `youtubeSearch.search(query)` on input and renders results grouped by videos and playlists
- Playlist results show an "Import to Crate" button that calls `playlistImporter.expandPlaylist()` then `useCrates.addTrackToCrate()` for each result
- Each track row is a drag source (using the HTML5 Drag and Drop API); it sets `dataTransfer` with the serialized `Track` object

---

### `src/components/deck/DeckDropZone.vue`

**What it is:** A drop target component rendered within each deck that accepts dragged tracks from the Library.

**Why it exists:** Separating the drop zone from the deck UI keeps concerns clean. When a track is dropped, this component emits a `track-loaded` event with the `Track` payload, which the parent deck component uses to call `useDeckState.loadTrack()`.

---

## Phase 4: The Studio (Exporting)

**Goal:** Add real-time recording of the master mix output and a clean export UI.

---

### `src/composables/useRecorder.js`

**What it is:** A composable that wraps the browser `MediaRecorder` API and taps into the Web Audio graph's `masterGainNode` to capture the final mixed output.

**Why it exists:** Recording must happen at the audio graph level — not from the screen or microphone — to capture a clean mix of both decks as the user hears them. `useAudioEngine` exposes `masterGainNode` for exactly this purpose. A `MediaStreamDestinationNode` is connected to that gain node, and `MediaRecorder` records from the resulting stream.

**What it exposes:**
- `isRecording` (ref) — reactive boolean; drives the UI overlay
- `recordingDuration` (ref) — elapsed seconds; ticked by a `setInterval` while recording
- `startRecording()` — creates the `MediaStreamDestinationNode`, connects it to `masterGainNode`, starts `MediaRecorder`, and begins the duration timer
- `stopRecording()` — stops `MediaRecorder`, collects the `Blob` chunks, and triggers `downloadRecording()`
- `downloadRecording()` — creates a temporary object URL from the recorded `Blob` and programmatically clicks an `<a download>` tag to save the file as a `.webm` (or `.ogg`) to disk

---

### `src/components/studio/RecordingOverlay.vue`

**What it is:** A UI overlay component that appears when recording is active.

**Why it exists:** Recording is a distinct mode that should be clearly communicated to the user at all times. The overlay ensures the user never forgets they're recording and provides the one-click stop-and-download action.

**What it displays:**
- A pulsing red `● REC` indicator
- A live elapsed timer (driven by `useRecorder().recordingDuration`)
- A "Stop & Download" button that calls `useRecorder().stopRecording()`

**It does not cover the entire screen** — it renders as a fixed banner or corner widget so the DJ can continue mixing while recording.

---

### `src/components/studio/RecordButton.vue`

**What it is:** The button in the main toolbar that initiates recording.

**Why it exists:** Separating the start button from the overlay component means the trigger lives near the master output controls (where it semantically belongs) while the active-recording feedback appears as an overlay. This keeps the recording concern composable across the layout.

**Behavior:**
- Disabled if `useRecorder().isRecording` is already `true`
- On click: calls `useRecorder().startRecording()` and sets the overlay visible

---

## Cross-Cutting Files

These files are created once and support all phases.

---

### `.env.example`

**What it is:** A template listing all required environment variables with placeholder values.

**Why it exists:** Documents the exact keys needed to run the project without committing secrets to source control. Developers copy this to `.env` and fill in real values.

**Keys it documents:**
```
VITE_YOUTUBE_API_KEY=
VITE_SUPABASE_URL=
VITE_SUPABASE_ANON_KEY=
```

---

### `vite.config.js`

**What it is:** The Vite build configuration.

**Why it exists:** Needed to configure Vue plugin support, path aliases (`@/` → `src/`), and any dev-server HTTPS settings (required for `setSinkId` to work in development — hardware device access requires a secure context even locally).

---

### `src/router/index.js`

**What it is:** The Vue Router configuration.

**Why it exists:** Even as a primarily single-page app, routing is needed to handle the Supabase OAuth redirect (Google sends the user back to a callback URL after login). The router defines this callback route and guards any authenticated-only views (crate library).

**Routes:**
- `/` — Main DJ view (always accessible)
- `/auth/callback` — Supabase OAuth landing page; reads the session from the URL hash and redirects to `/`

---

### `src/stores/useAppStore.js`

**What it is:** A Pinia store for global UI state that doesn't belong to any single component.

**Why it exists:** Some state — like whether the Library panel is open, which deck is in "Cue" mode, or the current status bar message — is needed by multiple unrelated components. A global store prevents prop-drilling and event-bus hacks.

**State it holds:**
- `statusMessage` (ref) — the one-line status bar text (e.g., `"Output: Headphones (USB) | ● REC"`)
- `libraryPanelOpen` (ref)
- `activeCueDeck` (ref) — `'A'`, `'B'`, or `null`