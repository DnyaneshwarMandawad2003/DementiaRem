# Project memory

## Product intent & audience

- Web app "Dementia Care Brain Games" for people living with dementia (plus their caregivers/supporters).
- Core features: 8 games, profile dashboard with progress tracking, support resources section, scientific research documentation.
- Auth is optional, not a gate: anonymous visitors can play all games immediately; sign-in unlocks only private features (progress dashboard, saved progress).
- Game roster (all with real, distinct gameplay): Picture Pair Match (memory card flip — match two identical cards, 30 levels, 3x3→9x9), Gentle Word Search (tap pictured word's letters in order, 3–7 letters), Color & Shape Sequence (watch pattern, rebuild it, 2–6 shapes), Everyday Category Sort (sort items into 2–4 baskets), Spot the Different Tile (odd-one-out in 4/9/16 grids), Familiar Phrase Builder (tap word tiles in order), Number Path Order (tap 1–5/1–10/1–15 ascending), Daily Routine Sequencer (order daily steps).

## Brand personality & voice

- Name applied consistently across header, footer, profile, research section, and browser tab title.
- Tone inferred: warm, accessible, trustworthy — blends playfulness with clinical credibility.

## Visual design & UX direction

- Built with Vite + React, Tailwind CSS, lucide-react icons, `@/` path alias (global instructions live in `.bolt/prompt`).
- Game library cards each carry distinct theme artwork matching their content (animals, word tiles, geometric shapes, household objects, patterns, phrases, numbers, daily routines).
- Games play inside a large in-page square play box. Box embeds the game's artwork so play mode stays visually connected to its library card, overlaid with title and level indicator.
- Per-game shared UI: live stats bar (correct answers, attempts, hints), gentle sound effects, spoken instructions/hints, encouraging feedback animations, completion screen with round score.
- Touch-friendly choices and progress indicators throughout; emphasis on readability and simplicity; compact layout keeps site name legible in header/footer.
- Auth flow: dedicated sign-in/registration screen; small loading animation during auth/state loads; sign-out control in header.
- Anonymous mode hides (rather than disables) private facilities: progress dashboard and saved-progress UI removed from navigation; games, support, and research remain fully available.
- When Supabase is unavailable: app runs in "guest mode" — sign-in hidden, games fully playable, round scores shown on screen for the session only.

## Decisions, constraints & rationale

- Game artwork is the source of truth for each game's visuals, reused from library card into the play box for continuity.
- Generic multiple-choice game engine replaced with bespoke gameplay per game.
- Picture Pair Match rule changed: originally paired "go-together" items (cat/kitten, key/lock); now classic memory matching of two **identical** cards (cat/cat, dog/dog). All other mechanics preserved: 30 levels with growing boards (3x3→9x9, milestones at 1/6/12/18/24/30), sunshine bonus card on odd-sized boards, start-of-round peek, hints, spoken instructions, encouragement, level picker ("Level X of 30" + board size) with last-played level remembered, cards scale for dense boards and phone screens. Instructions (spoken + on-screen under level picker) updated to say "find two identical cards". Card bank previously held 45 distinct go-together pairs — identical-card matching may need revisiting of that bank (each card image must appear twice per round).
- Three difficulty presets per game map into Picture Pair Match's level system (Gentle/Steady/Bright start at levels 1/11/21).
- Auth architecture: private per-account progress table; legacy shared demo progress preserved untouched. All progress reads/writes scoped to the signed-in account.
- Anonymous users must not trigger protected-data requests; signing out closes the sign-in panel; completed rounds auto-save to signed-in player's progress; registration name shown throughout profile experience.
- App must not crash on startup when Supabase env vars are absent: runtime detection degrades gracefully to guest mode; sign-in and saved progress auto-restore when connection is active.
- Avoid dependency additions for UI themes/icons unless necessary (per `.bolt/prompt`).

## Open questions & assumptions

- Assumed dashboard, resources, and research docs remain scaffolded; their design details are not yet in memory.
- Unconfirmed: whether the Picture Pair Match card bank should be rebuilt as duplicated single images (deck of identical pairs) now that matching is identical-card based, and how the 45-pair bank maps to it.
- Unconfirmed: dementia-specific accessibility requirements; whether spoken instructions cover all languages/voice quality needs.
- Unconfirmed: whether anonymous progress should persist locally (e.g. localStorage) or be discarded; currently session-only in guest mode.
- No password-reset or account-recovery flow discussed yet.
- Unclear whether anonymous users should be prompted to sign in after an engagement threshold.
- Unconfirmed: whether difficulty levels should carry distinct themes/artwork, and whether sounds (Web Audio vs. files) need tuning.
- Unconfirmed: whether other games should get expanded 30-level progressions like Picture Pair Match, and how level progress maps to dashboard stats.