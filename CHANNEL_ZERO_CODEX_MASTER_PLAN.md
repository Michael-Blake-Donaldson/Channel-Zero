# CHANNEL ZERO — Master Engineering & Product Specification

**Status:** Implementation brief for Codex  
**Target:** Windows-first, offline-first desktop application  
**Budget:** $0 in additional required software, API, hosting, or service fees  
**Product:** Infinite fictional television from a persistent simulated universe  
**Release target:** A complete, installable, polished single-user application, not a prototype.

## 1. Mission and instructions to Codex

Build CHANNEL ZERO: an interactive television receiver capable of tuning into continuously scheduled fictional channels. Each channel has an original identity, presenters, programming, sound, motion graphics and stories sourced from a coherent simulated world. The experience should feel like discovering an alternate universe's television network, not navigating a dashboard or watching a text generator.

Treat this document as the primary product specification. Inspect the repository before changing anything. Preserve existing user work. If the repository is empty, initialize it. If requirements conflict, prioritize security, data integrity, offline operation, correctness, and then polish. Record material technical decisions in architecture decision records (ADRs). Do not silently remove features to make a phase pass.

### Mandatory engineering behavior

- Pay exceptional attention to detail in functionality, visuals, sound, animation, copy, accessibility, architecture and failure handling. Review actual application behavior rather than assuming code that compiles is correct.
- Implement in small, independently testable increments. Commit multiple times **within every phase**, not merely at phase boundaries. Each commit should represent one cohesive, working change. Aim for 2–6 or more meaningful commits per phase; split further when needed. Do not manufacture empty commits or bundle unrelated work.
- Run relevant tests, lint and type checks before each commit. Never claim a check passed unless it was actually run. Record unavailable checks and blockers explicitly. Fix regressions before proceeding.
- Use professional engineering practices: strict types, small cohesive modules, explicit contracts, dependency inversion where justified, composition over unnecessary inheritance, clear error handling, deterministic tests, data migrations, and no premature abstractions.
- Comment appropriately: explain why an algorithm, invariant, security boundary, performance tradeoff or unusual workaround exists. Document public APIs, non-obvious units and timing semantics. Do not narrate obvious code, add misleading comments, or leave stale comments. Keep comments and documentation synchronized with implementation.
- No fake implementations, inert buttons, TODO-only features, fabricated test results, hardcoded sample output presented as live content, or catch-all exceptions that hide failures. Test fixtures are welcome but must be clearly isolated from production behavior.
- Never use paid services, billing accounts, required API keys, trial-dependent tools or cloud-only features. Do not add a paid dependency even as a temporary shortcut. Optional local AI must never be necessary for core use.
- Do not push, publish releases, change remote settings, rewrite history, force-push, delete user work, or install system-wide software without explicit authorization. Local commits are required. Do not commit secrets, private files, generated caches, voice models or build artifacts unless an explicitly reviewed distribution strategy requires them.
- Continue through phases in order, using actual evidence to close gates. If execution limits interrupt work, leave a clean checkpoint and update progress documentation with exact remaining tasks. Resume from the first incomplete acceptance criterion, not from scratch.

## 2. Product scope and experience

### 2.1 Core loop

Launch → choose or create a fictional universe → power on television → tune channels → encounter programming already in progress → discover recurring people, places and events → consult the program guide or archive → optionally customize channels and worlds → resume later with continuity intact.

The default experience must be compelling without configuring AI, importing assets or connecting to the internet. Include an original ready-to-watch starter universe. The TV is the focal point. A remote control and unobtrusive settings support the experience; engineering panels are optional tools, not the default home screen.

### 2.2 Visual direction

Original retro cable television identity: 1980s–1990s analog design by default, with optional early digital and modern styles. Use deliberate typography, restrained color, broadcast-safe margins, textured surfaces, physical controls, distinct station graphics and carefully timed transitions. Avoid generic SaaS dashboards, excessive rounded cards, random gradients and placeholder-looking geometry. Every channel needs a distinct visual language.

Create reusable vector illustrations, modular 2D presenters, procedural landscapes, original logos, fictional product illustrations, maps and broadcast motion graphics. Character artwork must be coherent, with recognizable silhouettes, consistent proportions, wardrobe and expression systems. Use simple stylized illustrations rather than promising photorealism. No Blender or manually sculpted models required.

### 2.3 Release scope

Required: persistent worlds, at least 15 distinct channel types listed below, procedural scripts, working local speech option and accessible captions, continuous simulated scheduling, channel switching into current programs, station identities, weather/economy/sports simulation, optional horror, custom channel editor, program guide, archive, recording/export, time/era controls, settings, diagnostics, installation and documentation.

Out of scope for v1: cloud accounts, online multiplayer, public live streaming, real news feeds, real emergency signals, real-person impersonation, photorealistic generated video, mobile clients, paid app stores. Cross-platform support is desirable but Windows is the tested release target. Do not market untested platforms as supported.

## 3. Zero-cost technology and licensing

| Layer | Recommended choice | Notes |
|---|---|---|
| Desktop | Electron + Electron Forge or equivalent free packaging | Renderer sandboxed; Windows installer and portable build if practical |
| UI | React, TypeScript, Vite | Strict TypeScript, CSS design tokens |
| Rendering | PixiJS, SVG, custom shaders | Pin compatible versions; support reduced effects and software fallback |
| Simulation/API | Python, FastAPI, Pydantic | Local authenticated IPC or loopback HTTP/WebSocket only |
| Persistence | SQLite, SQLAlchemy, Alembic | Local files, transactions, migration tests |
| Audio | Web Audio API, local generated audio | Mixer, compressor, captions, speech synchronization |
| Speech | Piper as optional local adapter; system TTS fallback | Review engine and individual voice licenses; do not bundle incompatible artifacts |
| Local AI | Optional Ollama adapter | Disabled by default; use downloaded compatible models; no cloud endpoints |
| Export | FFmpeg or supported local browser recording | Review actual build/license, codecs and redistribution obligations |
| Testing | pytest, Ruff, mypy or equivalent, Vitest, Playwright | Electron integration tests; deterministic clocks |
| CI | GitHub Actions within free allowances or local scripts | Local builds always available; no required paid CI usage |

Verify current upstream installation and licensing documentation during implementation. Pin versions in lockfiles; do not blindly use latest. Favor permissive dependencies. Record SPDX identifiers, upstream URLs, attribution, redistribution conditions and asset provenance in `THIRD_PARTY_NOTICES.md` and `licenses/`. Piper licensing varies by implementation and voice; do not assume a model is redistributable. If distribution is unclear, provide a user-installed local adapter and a fully functional system speech fallback. Verify availability and offline behavior of system voices on Windows. Provide captions even when speech cannot start.

No mandatory downloads after setup. Installer must contain the core runtime or offer a documented free setup path; do not require end users to install developer tooling for normal use. No telemetry, advertising or external requests by default. Existing computer, electricity, disk space and internet for initial downloads are assumed. Unsigned Windows builds can trigger SmartScreen warnings; do not weaken OS protections or pretend signing is free. No paid signing certificate is required for the initial personal release.

## 4. Architecture

Use an event-driven modular monolith with an Electron desktop shell and a local Python service. Avoid microservices and distributed infrastructure. Keep authoritative simulation state in Python and presentation state in the renderer. A renderer crash must not corrupt the universe.

```text
Electron main process (lifecycle, privileged operations, packaging)
  ├─ restricted preload bridge → React UI / PixiJS renderer / audio mixer
  └─ supervised Python service (private local transport)
        ├─ universe simulation + deterministic RNG
        ├─ event store + projections + repositories
        ├─ content generators + validation
        ├─ programming scheduler + virtual clock
        ├─ speech/AI adapters + bounded job queue
        └─ SQLite database + local asset/cache storage
```

Prefer typed IPC for privileged operations. If using HTTP/WebSocket, bind to 127.0.0.1 only, use an ephemeral port and per-launch cryptographically random session credential, restrict origins, enforce authentication on every endpoint including WebSocket upgrades, and keep the credential out of renderer logs and persistent storage. Electron main should broker requests where feasible. Avoid exposing an unauthenticated local service. Never bind to all interfaces by default. Add an ADR justifying transport and trust boundaries.

### 4.1 Suggested repository

```text
channel-zero/
  AGENTS.md
  README.md
  LICENSE
  THIRD_PARTY_NOTICES.md
  CHANGELOG.md
  docs/
    architecture.md
    product.md
    threat-model.md
    data-model.md
    broadcast-protocol.md
    art-direction.md
    audio-direction.md
    testing.md
    release.md
    progress.md
    adr/
  apps/desktop/
    src/main/           # lifecycle, service supervisor, trusted IPC
    src/preload/        # narrow typed bridge
    src/renderer/
      app/              # routing and composition
      features/         # TV, guide, archive, studio, settings
      broadcast/        # scene runtime, timeline, renderer registry
      graphics/         # assets, shaders, procedural drawing
      audio/            # clock, mixer, speech playback
      components/       # accessible shared UI
      styles/           # design tokens and themes
    tests/
  backend/
    pyproject.toml
    src/channel_zero/
      domain/           # entities, rules, events, value objects
      application/      # use cases, scheduler, orchestration
      simulation/       # weather, economy, citizens, sports
      content/          # scripts, channel generators, validation
      infrastructure/   # SQLite, caches, adapters, files
      api/              # typed transport and error mapping
    migrations/
    tests/
  packages/contracts/   # versioned JSON schemas, generated TS types
  content/              # original data packs, templates, channel definitions
  assets/               # original/licensed SVG, audio, fonts, attribution
  tools/                # reproducible asset generation and dev scripts
  scripts/              # setup, verify, package, smoke test
  licenses/
  .github/workflows/
```

Adjust only with documented rationale. Domain modules must not depend on FastAPI, SQLite, Electron or renderer code. Infrastructure implements domain/application interfaces. Avoid generic manager classes that own unrelated responsibilities.

### 4.2 Contracts and data flow

Define versioned JSON schemas for universe snapshots, world events, channel definitions, scheduled programs, broadcast segments, scenes, captions, audio cues, asset references and errors. Generate or validate TypeScript contracts from the same source used by Python. Reject unknown executable behavior. Enforce limits on arrays, strings, duration, nesting and payload size. Use discriminated unions for scene types. All IDs stable; timestamps use UTC ISO 8601 or explicit integer simulation ticks; document units.

Example broadcast payload (illustrative, not hardcoded production data):

```json
{
  "schemaVersion": 1,
  "programId": "program-001",
  "channelId": "zero-news",
  "startTick": 12000,
  "durationMs": 120000,
  "segments": [
    {
      "kind": "news_anchor",
      "startMs": 0,
      "durationMs": 18000,
      "eventIds": ["event-123"],
      "presenterId": "person-42",
      "headline": "Unusual fog delays ferries",
      "speech": [{"speakerId":"person-42","text":"Good evening.","startMs":1000}],
      "visualPreset": "news-evening-v1"
    }
  ]
}
```

Scene instructions are data, never arbitrary JavaScript, HTML, shell commands, shader source or filesystem paths from an imported pack. Validate all references and time bounds. Renderers consume scene data via a registered allowlist.

## 5. World simulation and persistence

### 5.1 Entities

Universe (seed, schema version, era, clock policy); region/city (coordinates, population, climate, institutions); person (stable ID, fictional name, occupation, voice profile, relationships, life history); company (industry, products, finances, reputation); product (price, claims, fictional brand); team, athlete and fixture; location and venue; weather state; event; network and channel; show and episode; schedule entry; segment and script; archive record; user settings and custom content pack.

Use relational foreign keys and unique constraints where appropriate. Store structured JSON only where justified by variable schema. Index time-range queries, universe IDs, event types and channel schedule lookups. Keep worlds isolated. SQLite WAL if supported by chosen deployment; enforce foreign keys and use bounded transactions. Test concurrent readers and single-writer behavior. Use migrations, not ad hoc schema changes.

### 5.2 Determinism and simulation

Use an explicit seeded RNG per subsystem, deriving stable seeds from universe seed + subsystem + tick/event ID; never rely on Python's process-randomized hash. Persist RNG state or deterministic inputs. Define fixed simulation ticks and separate virtual time from wall clock. Use integer units for monetary values and durations. Avoid order-dependent iteration where reproducibility matters. Same seed + same actions + same engine/content version should produce the same state and events. Optional AI output is cached and marked nondeterministic; replay uses saved output.

Build bounded event rules: weather evolves seasonally; businesses create products, compete, hire, merge or fail; people develop careers and relationships; sports fixtures resolve with consistent results; institutions issue announcements; fictional discoveries and accidents create news. Horror events are optional, separately tagged and governed by a gradual tension model. Each event has cause, affected entities, severity, location, time, and provenance. Consequences create later events rather than independent contradictions.

Use event journal plus periodic snapshots or a documented equivalent. Transactions must atomically persist event and corresponding state change. Idempotent tick processing prevents duplicate events after interruption. Archive retention, pruning and compaction must preserve references and important historical summaries. Offer backup, restore and safe deletion of a universe with confirmation. Test corruption handling and migration from prior schemas. Never silently reset user data.

### 5.3 Clock and continuity

All channels advance on one virtual clock, including channels not being watched. Render and synthesize only the selected channel plus bounded prefetch, not fifteen simultaneous videos. Use monotonic playback timing; wall-clock changes must not rewind an active show. On launch offer resume, bounded offline catch-up, or pause-while-closed. Default to bounded catch-up (e.g. configurable maximum 7 simulated days); summarize skipped events rather than generating every missed frame. Explicitly define behavior for speed changes, pause, time travel and archive playback. Historical viewing must not mutate live world state.

## 6. Broadcast generation and channel catalog

Every program derives facts from validated world state. Generator pipeline: select relevant events → choose format and cast → build structured script → validate facts and duration → create scene timeline and audio/caption cues → persist scheduled plan → render. Use weighted templates, grammar variations, callbacks to past events, personality traits, vocabulary by era, and repetition avoidance. Avoid random nonsense as the default. Never fabricate a real-world claim as a fictional broadcast without clear fictional labeling.

| Channel ID / original working brand | Required programming and scene types |
|---|---|
| 01 ZERO News | Headlines, anchors, field reports, tickers, interviews, corrections and follow-ups |
| 02 Atmosphere | Local forecasts, procedural geographic maps, radar-like animation, weather advisories, seasonal outlook |
| 03 After Midnight | Call-in conversations, strange interviews, late-night monologues, recurring hosts |
| 04 Exchange | Fictional markets, charts, company reports, business interviews, economic summaries |
| 05 Civic Access | Local events, community meetings, hobby shows, public announcements |
| 06 ShopSignal | Original commercials, product demonstrations, prices, jingles, fictional shopping segments |
| 07 Static FM | Original synthesized instrumental music, visualizers, DJ announcements, station IDs |
| 08 Casefile | Fictional mysteries, timelines, evidence boards, interviews, resolved and unresolved cases; non-graphic |
| 09 Archive | Historical documentaries, archival stills, timelines, narration |
| 10 Beyond Science | Fictional research and space discoveries, diagrams, explanatory motion graphics |
| 11 InkLoop | Procedural 2D cartoons with short narrative arcs, recurring characters, simple animation |
| 12 Dead Frequency | Optional analog horror, mysterious signals, unsettling transmissions; original warning graphics and tones |
| 13 Cinema Zero | Short stylized animated stories, establishing shots, dialogue, credits |
| 14 Stadium | Simulated games, scoreboard, play-by-play, highlights, league standings |
| 15 Meridian Public | Fictional institutional announcements, civic information, press conferences |

Names are provisional; check commercial name availability before public branding. Do not use actual network logos, protected assets, authentic emergency alert sounds, real official seals or real-person voice imitation. Persistent unobtrusive fictional indicator on all broadcasts; exported clips must retain a visible fictional label. Alerts must be clearly fictional, not mimic official alert layouts or tones. Horror setting off by default; content intensity controls, no rapid flashes by default.

### 6.1 Scheduling

Build schedule windows with no unintentional gaps or overlaps. Include station IDs, bumpers, commercials and program segments. Programs have start tick, end tick, recurrence rules, priority, era, rating/intensity and channel eligibility. Breaking news can interrupt according to rules; resume or reschedule interrupted shows consistently. Channel tuning resolves active program and offset using virtual clock; do not restart at zero. Cache upcoming plans and synthesize speech ahead of use. If content is unavailable, play an actual original fallback station ident or captioned program; no blank screen or fabricated data. Validate schedules over multi-day simulations.

### 6.2 Audio and animation timing

Use a shared timeline with cue offsets. Measure synthesized audio duration and reconcile scene/caption timings before committing a plan. For mid-program tuning seek to appropriate audio offset or start at the next safe cue with a brief transition. Prevent stale asynchronous audio from playing after channel changes using cancellation tokens/generation IDs. Mix dialogue, music, ambience and effects separately; normalize reasonable loudness, prevent clipping, allow independent volume, mute and captions. Mouth animation can follow amplitude envelope or available phoneme timing; avoid pretending basic amplitude animation is exact lip sync. Provide fallback when device or speech adapter fails. No copyrighted music by default; synthesize original motifs or import user-owned tracks locally with explicit consent.

## 7. UX and visual system

### Television receiver

Power on/off, channel up/down, numeric channel entry, last channel, volume/mute, full-screen, aspect ratio, remote control, guide, archive and settings. Keyboard shortcuts with discoverable labels and focus indicators; optional mouse wheel channel tuning; no hijacking system shortcuts. Channel change uses short static transition with reduced-motion alternative. Simulated CRT curvature, scanlines, chromatic aberration, noise and tracking are independently adjustable. Effects must not obscure captions or impair readability. TV styles: analog CRT, early digital cable and clean modern display. Preserve choice across sessions.

### Broadcast scenes

Implement scene registry with lifecycle `prepare`, `enter`, `update`, `seek`, `exit`, `dispose` or equivalent. Shared components for lower thirds, tickers, clocks, charts, maps, split screens, transitions, credits, title cards, station logos and presenters. Each channel gets distinct palette, typography, motion and audio signature. Use safe layout margins, measured text wrapping, scalable vectors and predictable z-order. Render at target logical resolution then scale to window; handle DPI, 4:3 and 16:9 without stretching. Caption layer remains readable outside CRT shader effects. Disable expensive effects on low-performance devices.

### Supporting screens

- Program guide: now/next, timeline, filtering, channel selection and keyboard navigation.
- Archive: search by date, channel, character, event and show; playback without mutating live state; favorites and deletion policies.
- World explorer: map, event timeline, character/company profiles, relationships and seed details; read-only by default.
- Channel studio: create/edit/duplicate/delete custom channels; choose logo, palette, formats, cast, schedule and intensity; preview changes; validate before save; built-in channels immutable unless cloned.
- Settings: visual/audio/accessibility, world clock, cache limits, local AI, voice, export, backup, diagnostics, restore defaults with confirmation.
- Onboarding: immediate starter world, optional seed/name, clear fiction notice, optional horror and effects, no account or external service setup.

### Accessibility and polish

Target WCAG 2.2 AA principles where applicable: keyboard operability, meaningful labels, focus management, contrast, text scaling, captions, reduced motion, no reliance on color alone, no strobing, meaningful status messages and accessible error recovery. Use original or appropriately licensed fonts. Test at 1280×720, 1920×1080 and high DPI, plus small supported window size. Establish a visual review checklist: alignment, typography, spacing, truncation, transitions, animation cadence, empty/loading/error states, coherent visuals, readable captions and consistent fictional labeling. Capture screenshots from actual builds, not mockups, as phase evidence.

## 8. Security, privacy and reliability requirements

Create a threat model before exposing a transport, import, export or optional AI feature. Include trust boundaries, assets, adversaries, attack paths, mitigations and residual risks. Treat all imported data, local model output, renderer messages, file names and database content as untrusted. Local-only does not mean secure.

| Risk | Required controls and verification |
|---|---|
| Renderer compromise | `nodeIntegration: false`, `contextIsolation: true`, sandbox enabled, restrictive CSP, deny unexpected navigation, new windows and permissions; no arbitrary shell access; narrow preload API; validate sender frame and payload |
| Local service access | Loopback-only private transport; ephemeral secret, authenticated routes, origin validation, payload limits, bounded request concurrency; no secret in URL or logs; test unauthenticated and cross-origin requests |
| Script injection | Render text as text; no `eval`, untrusted HTML, arbitrary CSS/shader code or dynamic imports from packs; validate against allowlisted schema; CSP without unnecessary unsafe directives |
| SQL injection | Parameterized queries/ORM bindings; no string-concatenated SQL from inputs; validated identifiers; constrained filter/sort options |
| Malicious packs | Schema version, size and count limits, file type validation by contents, ZIP traversal and decompression bomb protection if archive format supported, no executables or symlinks, extraction to isolated temp directory, atomic import |
| Filesystem abuse | Canonicalize paths, ensure containment in approved directories, reject traversal, Windows device names and unsafe links/reparse points; user-selected output path; avoid overwrite without consent; atomic writes |
| Command injection | Launch only allowlisted executables with argument arrays, `shell=False` or equivalent; validate paths and flags; never interpolate generated text into shell commands; process timeouts and termination |
| Local AI abuse | Allowlisted local endpoints, no model tools or filesystem privileges, structured output schema, strict length/time budgets, prompt/data separation, rejection and fallback on invalid output; never execute generated code |
| Denial of service | Bounded queue, request sizes, worker count, cache size, generation time, world tick catch-up, render complexity, disk quotas and cancellation; monitor resource usage |
| Data loss | Transactions, migration backups, integrity checks, atomic writes, recovery UI, tested backup/restore; avoid replacing existing data after failed load |
| Supply chain | Lockfiles, dependency review, vulnerability scanning, license inventory, SBOM when practical, pin GitHub Actions to reviewed SHAs, minimal CI permissions; never run unreviewed remote scripts |
| Privacy | No telemetry by default, no external endpoints or secrets in logs, user-controlled local data directory and deletion, opt-in diagnostics export with redaction |

Use OS-appropriate application data and cache directories, never the install directory for writable state. Do not request administrator privileges during normal operation. Secrets used for runtime authentication must come from cryptographically secure randomness, not the simulation seed. No custom cryptography. Do not disable TLS validation, browser sandboxing, CSP, antivirus or operating system safety features to make a feature work. Document how to report vulnerabilities. Security findings require severity, evidence, remediation and retest; no untriaged critical/high findings at release. Document residual risks and explicitly mark unverified checks.

## 9. Engineering conventions

- Python: typed public interfaces, explicit Pydantic models for boundaries, dataclasses/value objects where useful, context-managed resource lifetime, async only when beneficial, no mutable global world state. Use Ruff formatting/lint and mypy with documented exceptions.
- TypeScript: strict mode, avoid `any`, exhaustive discriminated unions, typed bridge, pure domain helpers, bounded state stores, lifecycle cleanup for subscriptions/audio/render resources. Use ESLint/Prettier or an equivalent coherent toolchain.
- Names: descriptive domain terminology, units in field names (`duration_ms`, `startTick`), consistent file naming, stable IDs separate from display names. Avoid unexplained magic constants; use named configuration with defaults and validated ranges.
- Errors: typed domain and transport errors, actionable UI text, no stack traces or secrets exposed to renderer; log structured context and preserve original causes. Distinguish retryable, invalid input, missing resource, cancellation and fatal corruption.
- Comments: document why, invariants and assumptions. Example: `# Commit the event and snapshot in one transaction so a crash cannot replay an already-applied tick.` Do not comment `# Increment count` above `count += 1`. Public interfaces need concise docstrings/JSDoc with units, side effects and errors where relevant.
- Keep dependencies minimal, prefer standard library where appropriate, avoid duplicated generators, abstractions justified by multiple consumers, no giant components or god objects. Review file size and complexity as signals, not rigid arbitrary thresholds.
- Version contracts and content packs. Maintain backward-compatible migrations or explicitly document unsupported versions and preserve data.
- Use formatters, linters and tests via reproducible repository scripts. Keep setup documented and deterministic. Do not suppress warnings globally or skip failing checks to get a green build.

## 10. Verification strategy

### Test layers

| Layer | Required examples |
|---|---|
| Unit | Seed derivation, deterministic RNG, weather/economy rules, scheduler interval math, script validation, clock offsets, audio cue boundaries, cache eviction, import validation |
| Property/invariant | No schedule overlap/gaps, no negative balances where prohibited, referential integrity, same seed yields same canonical snapshot, generated cue ranges within duration, bounded content sizes |
| Integration | SQLite migration and transactional rollback, restart/resume, backup/restore, API authentication, contract round trip, speech adapter failure, local AI invalid output, export cancellation |
| Renderer | Scene lifecycle, resize, missing assets, reduced motion, channel switching, stale audio rejection, keyboard navigation, captions and accessibility states |
| End-to-end | Launch clean install → tune channels → view guide → customize channel → restart → verify persistence → archive playback → export → offline run |
| Security | Unauthenticated endpoints, bad origins, malformed IPC payloads, traversal attempts, malicious pack, command-like filenames, oversized requests, navigation attempts, dependency scan |
| Performance | Long simulation, repeated channel changes, memory growth, CPU/GPU usage, frame timing, cache/disk limits, startup, generation latency |
| Manual | Actual video/audio inspection, typography, transition quality, voice intelligibility, coherent fictional events, installer behavior, accessibility and offline operation |

Set an initial target of >=85% line coverage for backend domain/scheduler and >=80% for critical frontend logic; do not game coverage or substitute it for meaningful assertions. Security-critical paths, migrations and deterministic simulation require explicit tests independent of percentages. Use fake clocks and fixed RNG seeds. Avoid sleeping in tests; inject clocks and await observable conditions. Use temporary databases and files. Keep fixtures original and small. Run tests in isolated temporary directories. Test failures intentionally, not just happy paths. Visual baselines should be generated from actual rendering and reviewed for meaningful changes. Never blindly update snapshots to hide regressions.

### Performance budgets (initial engineering targets, not achieved claims)

Measure on documented existing Windows hardware. Target 60 FPS on default scenes, graceful 30 FPS reduced-effects mode, <300 ms visual response to cached channel change, <2 s to meaningful content when cache misses (fallback allowed), <5 s cold launch on reasonable hardware, bounded memory and no sustained growth during a 60-minute session, configurable cache cap default 512 MiB, max two active renderer scene instances during transitions. Optional local AI not included in baseline latency; bound its time and use cached/procedural fallback. Record actual results and hardware; revise targets only with rationale, never claim unsupported benchmark numbers. Test minimized/background mode and sleep/resume.

### Verification commands

Establish root scripts or documented commands for setup, backend lint/typecheck/test, frontend lint/typecheck/test, integration, E2E, security scan, offline smoke test, package and release verification. Example names: `npm run verify`, `npm run test:e2e`, `npm run package:win`, `python -m pytest`, `python -m ruff check .`, `python -m mypy ...`. Exact paths and commands must match implemented repository. CI should use the same commands as local development. If tools cannot be installed or GUI cannot be run, record the specific limitation and leave the corresponding gate open.

## 11. Git and phase execution protocol

### Every phase (mandatory)

1. Inspect `git status`, current branch, recent commits, relevant source and `docs/progress.md`. Never overwrite unrelated uncommitted user changes. If not a Git repository, initialize only in the intended project root. Do not change global Git identity; if identity is unavailable, record blocker rather than inventing user identity.
2. Write a concise phase checklist with acceptance criteria and dependency risks. Identify the next smallest complete vertical increment.
3. Implement one cohesive change plus relevant tests and docs. Inspect diff for correctness, formatting, secrets, generated files, security implications and unrelated changes.
4. Run relevant checks. Stage explicit paths (avoid indiscriminate `git add .`), review staged diff, then commit. Use conventional commit style: `feat(scheduler): resolve channel offset from virtual clock`, `test(world): cover deterministic tick replay`, `fix(audio): cancel stale speech on tuning`, `docs(security): document local service boundary`.
5. Repeat steps 2–4 throughout the phase. Do not wait until all phase features are complete before the first commit. Each commit should leave the touched functionality coherent and tests passing, or clearly document an unavoidable environmental limitation. Do not knowingly commit broken production code.
6. At phase close run the full applicable verification suite, inspect actual app output, update documentation, append phase evidence and commit the final verification/documentation checkpoint if there is a meaningful change.
7. Update progress with commit hashes, checks and outcomes, screenshots/artifact paths, blockers, risks, and next increment. Do not fabricate evidence. Do not mark incomplete gates complete. No automatic push.

Suggested increments in each phase below are examples of commit granularity, not a ceiling. Reorder only to maintain independently working commits and document dependency decisions. Where a final docs commit would otherwise be empty, omit it; maintain progress in a meaningful subsequent commit. Use an ignored local session log if commit hashes would create recursive self-reference. Track previous commit hashes in progress; the final progress commit need not list its own hash.

## 12. Detailed implementation phases

### Phase 00 — Repository audit and engineering foundation

**Goal:** establish reproducible development and an honest baseline. Inspect existing files, hardware/OS constraints, available tools, Git state and installed versions. Create `AGENTS.md` summarizing mandatory instructions, ADRs for desktop architecture and transport, threat model, product scope, directory layout and free dependency policy. Initialize package manifests, lockfiles, Python environment setup, `.gitignore`, `.editorconfig`, formatters and basic CI/local verification scripts. Build a minimal Electron window and local Python health endpoint or IPC response with authenticated transport. No paid services.

**Commit increments:** `docs(project): establish product requirements and engineering rules`; `chore(repo): configure workspace and quality checks`; `feat(desktop): launch sandboxed application shell`; `feat(backend): establish supervised local service`; `test(security): verify initial trust boundaries`.

**Gate:** fresh documented setup works, lint/type checks and basic tests run, window and service lifecycle proven or GUI blocker recorded, Git clean except unrelated user changes, security design and dependency licenses documented.

### Phase 01 — Domain contracts and persistence

**Goal:** reliable local source of truth. Define entities, IDs, time semantics, typed event schema, repositories, SQLite tables, indexes and Alembic migrations. Implement world creation, list/load, transactional updates, settings and backup primitives. Produce contract validation and TS type generation. Handle unsupported schema and corruption safely.

**Commit increments:** domain types and schema tests; initial migration/repository; transaction and recovery logic; shared contract generation; integration tests.

**Gate:** temporary DB integration tests pass, restart preserves data, invalid inputs rejected, failed transaction rolls back, migration upgrade tested, contract round trip passes, no secrets or generated DB committed.

### Phase 02 — Deterministic fictional world engine

**Goal:** coherent persistent alternate universe. Generate named regions, settlements, people, companies, products, venues, sports teams and relationships from seed. Define simulation clock, seeded streams, event journal, tick processing, weather, economy, civic and personal events. Introduce cause/consequence rules and snapshots. Create original starter world and world pack schema.

**Commit increments:** deterministic RNG/clock; geographic and citizen generation; economic and weather rules; sports and civic events; event journal and snapshots; replay/invariant tests.

**Gate:** same seed produces equal canonical state, multiple seeds vary, at least 30 simulated days execute without invalid references, duplicate tick replay prevented, restart resumes correctly, bounded catch-up works, events form meaningful follow-ups.

### Phase 03 — Procedural writing and scene contract engine

**Goal:** production-quality structured scripts without AI. Implement grammar/templates, cast selection, era and personality vocabulary, source fact references, story follow-up, variation and repetition avoidance. Build validated scene plans, caption cues and duration estimates. Create original copy packs with tests. Handle lack of news using meaningful recurring programming rather than invented contradictory events.

**Commit increments:** template grammar; factual event-to-script mapping; dialogue/personality system; scene contracts and validators; content packs and repetition tests.

**Gate:** generate >=100 sample scripts across several seeds and inspect representative samples manually; schema valid, fact references correct, no malformed placeholders, meaningful variation, cue durations valid, no real-world impersonation or external calls.

### Phase 04 — Broadcast scheduler and continuous tuning

**Goal:** television that continues when unseen. Build channel registry, schedule rules, virtual-time now/next, deterministic program IDs, interruption policy, bounded lookahead, station IDs and fallback programming. Persist schedules and resolve mid-program offsets. Add pause, speed and bounded offline catch-up.

**Commit increments:** scheduling model and interval math; schedule generation and registry; tune/seek API; interruption and fallback; persistence and multi-day tests.

**Gate:** all configured channels cover multi-day schedule without accidental gaps/overlap; tuning returns correct active offset; channel switching does not reset show; restart consistency; archive playback separate from live clock.

### Phase 05 — Rendering framework and original asset pipeline

**Goal:** high-quality real-time broadcast renderer. Implement PixiJS stage, scene registry, timeline, transitions, text layout, safe margins, vector asset generator, asset cache and lifecycle cleanup. Create original typography, logos, palette and presenter components. Add CRT shader and accessible reduced-effects mode. Document visual rules and asset licenses. Establish screenshot harness.

**Commit increments:** rendering lifecycle and resize; reusable broadcast graphics; procedural SVG and character components; shader/effect controls; scene previews and resource tests.

**Gate:** actual renderer displays multiple representative scenes at supported sizes, no resource leak on repeated mount/unmount, effects can be disabled, captions layer unaffected, original assets and notices tracked. Screenshots reviewed for detail and consistency.

### Phase 06 — Audio engine and local voice synthesis

**Goal:** compelling broadcast sound, no paid speech. Implement audio mixer, channel volume, music/ambience/effects, caption timeline, local speech adapter contract, system TTS and optional Piper setup. Generate original stingers, static, station IDs and sound effects; add audio cache, measured duration and cancellation. Provide offline fallback for unavailable voices and explicit UI status.

**Commit increments:** mixer and synthesized effects; speech adapter and fallback; cue synchronization and captions; prefetch/cache/cancellation; audio controls and failure tests.

**Gate:** voice and captions align adequately in actual playback, no old audio after tuning, mute and independent volume work, no clipping under test, no external service required, model licenses verified or not bundled. Document actual synchronization limitations.

### Phase 07 — Television shell and onboarding

**Goal:** polished receiver experience. Build physical-style TV shell, remote, channel entry, power, volume, guide entry, keyboard navigation, fullscreen, CRT/modern themes, setup and settings persistence. Starter universe launches immediately. Add error/recovery screens and accessible focus handling.

**Commit increments:** TV layout and theme system; tuner and remote; audio/visual controls; onboarding and persistence; accessibility and UI E2E.

**Gate:** user launches and tunes a real generated program with no account, channel transitions correct, controls all functional, keyboard-only flow works, full-screen/resizing verified, no generic dashboard as primary screen, screenshot review complete.

### Phase 08 — News and weather channels

**Goal:** first complete broadcast networks with strong identities. Implement news anchor desk, field report, headlines, interviews, ticker, breaking coverage and follow-ups. Weather channel uses fictional geography, climate, temperature/precipitation forecasts and radar-like visuals from simulation. Add independent station IDs and recurring presenters. Ensure fictional indicator visible.

**Commit increments:** news data/program generator; news scene pack and graphics; weather forecast simulation; weather map/radar scenes; integration and visual polish.

**Gate:** both channels air complete varied segments, facts match world state, weather maps/forecast consistent, transitions/audio/captions work, tune mid-segment, no real weather API, several manually reviewed broadcasts.

### Phase 09 — Commerce, public access and market programming

**Goal:** enrich universe with everyday life. Build Exchange charts, market summaries, company coverage, ShopSignal commercials/product demonstration scenes and Civic Access interviews/local announcements. Reuse simulated businesses/products/events across channels. Create original jingles and logo families. Validate fictional prices and numerical consistency; no actual purchasing or financial advice.

**Commit increments:** economic projections and market shows; chart/market visuals; product and ad generators; commercial rendering/audio; civic access and cross-channel integration.

**Gate:** three networks have distinct full formats; company/product events propagate across shows; no mismatched prices or dates; no real brand assets; default programming varied and legible.

### Phase 10 — Entertainment, music and historical channels

**Goal:** add culture and variety. Implement After Midnight talk shows, Static FM synthesized original music and visualizers, Archive documentaries and Beyond Science explanatory diagrams. Use recurring cast, histories and fictional scientific discoveries. Original music must be algorithmically composed or user-owned/licensed; no reproduction of existing songs. Label fictional science clearly.

**Commit increments:** talk show dialogue and scenes; music composition and visualizer; documentary timeline and narration; science graphics; content and audio tests.

**Gate:** four distinct networks play meaningful programs, history consistent with event journal, music original and mixer functional, visuals and captions checked, no external generation required.

### Phase 11 — Mystery, animation, sports and civic announcements

**Goal:** remaining ordinary networks. Implement Casefile fictional mysteries using internally consistent clues, non-graphic scene boards and interviews; InkLoop procedural cartoons with limited reusable rigs and expression/pose animation; Cinema Zero short animated stories with beginning/middle/end; Stadium simplified sport simulation and scoreboard, actual play-by-play based on simulated results; Meridian Public original fictional announcements and press conferences.

**Commit increments:** case generation/validation; mystery scenes; modular animation rig and cartoons; cinema timeline/story packs; sports rules and scoreboard; civic announcements; cross-channel test suite.

**Gate:** five networks broadcast complete programs, not just static placeholder cards; sports results and standings reconcile; stories have coherent arcs; case clues consistent; animation loops and transitions reviewed; institutional graphics clearly fictional.

### Phase 12 — Analog horror and signal anomalies

**Goal:** optional mysterious layer, not constant jump scares. Implement Dead Frequency with gradual anomaly system, original signal corruption, recurring motifs, cryptic messages, strange interruptions and long-running fictional mystery. Other channels may be affected only if user enables horror. Provide intensity controls and reduced-motion/no-flash mode. Do not imitate real emergency alert tones, government seals or broadcast alert formats. Use original synthetic sounds at controlled volume.

**Commit increments:** anomaly state machine and opt-in settings; original signal visuals; cryptic story generator; scheduler interruption integration; safety/accessibility tests.

**Gate:** disabled mode contains no horror anomalies and channel is skipped or offers safe informational programming; enabled mode follows coherent events; no rapid flashing by default; captions readable, volume limits respected, all broadcasts/export labeled fictional.

### Phase 13 — Program guide, archives and world explorer

**Goal:** make universe continuity discoverable. Build accessible electronic program guide with now/next, schedule grid and tune actions; archive search/filter, favorites, playback; world map and profiles, event history, relationships and relevant past broadcasts. Use pagination and indexed queries. Preserve deterministic scene plans and necessary assets for replay, or clearly indicate when regenerated playback differs.

**Commit increments:** guide backend/UI; archive persistence and search; archive playback; world map/profiles; navigation/accessibility and performance tests.

**Gate:** user finds and watches scheduled/archive content; archive playback does not alter live world; searches accurate; pagination bounded; real data displayed; retention preserves required references.

### Phase 14 — Channel creation studio and content packs

**Goal:** user creativity. Implement channel CRUD, clone built-ins, edit identity, cast, allowed formats, schedule, color palette, logo templates and preview. Validate custom channel schedule. Import/export declarative JSON packs with version, provenance, schema and size limits. If ZIP supported, enforce hardened extraction. No executable plugins or arbitrary shader code. Provide undo for unsaved edits and explicit deletion confirmation.

**Commit increments:** custom channel repository and validation; identity editor; programming editor and preview; pack import/export; hostile-input and UX tests.

**Gate:** custom network persists, appears in tuner/guide, airs actual programming, malformed packs rejected safely, preview does not mutate live state, export/import round trip works, built-in networks protected.

### Phase 15 — Optional local AI enhancement

**Goal:** richer language without fees or dependencies on AI. Create optional Ollama adapter with user-controlled local model selection, status, resource limits, structured JSON prompts, content validation, timeout, cancellation and deterministic cached output. Never auto-download large models or connect to cloud endpoints. Keep world facts authoritative; model cannot mutate state or execute actions. Offer procedural/AI comparison preview and clear offline fallback. Test with mock local adapter and, where installed, real local model. Record model license and hardware measurements.

**Commit increments:** AI adapter contract and config; local connection/status; structured script generation and validation; cache/fallback; security and failure tests.

**Gate:** core app fully works with no Ollama; invalid output rejected; timeout and cancellation safe; real optional mode verified only if available, otherwise explicit unverified status; no API keys, paid models or external calls.

### Phase 16 — Time travel, era styling and recording

**Goal:** replay and export. Add era presets with coherent visual conventions and vocabulary; safe historical viewing and clock control. Implement local recording via verified FFmpeg or supported capture pipeline, including audio, captions/fiction label and export settings. Bound duration, disk and quality; support progress/cancellation, recover incomplete files, validate output paths. Use only redistributable codecs/builds or documented user-installed adapter. Provide at least one tested free export format (e.g. WebM when supported). No external uploads.

**Commit increments:** era and historical mode; clock controls; recording/capture pipeline; export path and cancellation safety; integration and file playback tests.

**Gate:** historical playback isolated, era visuals meaningfully distinct, exported file opens in a compatible player with audio and correct fiction label, cancellation cleans up, disk errors handled, codec/license documented. No unsupported format claims.

### Phase 17 — Hardening, performance and full product polish

**Goal:** resolve remaining quality gaps. Profile renderer, Python service, DB and audio. Optimize hot paths using evidence; cap queues/caches and scene complexity. Test long sessions, offline use, malformed content, crash recovery, backup restore, sleep/resume, permissions, accessibility and varied resolutions. Audit every control and scene type. Review all original art, copy, animation and audio. Run dependency/license audit and update threat model. Fix regressions in small commits, not a broad rewrite.

**Commit increments:** benchmark harness; measured performance fixes; security findings remediation; backup/recovery fixes; accessibility and visual polish; regression tests.

**Gate:** benchmark report with actual numbers and hardware, no known untriaged critical/high security issues, no unresolved data-loss bugs, all required channels/program types verified, no inert controls, release checklist reviewed, limitations documented. If performance targets unmet, record and fix or obtain explicit approval for revised target.

### Phase 18 — Packaging, release and documentation

**Goal:** installable Windows release. Bundle Python runtime/service and frontend with reviewed licenses; use reproducible free build tooling. Configure lifecycle cleanup, app data paths, installer/portable behavior and offline smoke tests. Verify fresh install or clean VM/user profile where available; update over previous build and preserve saves; uninstall behavior documented. Include license notices, user guide, architecture, contribution guide, troubleshooting, content creation, security disclosure, release notes and checksums. Create screenshots from actual application. Build versioned artifacts locally; no automatic public publishing.

**Commit increments:** packaging config/runtime bundling; installer lifecycle and smoke tests; user and developer docs; release verification/checksum script; final fixes and version metadata.

**Gate:** actual Windows artifact builds and starts on tested environment, core functions offline, no developer tooling or paid dependency required at runtime, uninstall/data preservation verified, license inventory complete, full tests pass or blockers clearly documented; do not label release complete if installer or core workflow cannot be verified. User approves any public release/push.

## 13. Release definition of done

A release is complete only when all mandatory phase gates are satisfied and documented. Verify the following manually and through automation where practical:

- [ ] New user can install and start a starter universe without external account, API key, paid tool or network access after setup.
- [ ] All 15 network types generate meaningful original audiovisual programs; optional horror channel has safe disabled behavior.
- [ ] Channels run on independent schedules using a shared clock; tuning into active segments works.
- [ ] World state is deterministic under baseline mode, persistent, internally consistent and safely recoverable.
- [ ] All visible controls function; loading, empty, failure, offline and cancellation states are intentional.
- [ ] Voice option and captions work with documented fallbacks; stale audio never crosses channel changes.
- [ ] TV skins, effects, transitions, guide, archive, channel editor, world explorer, settings, era controls and recording are functional.
- [ ] Optional AI is not necessary; no unapproved outbound connections.
- [ ] Imported packs and file operations validated; security tests pass; no untriaged critical/high findings.
- [ ] No real-person imitation, authentic emergency alert signals or unlabeled fictional broadcast exports.
- [ ] All shipped assets/models/dependencies have compatible redistribution rights and attribution.
- [ ] Automated checks, manual visual/audio tests, performance reports and installer smoke tests contain actual evidence.
- [ ] Documentation is accurate and sufficient to develop, run, troubleshoot, back up, restore and distribute the application.
- [ ] Small meaningful local Git commits exist throughout each phase, not a single monolithic implementation commit.
- [ ] Remaining limitations disclosed; no pretend completion, fake test results, unexplained disabled controls or placeholder core features.

## 14. Progress report template

Maintain `docs/progress.md` and append a concise update after every increment. A phase report should follow this structure:

```markdown
## Phase NN — Name
Status: Not started / In progress / Blocked / Verified

### Implemented
- Actual features and file references.

### Commit history
- <short hash> <subject>

### Verification
- Command: ...
- Result: PASS / FAIL / NOT RUN (reason)
- Manual evidence: screenshot / recording / measured outcome

### Acceptance criteria
- [x] criterion verified with evidence
- [ ] criterion still open

### Risks and blockers
- Specific issue, impact, proposed fix, whether user action is necessary.

### Next increment
- Smallest coherent change and intended tests.
```

## 15. Initial execution instruction

Codex: begin with Phase 00. Read this entire document and any existing repository instructions. Create the engineering foundation, document decisions, and implement actual working increments. Do not merely generate a plan, sample code or scaffolding and stop. Follow every phase's acceptance criteria, make small local commits throughout every phase, and preserve a resumable checkpoint whenever your execution budget ends. Prioritize detail, quality, appropriate comments, secure defaults and genuine functionality at every step. The goal is a polished product built entirely using free local technology, with a clean history demonstrating professional software engineering.

Do not interpret this document as permission to incur costs, publish the project, push commits or perform destructive operations. Ask only when a decision cannot safely be made from the specification or a genuine external blocker requires user action. Do not claim the entire application is complete until verified against the release checklist.
