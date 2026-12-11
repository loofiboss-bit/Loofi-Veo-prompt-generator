# Changelog

<!-- markdownlint-configure-file {"MD024": false} -->

All notable changes to Loofi Creator Studio will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **README & Branding Hero Banner**: Replaced the GitHub README hero banner (`2172 × 724` dark workstation artwork) and restructured `README.md` with an above-the-fold hero, `v23.0.0` screenshot showcase, prominent Fedora COPR installation, and collapsible technical contracts.

### Removed

- **Retired Veo 3.1 Fast, Veo 3.1 Quality, and Gemini Omni 1.1 Flash as selectable models**: Only **Veo 3.1 Lite** and **Gemini Omni 1.2 Flash** remain offered for new generation. Retired entries are kept in the catalog with `shut-down` lifecycle and recorded replacements (Fast → Lite, Quality → Omni 1.2 Flash, Omni 1.1 → Omni 1.2 Flash) so stored projects stay readable while new execution is blocked. Speed-oriented presets now map to Lite and quality-oriented presets to Omni 1.2 Flash; Veo requests needing first/last frame, extension, 4k, or reference images now fail closed instead of routing to a retired tier.

## [23.0.0] - 2026-11-20

### Added

- **Unified Workspace Context Rail & Navigation Shortcuts**: Upgraded `AppScaffold` with a responsive `Workspace Context Rail` surfacing `ProjectStatusChip`, a **Local-first** boundary pill, contextual **Production** / **Timeline** / **Prompt Studio** quick jumps, and **Quick navigation** (`Ctrl/Cmd+K`).
- **Prompt Studio Acceleration & Flow**: Wired `Ctrl/Cmd+Enter` (`loofi:primary-action`) to trigger **Build copy-ready pack**, added a 1-click **Open Timeline** button in the Studio handoff header, highlighted local clip import when onboarding opens `/start?mode=clips`, and added the **Clean & Tighten Style** local transform in Music & Lyrics mode.
- **Portable Video Iteration Lineage**: Persisted `VideoIterationSession[]` history directly inside canonical project documents (SQLite WAL `meta_json`) and portable `.loofi-project` archives with epoch/migration rehydration and explicit EEA/Switzerland/UK reference video upload notices.
- **Automated Bundle & Locale Parity Gates**: Added `npm run bundle:check` (`< 22 MB` total `dist/assets/` budget with zero unused `*asyncify*.wasm`) and upgraded `scripts/check-translations.mjs` (`npm run i18n:all:check`) inside `npm run validate` to enforce 100% key parity across all 6 languages × 17 namespaces.
- **Modular Icon Registry**: Extracted 90 inline SVG paths from `Icon.tsx` into data-driven [`src/shared/components/ui/iconRegistry.ts`](src/shared/components/ui/iconRegistry.ts) with unit coverage.

### Changed

- **Non-Destructive Timeline & Storyboard Bridge**: Updated `videoVersionService` so applying iterated video takes preserves existing storyboard shot `action`/`duration`, trimmed timeline clips (`trimEnd`), and 3–15s Gemini Omni durations without clamping.
- **Standardized Shortcuts Dialog & Light Theme Polish**: Migrated `ShortcutsModal` onto `<AppDialog>` for consistent focus trapping and Escape dismissal, and fixed light-theme contrast classes in `CommandPalette`.
- **100% Six-Locale i18n Parity**: Created missing `optimization.json` translations for Spanish (`es`), French (`fr`), and Japanese (`ja`), reconciled Arabic (`ar`) across 13 namespaces, and localized `creativeAssistantService` offline suggestions through `i18next` across `en`, `sv`, `es`, `fr`, `ja`, and `ar`.
- **Documentation, Roadmap & Screenshots Refresh**: Refreshed deterministic v23.0.0 screenshots across Start, Prompt Studio, Production, Timeline, and Diagnostics, updated the GitHub/Wiki/User docs to reflect the current 7 active video targets + Suno handoffs, and updated `ROADMAP.md` for Phase 7–9.

### Fixed

- **Paid Vision Retry Boundary & Render Cleanup**: Migrated `geminiVisionService` calls onto `resilientCall` so desktop `maxRetries=0` cost-approval boundaries apply uniformly across all vision endpoints; extended interrupted FFmpeg render cleanup in `electron/creator-render.cjs` to sweep orphaned `segment-*` and `concat.txt` files; removed the silent 50-shot cap in `gcTimeline()`.
- **ONNX Bundle Trimming Without Breaking Local Whisper**: Added `stripUnusedOnnxAsyncifyWasmPlugin` in `vite.config.ts` (`plugins` and `worker.plugins`) to exclude the unused 24 MB `ort-wasm-simd-threaded.asyncify.wasm` binary while preserving `ort-wasm-simd-threaded.wasm` for local Whisper ASR.

### Removed

- **Retired Legacy UI Shells & Dead Constants**: Removed dead legacy shell and modal files (`Header`, `ActionBar`, `PromptWorkspace`, `prompt/sections/*`, `NewProjectWizard`, `SunoSongStudio`, `OptimizePage`, `AiCoDirectorWidget`, `ComposerPanel`), five no-op Storyboard modals, and the legacy `src/core/constants/translations.ts` table.

## [22.1.1] - 2026-11-16

### Fixed

- **Prompt Studio**: Allow **Create with Gemini** to generate an initial concrete scene premise (`idea`), fill editable scene details, and produce all three prompt variants even when **Core idea** is left blank, with atomic undo tracking (`origins.idea = 'ai'`).
- **Studio Placeholder Clarity**: Dimmed `.studio-workspace ::placeholder` opacity (`0.65`) and added localized example prefixes across all 6 studio languages (`ar`, `en`, `es`, `fr`, `ja`, `sv`) so empty dark-mode placeholders are clearly distinguishable from typed input.

## [22.1.0] - 2026-11-16

### Added

- **Post-v22 Architecture Hardening & Persistence**: Add `node:sqlite` WAL project persistence (`ProjectDatabase` with atomic delta commits, CAS conflict detection, legacy migration, and `VACUUM INTO` snapshot backups), streaming main-process ZIP archiving (`archive-ipc`), dedicated `usePlaybackStore` playhead store, `bakeEffects` + 40-clip chunked FFmpeg segmentation up to 1800s, OTIO caption `Marker.1` + `exportOtioWithSrt`, and offline creator asset SHA-256 verification (`creator-assets:check`).

### Changed

- Enforce strict CSP (externalizing `theme-init.js` and `sw-register.js`), canonical cost-approval hash binding, PaidJob FSM transitions, preflight aspect/duration/continuity gates, plugin project sanitization, `useShallow` timeline/AppRuntime selector isolation, Vite chunk deduplication, ratcheted coverage gates (`61/50/58/62`), strict CI build reproducibility checks (`exit 1`), and `.gitattributes` `export-ignore` hygiene.

### Fixed

- Remove legacy tracked `assets/videos/creator-v15-demo.mp4` binary, resolve `creatorDeliveryService` partial `crops` guard, eliminate unused store history duplication and stale project-switch dirty flags, install checksum-pinned Gitleaks in `validate.yml`/`build.yml` CI workflows for `secrets:check`, and stabilize E2E visual regression / performance budget thresholds.

## [22.0.0] - 2026-11-07

### Added

- **AI Video Iteration & Creative Loop**: Natural language, multi-turn conversational video modifications and clip extensions powered by Gemini Omni 1.2 Flash (`gemini-omni-1.2-flash`, with `gemini-omni-1.1-flash` backwards compatibility) via the stateful Interactions API (`previous_interaction_id` and `response_format`). Supports 3–15s iterative edits, +3–10s clip extensions, up to 6 reference images, audio preservation/regeneration toggles, Turn-1 source video byte forwarding, and SHA-256 idempotency request protection.
- **Smart Version Control & Lineage**: Automatically archives video iterations as strictly sequential version lineage trees (`v1`, `v2`, `v3 ← v1`) persisted in `DesktopMediaStore` (`loofi-media://`) and IndexedDB with automatic `Blob` ObjectURL hydration. Integrates arbitrary A/B version comparison (`VideoResultCompare`) with instruction diff summaries and self-healing, non-destructive Storyboard & Timeline synchronization.
- **Intelligent Creative Assistant (Local-First + On-Demand AI)**: Zero-latency local heuristic advisor providing immediate camera, lighting, Storyboard continuity, and goal deviation suggestions with zero automatic API calls, paired with an explicit **Deep AI Analysis** button for voluntary Gemini/Ollama analysis.
- **Unified Creative Workflow**: Connects Prompt Studio, External Results, Video Iteration, Storyboard, and Timeline into a cohesive loop—including automatic Storyboard scene creation when empty, global `Asset` catalog registration (`storageKey` for OTIO export), and direct navigation to Timeline.
- **Timeline Version Badges**: Displays active iteration version badges (`v2`, `v3`) on timeline clips and storyboard takes.
- **Fedora KDE / Wayland Performance Optimization**: Native Wayland/Ozone initialization (`--ozone-platform-hint=auto`, `WaylandWindowDecorations`, `VaapiVideoDecodeLinuxGL`), asynchronous off-main-thread Base64-to-Blob decoding, and strict `<video>` hardware decoder buffer cleanup on unmount.
- One-request Prompt Studio scene development and three target-specific variants, applied directly
  with durable checkpoints and undo; explicit per-field AI protection and regeneration.
- Progressive camera/optics/composition, character-bank Visual DNA, environment, sound and style
  controls reusing the original generator's options and presets.
- Current Flow Lite/Fast/Quality, Omni 1.2 / 1.1, Kling 4.0, Runway Gen-4.5, Ray3.2, Wan 3.0, MiniMax-H3
  and Suno v6 family profiles with dated official sources.

### Changed

- Share model profiles between AI instructions, offline compilation, Arena, controls and validation.
  Preserve non-native sound as post-production notes and omit unsupported negative fields.
- Preserve creative details through legacy history/template adapters, revisions and project reloads;
  save AI settings and source/protection metadata with the project.
- Remove retired Sora and Gemini API Veo Preview bindings from new generation; preserve stored
  text and existing operation recovery without silently migrating providers.

### Fixed

- Validate structured AI responses at runtime; preserve manual strings, dialogue and locked lyrics,
  including music expansion. Ignore cancelled or stale responses without hidden fallback requests.
- Persist AI input and output atomically before display; retain prior content on checkpoint/write
  failure. Replace obsolete target-tag transforms and undocumented Suno style truncation.

## [21.1.0] - 2026-10-29

### Added

- Integrate Gemini AI expansion in Prompt Studio for automatic scene breakdown (subject, action,
  environment, camera, lighting, style, audio/foley, dialogue, negative prompt) and Suno music
  idea expansion (genre, mood, tempo, instruments, vocals, structured lyrics).
- Add StudioAiControlBar with model selection (Gemini 3.8 Flash vs Gemini 4 Argon), cinematic style
  presets, and prompt language selector.
- Add 3 cinematic video variants (Primary, Cinematic texture, Control-focused) generated via DeepMind's
  5-pillar cinematic architecture.
- Add Gemini Omni 1.1 Flash as an active modern target engine with single-shot continuity directives,
  synchronized ambient audio/foley, and up to 4K SynthID output.
- Modernize video target profiles for Google Flow / Veo 3.1, Google Veo 3.1 API, Kling 1.5 / 2.0,
  Runway Gen-3 / Gen-4, OpenAI Sora, Luma Dream Machine Ray-2, Wan 2.1, and Minimax / Hailuo Video 01.

### Changed

- Clarify when a Prompt Studio result no longer matches its brief, offer a rebuild, and require an
  explicit choice before copying or opening the earlier result.
- Show Veo API duration constraints alongside the input and review AI scene and music expansion
  proposals before applying them. Organize the Studio workflow and clarify variant comparisons
  and copy actions.

### Fixed

- Fix microdollar floating-point precision mismatch in desktop provider-cost-approve IPC handler.

## [21.0.0] - 2026-10-28

### Added

- Review optional local caption suggestions for overlaps, lines over 42 grapheme clusters and
  reading speeds over 20 grapheme clusters per second. Suggestions focus the affected caption and
  never change text or timing automatically.
- Continue the active project from Start, including recovery for known save conflicts, Studio draft
  errors and missing timeline media. Examples and recipes remain available in expandable sections.
- Open delivery review from the timeline and locate supported delivery diagnostics in the editor.

### Changed

- Refresh Gemini model routing and prompt guidance while preserving explicit provider approval.
- Apply compatible dependency security updates required by the release audit.
- Align the total JavaScript release budget with the bundled local transcription worker, retaining the main-entry limit.
- Coordinate active-project saves before manual save, production handoff, project copy and export;
  preserve conflicts and edits made during an in-flight save.
- Distinguish current render completion from a confirmed file save. Previously saved jobs retain
  their filename and are identified as previous results when their currentness cannot be established.
- Localize delivery diagnostics and statuses in all six app languages. Correct welcome-dialog
  naming, radio layout, close behavior and keyboard focus handling.

### Added

- **Guided 4-Step Delivery Pipeline:**
  - Introduced `DeliveryStepper` and `DeliveryOutputs` breaking down export into clear sequential steps: Check delivery, Review delivery, Export video, and Save files.
  - Interactive status badges, live check preflights, clean in-flight job cancellation, and soft recommendations to review before exporting.
  - Integrated `DisabledReason` component providing tooltips with explanatory text and direct remediation actions for disabled export buttons.
- **Unified Media Library & Deletion Guards:**
  - Added `MediaFilterTabs` with live count badges across All, Video, Audio, Images, References, and Generated assets.
  - Enabled multi-format local file uploading (`video/*,image/*,audio/*`) in Assets Hub.
  - Built active deletion guards in `AssetsPage` blocking removal of assets actively referenced in timeline clips or Production Bible profiles with granular usage reasons.
  - Added placed-on-timeline indicator badges in `EditorMediaPanel`.
- **Top-Bar Project Status Chip:**
  - Added compact, persistent `ProjectStatusChip` in `AppScaffold` header indicating `saved`, `saving`, `conflict`, and `error` states with a 1-click Save action.
  - Streamlined `ProjectSaveStatus` to only display intrusive banners during actual merge conflicts or local persistence errors.
- **Navigation Enhancements:**
  - Redesigned empty timeline state with a prominent primary "Open editor & import media" button and secondary Production workflow navigation.
  - Added "Continue editing" shortcut for the active project in Projects Hub with automatic routing to Timeline (if media exists) or Prompt Studio.
- **Comprehensive Capability Matrix:** Added full offline / desktop / key-required / experimental feature breakdown to `README.md`.
- **Phase 5 in Roadmap:** Completed Usability, Design Harmony & Production Trust roadmap goals.

### Changed

- **Plugin Sandbox Isolation:**
  - Removed all `new Function` and `_initRestricted` main-thread execution from `pluginSandboxService.ts`. All external plugins now run strictly inside isolated Web Workers.
  - Hardened `index.html` Content Security Policy: replaced `'unsafe-eval'` with `'wasm-unsafe-eval'`.
- **Design Tokens & Accessibility:**
  - Standardized radio button layouts and borders in `WelcomeModal`.
  - Removed yellow focus outlines on header titles (`h1[tabindex="-1"]:focus`) across creator views.
  - Unified color tokens (`var(--color-bg-primary)`, `var(--color-border-primary)`).
  - Aligned `UniversalTargetSelector` padding to standard `px-3 py-2 text-sm`.

### Fixed

- Apply heading focus styling consistently on the first opened route, while preserving interactive control focus indicators.
- Keep ordinary durable video generation on supported Veo adapters and reject unsupported Omni submissions before network access.
- Align new Flash and Argon pricing mirrors with disclosed published post-promotion ceilings.
- Fixed false "Unsaved" indicator appearing on freshly initialized or loaded projects.
- Translated all remaining raw strings in UI (Focus Mode, Magnetic, Snap, Snap Cuts) across all supported locales (`en`, `sv`, `fr`, `es`, `ja`, `ar`).
- Added scoped zero-warning ESLint guard (`react/jsx-no-literals`) for delivery and media components, maintaining 0 warnings under `.lint-threshold: 0`.

## [20.0.0] - 2026-10-25

### Added

- Archive the v19.0.0 end-user review with prioritized workflow findings, proposed acceptance
  criteria, verification boundaries and selected interface captures. The review records follow-up
  work; it does not implement the proposed behavior changes.
- Improve only the selected music variant's style, lyrics, or both from its current manual text. Review
  each proposed field separately; occurrence-specific section locks, instrumental mode, other variants,
  titles and production notes remain protected. Full-package improvement remains a separate action.
- Improve prompts from production-take or imported-result notes using the current Studio variant as the
  editable source and the frozen result prompt/settings as text context. Prompt-only is the default;
  negative-prompt edits are optional and never start generation.
- Protect quoted dialogue and supplied dialogue spans during video prompt editing, with an explicit
  opt-in to rewrite dialogue. Add cancellation across Studio AI edits and provider network requests.
- Desktop-only local speech transcription with a pinned multilingual Whisper Base q8 model,
  checksum-verified installation, explicit download confirmation, trim-aware clip-occurrence
  selection, editable proposals, and no cloud fallback. Manual captions and SRT remain available
  in web mode; silence detection is labelled as timing-only. Capture audio duration before
  transferring its buffer to the transcription worker.
- An occurrence-aware lyric-section parser and lock model, segmented prompt/dialogue editing,
  and an explicit motion field for image-to-video prompts.
- Project-scoped render-batch recovery, local media resolution for production review, and a
  persistent cost ledger that distinguishes estimates from verified charges.
- Three clear Start destinations, a project summary with a next action, recent projects, and style
  management under Settings.

### Changed

- Coordinate project saves in media, media catalog, project document, then saved-state order, and
  serialize catalog changes without dropping other windows' additions.
- Keep production acceptance separate from timeline placement, freeze existing take references,
  and preserve a placed clip's trim, audio, transition, and caption links when replacing its source.
- Mix timeline source audio through a shared Web Audio output with track mute/enable, clip volume
  keyframes and fades; use native delivery review as the authority for rendered output.
- Show whether AI review ran, distinguish the approved cost ceiling from estimates and actual
  provider charges, and require a current delivery review before saving.
- Complete the six application locales for the changed Studio, Create, Creator, and cost workflows,
  including Swedish in the Studio translation gate.

### Fixed

- Isolate the cost ledger from shared IndexedDB object-store collisions and migrate existing
  cost history and budgets without overwriting newer data.
- Fetch the COPR packaging spec from the matching release tag.
- Include the PostCSS configuration in Docker builds so Tailwind styles and control dimensions
  remain correct in production staging.
- Pin the direct ONNX runtime dependency to the override version so clean npm installs succeed.

## [19.0.0] - 2026-10-24

### Added

- Improve the actual selected video variant with Gemini or Ollama, review prompt and negative-prompt
  changes separately, and accept selected fields together without rebuilding other variants.
- Zero-token deterministic local prompt transforms in VideoVariantEditPanel (`clean-compact`,
  `sync-target-grammar`, `harden-negative`) and Music Studio (`normalize-sections`, `clean-style`,
  `strip-visual-terms`) with an "Apply to all 3 variants" batch mode for instant offline refinement.
- Expanded Prompt AST conflict lint rules (`OPT-001` telephoto vs ultra-wide conflict, `MOT-001`
  high-speed shutter vs motion blur conflict, `LGT-002` low-angle sun vs high-noon shadow conflict,
  `DOF-001` shallow bokeh vs deep focus conflict, and `TMP-001` slow-motion vs hyperlapse conflict)
  to detect contradictory cinematic instructions before generation.
- Multi-shot production batch toolbar in `ShotsStep` with total run cost summary, batch parameter
  alignment (`720p`, `1080p (8s)`, `16:9`, `9:16`), and one-click "Send accepted takes to Timeline".
- Zero-token timeline chapter timestamp generator (`Insert clip chapters (0 tokens)`) in
  `CreatorDeliveryPanel` and `J/K/L` + frame-stepping (`-1f` / `+1f`) transport controls in
  `LocalTimelineEditor`.
- Enriched `Ctrl+K` Command Palette with direct Diagnostics and Theme toggle commands.
- Show shared local camera, lighting and framing guidance in Studio and Arena, including after
  manual edits. Cinematic advice remains distinct from documented provider requirements.
- Direct compiled artifact handoff when selecting a target from Model Arena into Prompt Studio.
- Compare production takes and imported Studio videos with synchronized playback and seeking,
  Swap A/B mode, frame-stepping keyboard shortcuts, one selected audio source, frozen prompt/settings differences,
  and separately saved result notes.
- Complete project export & import bundling for external studio video result blobs, and automatic
  spend recording of completed paid jobs into `costTrackingService`.

### Fixed

- Preserve original shot prompt when retaking a scene in the Create workflow, cleanly appending
  revision notes rather than overwriting the entire prompt.
- Fix take numbering in `TakeCompare` to accurately reflect 1-based sequential indices in the takes list.
- Automatically discard stale variant AI proposals upon switching variants or making manual edits.
- Unblock imported external studio results when draft parameters change, rendering a subtle stale
  indicator rather than hiding or preventing video imports.
- Resolve paid job recovery deadlocks by allowing cancellation of idle attention jobs in
  `RecoveryRequired` or `MediaAtRisk` status, and enforce a 30-minute polling timeout ceiling with
  exponential backoff on transient HTTP errors in the paid job engine.
- Bind new Veo/Lyria approvals to a frozen versioned hash of the complete submitted request,
  including actual image bytes, MIME types and generation settings. Existing provider operations
  remain recoverable without another submission; unsent legacy approvals require renewal.
- Keep comparison-note persistence separate from take acceptance, scene status and manual review.

## [17.0.0] - 2026-10-17

### Added — Smart Local Editing

- **Microphone Voiceover Recording**: Record audio directly into the timeline from connected microphones using the Web Audio API with real-time waveform visualization, device selection, take naming, and automatic insertion into a dedicated dialogue track.
- **Reviewable Silence-Cut Suggestions**: Detect audio pauses and silences across media clips using bundled offline FFmpeg `silencedetect`. Review individual pauses in a dedicated modal with adjustable noise floor (-60 dB to -20 dB) and minimum duration thresholds, and apply ripple cuts cleanly.
- **Local Offline Speech-to-Text & Linked Captions**: Propose caption segments locally from dialogue speech intervals and optional script text without sending audio to cloud services. Generates aligned, non-overlapping caption blocks linked to source clips.
- **EBU R128 Loudness Normalization**: Integrated broadcast-standard EBU R128 audio normalization (`loudnorm=I=-14:TP=-1.5:LRA=11`) into the native FFmpeg rendering pipeline for balanced delivery exports.
- **Speech-Driven Audio Ducking**: Sidechain envelope volume ducking attenuating background music tracks by -14 dB during dialogue and voiceover intervals with smooth 200 ms attack/decay transitions.
- **Save-on-Close Flush Resilience**: Immediate synchronous/microtask flush of pending debounced project autosaves on `beforeunload`, `pagehide`, and component unmount events to ensure zero edit loss when closing or navigating.
- **Desktop Gemini Streaming Proxy**: Real-time token streaming support over IPC between Electron main and renderer with abort signal support for prompt generation and analysis.
- **Dynamic Lyria Model Catalog**: Derive Lyria music generator options and duration limits dynamically from `MODEL_CATALOG` rather than hardcoded lists.

### Fixed

- **AI Co-Director Connection Gate**: Enforce explicit desktop user approval before initiating Co-Director WebSocket and Live sessions, preventing unprompted background connections.
- **Legacy Quick-Generation Safe Redirect**: Safely redirect legacy quick-generation requests to the Create workspace with an informative toast notification instead of unhandled exceptions.
- **Enhance with AI Resilience**: Add exponential backoff with jitter on 429/503 errors and robust model routing for Gemini 2.5 and 1.5 Flash models.
- **Create Page Export Step Mock**: Supply initialized project state in `CreatePage.test.tsx` to ensure `CreatorDeliveryPanel` renders without unhandled exceptions during step navigation.

### Changed & Performance

- **Bundle Code-Splitting (React.lazy)**: Code-split `CreatorDeliveryPanel`, `ModalManager`, and CreatePage wizard steps (`BriefStep`, `ScenesStep`, `AssetsStep`, `GenerateStep`, `ReviewStep`, `ExportStep`), reducing initial bundle load.
- **Root Shell Decoupling**: Prune dead `promptWorkspaceProps` and redundant top-level hooks from `AppRuntime.tsx` and `AppScaffold.tsx`.
- **Decoupled Cross-Store State via storeMediator**: Decouple `useLocationStore` and `useExternalStudioResultStore` from direct `useAppStore` mutations using strongly-typed mediator events (`locations:updated`, `asset:upserted`, `timeline:synced`).

## [16.0.1] - 2026-10-15

### Fixed

- Await successful render-engine restoration and expose initialization failures while keeping window startup asynchronous.
- Verify copied original media and logos against frozen render-plan or stored-original checksums, including legacy plans.
- Require delivery package assets, propagate ZIP stream failures and preserve destination files.
- Persist terminal render states immediately and ignore late progress after completion or cancellation.
- Reuse 3D renderer, scene geometry and materials during playback and scrub updates; dispose on actual scene changes.
- Retain published v16 canonical media paths and packaged-window unload behavior on the performance branch.

### Changed

- Load ZIP and provider authentication integrations on first use with tested constructor, static and bound-method behavior.
- Replace synthetic performance claims with production API benchmarks and paired packaged Electron startup measurements.
- Avoid duplicate release tests and builds: pre-release already covers lint, types, coverage, desktop, benchmarks, formatting and build; retain all media, metadata, theme, model and translation checks without duplicate native renders.
- Keep full-history secret scanning with individually documented historical false-positive fingerprints and a synthetic detection self-test. Remove the exact historical Google credential through an explicitly authorized rewrite of all published branch/tag history; an authenticated provider lookup confirms the old key is already purged.
- Correct source documentation to identify v16.0.0 as published, retaining earlier qualification records as dated evidence.

## [16.0.0] - 2026-10-12

### Added — Local Creator Editing

- Create a local video project from original clips, images and audio without a provider account.
- Unified delivery editor with a local media library, source playback, timeline, supported clip
  controls, caption editing and native delivery review.
- Atomic document revisions, debounced project autosave, truthful save/backup status and explicit
  load-latest or save-copy conflict recovery. Cross-window messages contain project identities
  and revisions instead of automatically copying prompt content.
- Project search, modification/name sorting, rename, duplication, archive filtering and verified
  automatic-backup recovery into a new project.
- Read-only delivery diagnostics with clip navigation, real 720p review through the final rendering
  pipeline, persistent export history and explicit retry of a frozen native render plan.
- Native checksum-cached editing proxies using the packaged runtime; final rendering uses originals.
- Linked captions, atomic caption split/merge/time shift and explicit append/replace SRT import.

### Changed

- Extend local MP4 rendering to 180 seconds; retain 30 fps H.264/AAC, 720p/1080p, three aspect ratios
  and one main visual track. Freeze source-media checksums with render plans.
- Keep rendering alive when navigating or changing projects; interrupted jobs fail honestly after
  restart. Completed jobs remain available through the native journal.
- List recent project metadata without hydrating every project's media. Original local imports use
  durable media storage instead of base64 payloads in component state.
- Sort SRT output by time and warn about overlapping captions without discarding text.

### Fixed

- Split text clips with fresh caption identities, synchronized timing and zero source offset.
- Move and trim linked captions with their source clips, keeping independent captions unchanged.
- Make delivery-mode transitions work for imported asset clips and create valid dissolve overlap
  atomically with linked-caption movement.
- Reset document revisions when importing a portable project into a new project identity.

### Qualification

- Published on 2026-10-12. The original source checks are retained in `docs/CREATOR_V16_VERIFICATION.md`; release availability and physical-platform qualification are separate claims.

## [15.0.0] - 2026-10-08

### Added — v15 Creator Delivery

- Start page with recent-project media readiness, a reopenable welcome guide, and a saved choice
  between Start and Prompt Studio on application launch.
- Twelve local creative recipes (six social, three story, three music) and three separate offline
  example projects with durable original clips, synthesized audio, caption clips, and CC0 provenance.
- Local style profiles with bundled Noto fonts, colors, optional media-library logo, explicit preview
  and application, project-owned snapshots, and a protected Studio checkpoint before application.
- Desktop video export from Production and Timeline: MP4 H.264/AAC, up to 60 seconds, 30 fps,
  720p/1080p, portrait/landscape/square, clip trim and gaps, simple transitions, crop, audio mixing,
  safe margins, captions and logo.
- Manual caption editing, SRT import/export, three caption styles, and optional approval-gated
  Gemini transcription proposals bound to the current project, caption state and audio trim.
- Publication packages with verified video, SRT, first-frame cover, editable publication text and
  delivery report; optional approval-gated Gemini text proposals never replace edits automatically.
- Swedish application translations and translated new creator workflows in all six app languages.
- Result-based guides for offline export, captions and style, and publication-package preparation.

### Changed — v15 Creator Delivery

- Freeze and hash render plans; accept registered media identities through scoped native IPC, run
  rendering in a separate process, report progress/cancellation, and verify media before saving.
- Fail explicitly for missing selected media, unsupported effects, invalid captions or timings,
  interrupted renders, and destination errors. Write completed deliveries through temporary files.
- Preserve optional creator delivery data and media references through project saves and portable
  import/export without changing project schema 11, Creative Pack 5, or existing storage identities.
- Require reviewed platform-specific FFmpeg/ffprobe bundles, checksums, licenses and corresponding
  dependency sources for distribution.

### Fixed — v15 Release Qualification

- Align onboarding and visual navigation tests with Start and refresh reviewed sidebar baselines.
- Invoke runtime build scripts through Bash and restore Linux executable permissions after
  artifact download before integrity checks and desktop packaging.
- Verify pinned x264 source bytes independently of host-specific XZ compression output.

### Qualification — v15 Creator Delivery

- The canonical tag workflow qualifies Windows/Linux packages before publication. Physical
  desktop operation and human onboarding speed require separate evidence.
- Five AI-assisted workflow scenarios replace the proposed human trial for this implementation;
  they do not establish a four-of-five human completion rate or a five-minute onboarding result.

## [14.2.1] - 2026-10-08

### Added

- Import local video results for manual Studio targets with frozen source variants, durable media,
  content-bound manual review, and explicit storyboard/timeline placement.
- Show the next production action for the affected scene and link scenes to their durable jobs.
- Recover known video operations and downloads through scoped IPC without submitting new generation.
- Export selected timeline media from Production or Timeline as a separate OTIO delivery ZIP with
  local assets, provenance and checksums; show missing clips with compatible replacement controls.

### Changed

- Distinguish local prechecks from AI and combined review; expose findings and timestamp seeking,
  and require manual confirmation for local or failed AI review before accepting a new take.
- Calculate workflow completion from usable references, playable results and current review rather
  than the existence of any take or older review. Preserve already accepted legacy results.
- Reorganize Creator Studio as a calm workbench with grouped navigation, shared sidebar widths,
  a visible Quick navigation entry and consistent themes and saved accents.
- Keep Studio's idea, basic settings and build actions together; move templates, previous packs
  and revisions to a secondary library. Use Editor/Result views below 960 px of available content.
- Make Copy prompt the primary result action, with secondary formats in Copy options; expose
  blocking checks and reveal the affected control for validation recovery.
- Compact Production's six-step workflow and report its persisted plan state accurately. Start
  Assets with the media library, separate continuity profiles, and embed Timeline within navigation.
- Open the asset drawer from reference and editing controls instead of a global floating trigger.

### Fixed

- Check the semantic main landmark in packaged Electron tests, including its uniqueness,
  while retaining provider-bridge, restart and protected-recovery assertions.
- Seed release comparison screenshots with a decoder-readable local video and verify its duration;
  the former provider-data placeholder is correctly rejected by scene readiness.

- Refresh reviewed Fedora and Ubuntu generation-approval visual baselines for the scene-specific
  next action; keep screenshot comparison thresholds and CI gates unchanged.
- Keep mobile timeline panels in document flow so playback tools remain reachable.
- Preserve edited timeline clips when opening playback, export storyboard dialogue independently
  of the scene video, and retain the selected production run when changing workflow steps.
- Restore the selected language's lazy translation resources after reopening the application.
- Preserve the selected Studio pane when its content height changes in a narrow window.
- Preserve newer external result imports and reviews when an editor saves an older project snapshot.
- Keep complete project backup strict while allowing selected delivery despite missing unselected
  takes or revision-only media. Preserve imported result links and valid review contexts on import.
- Prevent collapsed navigation from covering controls or leaving unused sidebar space.
- Restore workspace selection in collapsed navigation and return from Settings to the originating
  workspace. Give canonical routes one main landmark and reliable heading and drawer focus.

### Documentation

- Match repository banner, logo and badges to the application dark theme: navy/slate surfaces
  with the default blue accent and cyan highlights.

- Refresh the README with a cinematic banner, the existing app identity, download links, real
  Prompt Studio and production screenshots, plus live GitHub stars, forks and release-asset counters.
- Update the wiki for v14.1.0 with guided navigation and prompt quality, iteration and recovery
  documentation; distinguish supported workflows from disabled Labs integrations.

## [14.1.0] - 2026-10-08

### UI / Design

- Modernize UI architecture with Pro Studio Glass design system:
  - Add atmospheric studio canvas lighting with chromatic radial depth and subtle micro-grid mesh in `AppBackground`.
  - Elevate navigation sidebar with frosted glass surfaces (`backdrop-blur-xl`), glowing active state indicators, and animated live project pulse dots.
  - Upgrade production workflow navigation with connected stepper track, emerald completion badges, and live autosave status pulse.
  - Polish studio action bars, buttons, and collapsible cards with tactile squircle radiuses, inner top highlights (`inset 0 1px 0`), and modern gradient shines.
  - Refine custom slim scrollbars and introduce cohesive glass and elevation design tokens in `tokens.css`.

### Fixed

- Keep COPR RPMs installable after bundled Sharp/libvips upgrades by filtering versioned
  private runtime requirements instead of one historical libvips version.

### CI

- Run Chromium E2E in the versioned Playwright Noble container used to qualify Ubuntu visual
  baselines, preserving strict screenshot assertions across hosted runner font changes.

### Added

- Finish Model Arena for all eight Studio video targets, sharing the canonical compiler and full input,
  with exact copy packages, accessible keyboard navigation, themes and localized feedback.
- Add project-owned Studio revisions for both workspaces, comparison, explicit save, durable checkpoints
  before replacements, deduplication and atomic restore with a fresh request epoch.
- Preview AI enhancement and lyric rewrites before acceptance; preserve locked sections and reject stale proposals.
- Add complete local video/music Studio templates with search, target filtering, preview, CRUD and
  a read-only adapter for legacy video templates. Cross-project templates exclude media and provider handles.
- Preserve revisions and revision-only media through portable project export/import and Creative Pack schema 5.
- Gate Studio translation keys and placeholders across all five existing languages.

### Fixed

- Include Wan and Hailuo consistently in video input types, compilation and Studio persistence.
- Revalidate all variants after edits; distinguish provider constraints, writing advice and unconfirmed compatibility.
- Preserve quoted dialogue and canonical copy-field serialization when editing variants.
- Keep previous variant edits visible after brief changes until a checkpointed rebuild replaces them.
- Respect right-to-left workspace margins so the Arabic sidebar cannot cover Studio controls.
- Preserve keyboard focus when a delayed draft hydration completes after selecting another control.

## [14.0.1] - 2026-10-07

### CI

- Run automatic desktop packaging only for release tags; use validation for main branch pushes.
- Skip unused ONNX Node GPU downloads in CI; renderer inference keeps its browser runtime.
- Check private POSIX media permissions only on platforms that expose POSIX permission bits;
  preserve Windows checksum, atomic storage and packaged restart tests.
- Package the already verified Vite output and remove the unused production build from dev-server
  browser tests. Preserve the intentional build reproducibility check and all release smoke gates.

### Reliable Creator Studio

- Persist Studio inputs, editable variants, selected variant and lyric locks in versioned project
  drafts, with debounced writes, flush-before-switch and explicit durable save errors.
- Prevent duplicate paid submissions after uncertain responses or interruption; reconcile durable
  jobs on startup and recover known operations by polling/download instead of another POST.
- Preserve prompt targets, mode, duration, references and source IDs through production handoff;
  external video targets and Suno remain manual, and unsupported provider combinations are blocked.
- Add project creation, import and export in Projects, portable media with checksums, full document
  restoration and consistent imported IDs; revoke imported active approvals.
- Export actual timeline tracks and selected takes to OTIO bundles; label FCPXML experimental.
- Simplify first launch and Studio, reuse theme tokens, register the same languages in onboarding
  and Settings, and localize the core Studio workflow.
- Move unqualified capabilities into opt-in Labs, disable incomplete actions and load diagnostics
  and camera previews on demand.
- Include native Electron tests in standard validation and CI; replace stale browser workflows and
  update reviewed visual baselines.

## [13.0.0] - 2026-10-07

### Added

- Add Universal Model Transpiler Engine for multi-model cinematic prompt generation supporting Google Flow/Veo 3.1, Kling 1.5/2.0, Runway Gen-3/4, OpenAI Sora, and Luma Ray-2.
- Add ComfyUI Local GPU Engine with zero-cost offline video rendering for Stable Video Diffusion (SVD-XT), HunyuanVideo, CogVideoX, and AnimateDiff with live VRAM and health inspection.
- Add 3D WebGPU Staging & Generative Previz v2 with real-time Three.js viewport, optical lens simulation (16mm to 135mm + 2.39:1 anamorphic), calibrated apertures ($f/1.2$ to $f/16$), and ControlNet Depth/Normal/Wireframe map rendering.
- Add Multimodal AI Co-Director powered by Gemini Live (`gemini-3.8-live`) with hands-free audio directing, waveform studio widget, and bidirectional camera/scene tool manipulation.
- Add Automated Foley & SFX Audio Pipeline with multi-track detection (A2 Dialogue TTS, A3 Foley/SFX, A5 Room Tone), dynamic ducking keyframe automation (-14 dB attenuation), and offline synthetic WAV previz.
- Add P2P Virtual Writers' Room for local network real-time collaboration over LAN/WebRTC without cloud servers, featuring creative production roles, copyable LAN pairing codes, synchronized activity feed, and AES-GCM data channel encryption.

## [12.0.0] - 2026-08-15

### Added

- Add 3D Spatial Camera Director for Veo 3.1 with lens selection (16mm to 135mm & 2.39:1 Anamorphic), calibrated apertures (f/1.2–f/16), 3D trajectories, and spatial staging.
- Add Previz Animatic Player with real-time canvas camera motion simulation, musical BPM grid snapping, and local Web Speech API text-to-speech scratch dialogue synthesis.
- Add AI Screenplay Breakdown Engine supporting Fountain and Markdown scripts with director style profiles (Villeneuve, Anderson, Nolan, Fincher, Cyberpunk).
- Add Production Bible v2 with 4-angle turnaround reference matrix (front, 3/4, side, action/back) and client-side canvas perceptual hash drift scoring.
- Add OpenTimelineIO (OTIO) and FCPXML 1.11 export with multi-track layout (V1/V2 video, A1/A2/A3 audio) and clip marker annotations.
- Upgrade Creative Pack to schema 5 and migrate project schema to version 12.

## [11.0.0] - 2026-08-13

### Added

- Add Prompt Studio as the `/` and `/studio` first-run surface with Video and Music & Lyrics modes.
- Add deterministic `PromptArtifactV1` compilers with one primary, exactly two alternatives,
  validation checks, explicit copy fields, provider provenance, and local handoff storage.
- Add five Flow/Veo prompt recipes, Suno Custom Mode lyrics packs, section editing/locking tools,
  and Copy Style/Lyrics/All/Copy & Open Suno actions without automatic external transfer.
- Add Creative Pack schema 4 and `.loofi-project` schema 11 artifact preservation with explicit
  migration from older archives.

### Changed

- Move Production behind the Prompt Studio-first information architecture while retaining `/create`
  and legacy deep-link redirects.
- Keep Generate in app local-only until the existing production or Lyria approval workflow is used.

## [10.0.0] - 2026-08-12

### Added

- Add Continuity Studio with a local Production Bible for character, location, prop, and look profiles.
- Add explicit shot bindings, deterministic continuity snapshots, reference hashes, provenance, and
  critical continuity approval blockers with warning-only soft drift.
- Add idempotent v5–v9 profile migration to project schema 10 and production run schema 3 while
  preserving unknown fields and migration history.
- Add Assets & Continuity management for local references, usage visibility, hashes, accepted-take
  candidates, and non-destructive reference promotion.
- Add snapshot-bound local review metadata and optional, explicitly enabled multimodal review input.

### Changed

- Make Production Bible data the only v10 runtime write source while retaining legacy banks for read
  compatibility and import/export migration.
- Include Bible profiles, shot bindings, snapshots, continuity reports, and provenance in Creative Pack
  and `.loofi-project` exports.

## [9.0.0] - 2026-08-02

### Added

- Add the canonical six-step Create workflow and six-destination Creator Studio shell with dedicated
  Projects, Assets, Activity, Timeline, and Settings hubs.
- Add a versioned current-model catalog covering lifecycle, provider bindings, modalities,
  capabilities, price dimensions, official sources, verification dates, and persisted legacy-ID
  migration.
- Add exact/upper-bound/unavailable cost contracts, calculation ledgers, one-time direct-call
  approvals, and privileged Electron recalculation that blocks missing, stale, unknown, zero, or
  underestimated pricing.
- Add official Lyria 3 Clip and Pro generation through the Gemini Interactions API with structured
  prompts/lyrics, up to ten images, MP3/Pro WAV output, exact request prices, durable task status,
  checksum-verified local media, playback, Assets integration, and export.
- Add a dedicated Create localization namespace with complete English, Spanish, French, Japanese,
  and Arabic key/placeholder coverage plus a release-blocking translation drift check.
- Add focused Electron provider/paid-job IPC modules, durable music fixtures, pricing-mirror tests,
  deterministic populated screenshots, and Fedora 44/Windows package qualification policy.

### Changed

- Rename the visible product to Loofi Creator Studio while preserving application ID
  `com.loofi.flowveostudio`, storage keys, project formats, update lineage, and artifact prefixes.
- Route `/`, `/director`, `/composer`, and `/optimize` to `/create`; specialist capabilities move
  into Create or Settings without breaking legacy deep links.
- Prefer Gemini Omni Flash for ordinary 720p video and reserve Veo for explicit choice or specialized
  frame/reference/extension/high-resolution controls.
- Route Gemini planning and provider execution through approval-gated desktop boundaries; legacy
  renderer SDK entry points and unapproved quick-generation paths now fail closed.
- Split Create into a small composition root, controller hook, step components, and request controls;
  split Electron into window lifecycle, credentials, provider, paid-job, media, project,
  diagnostics, and update boundaries while retaining additive v8 job/project schemas.
- Standardize primary surfaces on a restrained blue accent, logical RTL layout, step-heading focus,
  live job announcements, reduced motion, and non-overlapping workflow controls.
- Align Node.js 24, React 19, Vite 8, Electron 43, documentation, artifact names, privacy statements,
  screenshot contracts, short CI retention, SBOM, checksums, and provenance guidance.

### Fixed

- Keep desktop diagnostics available when the Linux credential vault or D-Bus transport is
  unavailable, including isolated packaged-app qualification environments.
- Stage tag-qualified Linux and Windows packages through a private draft release instead of
  GitHub Actions artifact storage, while retaining install smoke tests, checksums, SBOM, provenance,
  and final tag-driven publication.
- Pass explicit repository context to checkout-free draft preparation and package-smoke jobs so tag
  qualification can initialize and consume its private release transport.
- Grant tag-only package-smoke jobs the scoped contents permission required to read draft release
  assets before final publication.
- Publish digest-bound in-toto/SLSA provenance for private releases and run GitHub's hosted
  attestation only where repository visibility supports it.
- Keep clean Gitleaks scans independent of GitHub Actions artifact storage by disabling redundant
  SARIF artifact uploads while retaining the scan result and job summary.
- Align the Windows packaged smoke paths, installed executable, shortcuts, and GitHub Release title
  with the visible `Loofi Creator Studio` product name while retaining compatible artifact names.
- Hydrate Activity from the durable Electron paid-job store, merge live main-process updates, and
  expose distinct local/durable queue counts plus cancel and retry controls so queued video and
  music work remains visible after restart.
- Make a missing desktop credential reject an approved video submission and transition both the take
  and production run to `failed` instead of leaving local state stuck in `queued`/`generating`.
- Deny every renderer-created window and open only validated HTTP(S) targets in the external browser.
- Run packaged Electron smoke tests with an isolated temporary user-data directory and a sanitized
  runtime environment so qualification cannot read or mutate a real Creator Studio profile.
- Replace active wiki and updater documentation that still described v8, removed screenshots, or
  checksum verification as future work.

### Removed

- Remove duplicate global Director, Composer, and Optimize navigation destinations; their routes are
  compatibility redirects and their retained functionality is available from canonical surfaces.
- Remove paid provider canaries from credential connection checks and remove browser-side paid Gemini
  execution bypasses.
- Keep Suno as an external structured handoff only; no unofficial Suno authentication or API behavior
  is introduced.

## [8.0.0] - 2026-07-12

### Added

- Start v8 Creator Core with a typed canonical model catalog and capability router for Smart, Quality, Fast, Economy, and Manual decisions.
- Add provider-neutral adapter, connection-test, request, response, and failure contracts for v8 provider execution.
- Add idempotent model-preference migration that records legacy replacements and preserves unknown model IDs.
- Add a privileged Electron provider bridge with Gemini/Ollama request validation, loopback-only local endpoints, connection diagnostics, stable error normalization, and renderer-safe adapter contracts.
- Add a restart-safe Electron main-process Veo job engine with atomic persistence, operation-ID resume, lost-ack recovery, duplicate-submission prevention, cancellation, and browser-worker fallback.
- Add atomic desktop media downloads with provider-host allowlisting, key stripping, SHA-256 integrity metadata, private file permissions, and storage-usage accounting.
- Add an SDK-compatible desktop Gemini proxy so existing text, multimodal, structured-output, image, and TTS callers can execute through Electron main.
- Add the v8 `.loofi-project` ZIP format with schema manifest, embedded assets or portable references, production provenance, catalog/pricing snapshot, migration history, and SHA-256 verification.
- Add a resumable six-step Create workflow with per-project step persistence, completion state, autosave checkpoint visibility, and keyboard-accessible Back/Next navigation.
- Add deterministic production preflight across clarity, continuity, camera, motion, audio, safety, capability, cost, and asset readiness, with reproducibility keys and blocking approval gates.
- Add previewable budget patches with local apply/undo behavior; recommendations never silently modify an approved request.
- Add Suno v5.5 and Studio 1.2 handoff metadata for musical structure, energy, key/time signature, vocal/persona/custom-model guidance, stems, alternates, warp markers, WAV/MIDI intent, and explicit rights/consent checks.
- Map accepted production and Flow/Veo scene durations into timed Suno sections, and map structured lyrics back into visual shot ideas without unofficial Suno automation.
- Replace the welcome splash with a six-step first-run wizard for language, project folder, provider connection test, default cost mode, privacy, and a zero-cloud sample project.
- Add desktop diagnostics for versions, provider status, media usage, durable jobs, safe mode, and one-click redacted support bundles that exclude prompts and credentials.
- Add release-channel allowlisting and mandatory SHA-256 verification before desktop update installation.
- Add pinned-action CodeQL, dependency/license review, and secret scanning workflows plus release SBOM, manifest, checksums, and build provenance attestation.
- Add verified IndexedDB-to-desktop media migration with dry-run discovery, checksum readback before deletion, restart-safe retries, and disk-full coverage.
- Add measured recommendation outcomes that compare the accepted take review score against the pre-patch baseline.
- Add opt-in one-call provider canary automation with a hard $0.10 ceiling, plus Fedora and Windows packaged install/launch/uninstall verification.

### Changed

- Upgrade the Google Gen AI SDK to the v2 contract before wiring the expanded v8 provider adapters.
- Upgrade Electron to 43.1, electron-builder to 26.15, and Vitest/coverage to 4.1.10; the Vitest bump removes the critical UI-server file-read advisory and restores a zero-vulnerability audit.
- Keep canonical model IDs through routing and persistence, translating to provider IDs only at the Gemini/Veo execution boundary.
- Derive compatibility pricing and Veo capability validation from the canonical catalog, including Veo 3.1 Lite restrictions and pricing.
- Preserve explicit manual model choices when entering fallback chains instead of restarting at the chain primary.
- Add execution-aware provider retries and classified fallback with capability checks, mandatory paid-media approvals, cost-ceiling enforcement, and fallback provenance.
- Route desktop Veo execution through Electron main while retaining the service worker only for the web build.
- Remove desktop keychain reads from the preload surface; renderer can only check, replace, or delete credentials, and legacy plaintext keys migrate into the OS vault.
- Upgrade Project Manager backup/restore to round-trip v8 bundles and restored production runs while retaining legacy `.veo` import compatibility.
- Make Create (`/director`) the default application route and rename the primary Director surface while retaining legacy specialist routes as tools.
- Migrate Smart Crop from the legacy Xenova package to the maintained Hugging Face Transformers.js package.

## [7.0.1] - 2026-07-10

### Fixed

- Removed retired Gemini endpoints from UI choices, pricing, fixtures, and executable fallback chains; existing stored preferences are migrated to supported replacements.
- Added a release-blocking lifecycle catalog test and fallback-chain guard so shut-down models cannot be registered for execution.
- Corrected RPM dependency names for Fedora/RHEL packaging.

### Changed

- Made Gemini 3.5 Flash the default prompt and review model, with Gemini 3.1 Pro and Flash-Lite as explicit quality and economy alternatives.
- Moved CI and repository tooling to the Node.js 24 LTS line and aligned support, roadmap, and wiki documentation.

## [7.0.0] - 2026-07-10

### Added

- Add approval-gated Director Mode at `/director` for local planning, Veo generation, structured review, revision, acceptance, and export.
- Add durable production-run, approval, shot, take, review, and provider-operation contracts with restart-safe IndexedDB persistence.
- Add Veo 3.1 text, image, interpolation, reference-image, extension, 4/6/8-second, 720p/1080p/4K, and optional seed controls with capability validation.
- Add dedicated IndexedDB Blob storage for generated media, provider-expiry metadata, media-risk handling, and session URL restoration.
- Add Creative Pack v2 run manifests with approved settings, selected-take provenance, review scores, and timeline output.
- Add unit, integration, and Playwright coverage for approval ceilings, no-cloud planning, recovery, media storage, review fallback, routing, and reload persistence.
- Add a separately approved one-call Gemini Director-brief enhancement, explicit take rejection, revision/retake preparation, and long-shot splitting.

### Changed

- Route Veo generation through an operation-aware worker protocol that persists operation IDs before polling and resumes known jobs without resubmission.
- Update Veo 3.1 pricing estimates to current resolution-specific rates and use eight seconds as the default video estimate.
- Delegate legacy Director's Chain and sequential generation entry points through durable compatibility runs without changing their public APIs.
- Introduce an internal video-provider capability contract while keeping Veo 3.1 as the only v7 generation backend.

### Fixed

- Prevent ambiguous paid submissions from replaying automatically when a provider response is lost before an operation ID is recorded.
- Isolate late-loaded Director and generated-media stores in dedicated databases to avoid missing IndexedDB object-store failures.

## [6.0.0] - 2026-07-03

### Added

- `v6.0.0` Creative Intelligence Workbench scope: `/optimize` route, sidebar navigation, command palette action, and an upgraded optimization workspace for prompt quality, cost, narrative continuity, preset fit, and Creative Pack exports.
- `optimizationOrchestratorService` to debounce/analyze prompt state, timeline shots, and assets with local-first fallback when Gemini is unavailable.
- Patchable optimization suggestions with project-keyed analysis results, v2 optimization-store migration, accept/dismiss history, and undo-friendly prompt/timeline field updates.
- Creative Pack export combining Flow/Veo scene pack, Veo API prompt, Suno production brief, music bridge, and timeline shot list as Markdown/JSON/clipboard-ready text.
- Real app screenshot capture via Playwright against seeded Vite app state, plus E2E coverage for offline suggestions, `/optimize`, Creative Pack export, and state preservation.

### Changed

- Tightened optimization UI states with status badges, compact score cards, empty/loading/error treatment, and real in-app data instead of static demo panels.
- Split export-heavy Vite chunks, resolved mixed static/dynamic i18n imports, refreshed package metadata to `6.0.0`, and aligned update checks with `loofiboss-bit/Loofi-Veo-prompt-generator`.
- Updated docs and roadmap to treat v6 as the next major product update.

## [5.0.0] - 2026-07-02

### Added

- Flow/Veo scene-pack domain with output modes, shot cards, compatibility scoring, Markdown/JSON exports, and Veo API prompt output.
- Suno export workflow service with simple prompt, custom mode, lyrics-only, style-tags-only, full brief, and JSON modes.
- Video-to-Suno brief generation and lyrics-to-Flow/Veo shot-list conversion helpers.
- Public wiki seed pages, screenshot generation script, release checksum script, and missing public repo files.
- Windows/Linux release workflow checks for exact artifact names, Electron launch smoke tests, screenshots, and SHA256 checksums.

### Changed

- Renamed public product metadata to Loofi Flow/Veo Studio and bumped app/package metadata to v5.0.0.
- Rewrote README, security policy, support, roadmap, and contributor-facing docs for Flow/Veo plus Suno.
- Updated model profiles, CLI target validation, history filters, prompt comparison, and target workflow UI to Flow/Veo terminology.

### Removed

- Removed the previous extra video-platform target from the active type model, adapter routing, UI labels, templates, locale strings, CLI validation, and public docs.

## [4.4.2] - 2026-03-15

### Fixed

- **Electron startup hardening** — Prevent the desktop shell from flashing a visible blank window before the renderer is ready, add timeout guards around IndexedDB-backed app hydration/bootstrap work, and fail startup gracefully instead of leaving the app stuck on `Loading Workspace...` when storage initialization hangs.
- **Test-environment storage fallback** — Skip Zustand persistence reads/writes when `indexedDB` is unavailable so node/jsdom-oriented tests do not emit noisy `Storage load failed` errors while still degrading gracefully.

## [4.4.1] - 2026-03-15

### Added

- **Tracked startup readiness state** — Add `useStartupStore` to record critical bootstrap/deferred service phases and per-service readiness so startup gating and regressions can be observed explicitly.
- **Release regression coverage** — Add focused tests for startup hydration, timeline return routing, settings deep links, storyboard launch affordances, queue hydration, and retry-safe initialization paths.

### Changed

- **Storyboard/timeline continuity** — Route Story Board timeline launches through the dedicated `/timeline` page and return back into Story Board context when opened from there.
- **Settings deep linking** — Support `?tab=` navigation for settings sections and wire plugin/storyboard entry points from the command palette, action bar, and app shell.
- **Project snapshot storage** — Hydrate legacy project snapshots into safe IndexedDB-backed storage while preserving local fallback recovery.
- **Release packaging workflow** — Force Electron packaging steps to use `--publish never` so the explicit GitHub release job remains the only publisher of release assets.

### Fixed

- **Retry-safe service initialization** — Prevent `crashReporterService`, `differentialUpdateService`, and `telemetryService` from getting stuck in a false initialized state after IndexedDB hydration failures.
- **Video generation startup race** — Self-initialize `videoGenerationService` before queueing work so routed studio actions cannot fail with a missing executor during deferred startup.
- **Deferred queue resume** — Hydrate the generation queue during deferred startup and count `waiting-online` items as pending work so offline-held jobs remain visible.
- **Partial app-shell rendering** — Keep the app behind the loading gate until critical bootstrap completes, avoiding routed surfaces rendering against half-ready startup state.

## [4.4.0] - 2026-03-15

### Added

- **PromptLogicContext refactor** — `DetailsSection` and `OutputSection` now consume prompt-logic handlers and loading states via `usePromptLogicContext()` instead of receiving ~27 bridged props through `PromptWorkspace`, eliminating the prop-drilling pattern identified in the 10-improvement review.
- **OS keychain API-key storage** — Replace `safeStorage`-backed encrypted JSON file with `keytar` for native OS credential vault integration (Windows Credential Manager / macOS Keychain / Linux secret service); browser fallback to `localStorage` preserved.
- **Prompt UX polish completion** — Surface the in-workspace Focus Mode banner in `PromptWorkspace` and add regression coverage for live prompt preview rendering, local-model toggle/Ollama badge behavior, and history rating interactions.
- **FocusModeBanner test coverage** — Add unit tests for the focus-mode banner component (render/hide and exit interaction).
- **PromptLogicContext test** — Add unit tests verifying the context hook throws outside the provider and returns the supplied value inside it.
- **10-improvement overhaul** — Complete the app review items: geolocation removal, Ollama badge, live preview, local-only collaboration badge, focus mode, history ratings, theme guard script, PromptLogicContext, keytar API key storage, and Tier 1 service test suites.
- **Editor session orchestration** — Route project document loading through the new editor session store and adapters so storyboard, composer, and workspace state stay in sync when loading or saving projects.
- **Timeline workspace upgrade** — Add a dedicated `TimelinePage`, virtualized `TimelineSurface`, and regression coverage for timeline virtualization and empty-state rendering.
- **Suno studio guidance controls** — Expand manual Suno settings with language, instruments, instrumental mode, style influence, and input reset/focus behavior for faster prompt iteration.

### Changed

- Add a new global Command Palette (`Ctrl+K`) with searchable quick actions for search, history, templates, projects, settings, help, batch generation, optimize panel, and collaboration entry points.
- Harden NLE direct export flow with readiness preflight checks and explicit failure metadata for bridge-unavailable and invalid-payload scenarios.
- Add direct export UX guards in timeline and export surfaces so unavailable NLE integrations show actionable hints instead of failing late.
- Improve Command Palette usability with grouped command sections, recent-command recall, and expanded keyboard traversal (`ArrowUp/Down`, `Home`, `End`, `Enter`).
- Stabilize mock lip-sync processing timing by shifting the lower bound to `3001ms` (from `3000ms`) to remove exact-threshold fake-timer flakiness while preserving the intended ~3–5 second simulation window.
- Make job queue offline-aware with explicit online/offline state tracking and deterministic replay behavior after reconnection.
- Reorder app initialization so queue executors register before hydration and trigger resume signaling when connectivity returns.
- Extend service worker job handling with explicit resume messaging for queued offline work.
- Clarify versioning policy: `v4.3.0` and `v4.4.0` denote internal workflow slice completion, while published app semver now advances to `4.4.0` for the current formal release cut.
- Align v4.5.0 workflow metadata/docs to completed state without creating a new app release.
- Advance `v4.6.0` workflow artifacts through build/test/validate phases, and define the next sprint objective as command palette ranking and recents persistence hardening.
- Upgrade generation paths to the official Gemini 3.1 Pro API model ID across prompt, audio, vision, production, fallback, and CLI flows, with legacy compatibility in options, pricing, and fallback chains.
- Consolidate local multi-repo workspace ownership under `C:\Users\<you>\Documents\Dev\Loofi.code-workspace`, retire repo-tracked workspace templates, and update Fedora setup guidance for the unified `Dev/repos/loofi` layout.
- Add app-level prompt provider switching in Settings so Veo prompt generation can route through Ollama while Gemini-only assistive tools remain unchanged.
- Align desktop packaging metadata, release links, and auto-update publishing targets with `loofiboss-bit/Loofi-Veo-prompt-generator`.

### Fixed

- **Project load synchronization** — Loading a project now commits through the editor session store so prompt, storyboard, composer, and location state all switch together.
- **Accessible control polish** — Add missing button types, labels, and range/progress semantics across chat, history, lyric sync, project manager, inspector, timeline, and form controls.
- **Stale PWA permission metadata** — Remove the unused `geolocation` frame permission from `metadata.json`.

## [4.3.0] - 2026-03-08

### Changed

- **Centralized Gemini model resolution** — Introduce `getPromptModel()` in `aiClient.ts` with a circuit-breaker-aware fallback chain, replacing 30+ hardcoded model strings across prompt, audio, vision, and production services.
- **Resilient API calls** — Upgrade all auxiliary Gemini functions from raw `retryOperation()` to `resilientCall()` (retry + circuit breaker + API health monitoring) for consistent error handling and automatic failover.
- **Ollama provider stability** — Add `AbortController`-based request timeout (120s default) to `generatePromptWithOllama()` to prevent indefinite UI hangs when Ollama is unresponsive.

### Removed

- **Duplicate local LLM code** — Remove standalone `LocalLLMConfig`, `configureLocalLLM()`, `getLocalLLMConfig()`, `checkLocalLLMHealth()`, and `generateWithLocalLLM()` from `LocalLLMAdapter.ts` (superseded by `ollamaProvider.ts`); retain the `LocalLLMAdapter` class for prompt formatting.

## [4.2.2] - 2026-03-08

### Fixed

- **Unicode crash in share handler** — Replace raw `btoa()` with `TextEncoder`-backed encoding so share links work with non-ASCII prompt content (Japanese, Arabic, emoji, etc.).
- **Infinite auto-save loop** — Switch `useAutoSaveHistory` from full-store subscription to a selector (`useHistoryStore(s => s.addEntry)`) to prevent render-loop cascades.
- **Stale i18n error messages after language switch** — Change `errorsBundle` memoization dependency from `i18n` singleton to `i18n.language` in `useAppHandlers`, `usePromptLogic`, and `useGenerationState`.
- **CSV export unquoted fields** — Wrap `artStyle`, `cameraMovement`, and `model` values in escaped quotes in `historyService` CSV export to prevent column misalignment from commas/quotes.
- **JSON import duplication** — Add existing-entry check before writing during JSON history import to prevent duplicate entries on re-import.
- **Autosave race condition** — Add `isSaving` guard in `autosaveService` to prevent overlapping concurrent autosave operations.
- **Comment service race condition** — Add per-project promise-based write lock mutex in `commentService` to serialize all five mutation methods (`addComment`, `editComment`, `deleteComment`, `resolveComment`, `addReaction`).
- **ApiKeyModal unhandled rejection** — Add `.catch()` handlers to `setStoredApiKeyAsync` and `clearStoredApiKeyAsync` calls.
- **Clipboard write error swallowed** — Convert clipboard write in share handler to `.then()/.catch()` pattern so failures show a toast instead of silently failing.
- **Async `onupgradeneeded` in databaseService** — Remove `async` from IndexedDB upgrade handler (auto-commits on return, so `await` inside caused silent migration failures).
- **Event listener memory leak** — Store `online`/`offline` handlers as named class properties in `apiHealthMonitorService` and remove them in `destroy()`.
- **Unbounded undo history** — Add `limit: 50` to Zundo temporal config in `useComposerStore` and `useOptimizationStore`.
- **Marketplace store duplicate listener registration** — Guard `pluginInstallService.onProgress` and `pluginSandboxService.subscribe` with a `subscriptionsRegistered` flag to prevent duplicate registrations on re-mount.
- **Batch prompt store permanent loading spinner** — Wrap `open()` and `startBatch()` async actions in `useBatchPromptStore` in try/catch blocks so errors reset loading state.
- **History `rateEntry` missing error handling** — Add try/catch with `logger.error` around `rateEntry` in `useHistoryStore`.
- **History `setFilter` race condition** — Add monotonic `filterRequestId` counter to discard stale filter responses in `useHistoryStore`.
- **Unbounded optimization history** — Cap `addHistoryEntry` array at 50 entries with `.slice(-50)` in `useOptimizationStore`.
- **Weak random for share codes** — Replace `Math.random()` with `crypto.getRandomValues()` in `collaborationService` for cryptographically secure share codes.
- **Default exports violating project guidelines** — Convert `ApiKeyModal`, `TargetModelToggle`, and `Sidebar` from default exports to named exports, updating all import sites and barrel re-exports.
- **Settings language source** — Read current UI language from `i18n.language` instead of `localStorage` in `SettingsPage` to stay in sync with the i18n runtime.

## [4.2.1] - 2026-02-26

### Fixed

- Restore reliable opening of `Image`, `Suno`, and `Video` studios when internal plugin registration is delayed by adding a core fallback render path in `ModalManager`.
- Resolve high-severity audit findings in the dependency graph and re-green CI security checks.

## [4.2.0] - 2026-02-26

### Changed

- Align release metadata and manifest versioning to `4.2.0` for consistent packaging and release validation.

## [3.16.0] - 2026-02-25

### Added

- **Phase 1 — Architectural Refactoring**
  - **Strict Lazy Loading (Task 1.1)** — Heavy studio modules (`VideoAnalysisStudio`, `AmbienceStudio`, `ComposerCanvas`) wrapped with `React.lazy()` + `SuspenseFallback` boundaries at routing level, reducing initial bundle size and improving TTI.
  - **Store Mediator Pattern (Task 1.2)** — Centralized event bus (`src/core/store/mediator.ts`) replacing direct cross-store imports. Eliminates cyclic dependencies between App, Project, Timeline, and Video stores. 16 unit tests.
  - **Web Worker Isolation (Task 1.3)** — `promptAnalysis.worker.ts` and `projectAnalysis.worker.ts` offload CPU-heavy prompt scoring and project analysis from the main UI thread. 62 unit tests.

- **Phase 2 — Feature Implementations**
  - **Local LLM Fallback — Privacy Mode (Task 2.1)** — `LocalLLMAdapter` integrating Ollama/Llama.cpp local inference. New `localLLMService` singleton for endpoint management. Settings UI toggle for "Local Privacy Mode" with configurable API URL. Supports `'local'` as a `targetModel` value. 54 unit tests.
  - **Git-like Prompt Branching (Task 2.2)** — `branchService` with full tree/graph data structure persisted to IndexedDB. Fork, switch, rename, delete branches. `BranchTreeView` component with branch selector toolbar, inline renaming, compare mode. `HistoryPanel` extended with list/tree toggle and `DiffViewer` overlay integration. 35 unit tests.

### Changed

- **`useHistoryStore`** — Upgraded to v1.4.0 with `branchTree`, `viewMode` state and 10 branch management actions (`forkBranch`, `switchBranch`, `setActiveNode`, `renameBranch`, `deleteBranch`, `setViewMode`, `getActiveBranch`, `getActiveNode`, `getBranchEntries`, `refreshBranchTree`).
- **`HistoryEntry`** — Extended with optional `branchId` and `parentId` fields in both `@core/types` and `historyService` interfaces.
- **`HistoryPanel`** — Conditional rendering of tree view vs list view based on `viewMode` state, with DiffViewer overlay when comparing branches.

## [3.15.1] - 2026-02-24

### Changed

- **App.tsx decomposition continued** — extracted the top-level render scaffold into `AppScaffold` (`src/shared/components/layout/AppScaffold.tsx`) and rewired `App.tsx` to pass structured props for sidebar, header, workspace, panels, and overlays.
- **App test mocks updated** — `src/App.test.tsx` now mocks `AppScaffold` so layout/hydration tests continue to validate skip-link and main-content landmarks.

## [3.15.0] - 2026-02-23

### Changed

- **Performance — `OutputSection` memoized** — Wrapped with `React.memo()` and stabilised the previously inline `onSetIsEditing` callback with `useCallback` so `ActionBar` doesn't receive a new function reference on every parent render.
- **Performance — `PromptOutput` handler memoization** — `handleDownloadImage` and `handleRefineClick` were recreated on every render; both are now wrapped with `useCallback`. `handleDownloadImage` has no deps (pure DOM operation); `handleRefineClick` depends on `onRefine`, `isEditing`, `editedPrompt`, and `prompt`.
- **Electron — dev-only console.logs gated** — Display size and file-path diagnostic logs in `createWindow()` are now wrapped with `if (isDev)` so packaged production builds produce no stdout noise on startup.
- **Code quality — pluginService suppression comments** — Added inline rationale to all three `@typescript-eslint/no-explicit-any` suppressions in the event-emitter methods (`on`, `off`, `emit`): the plugin sandbox API requires heterogeneous variadic payloads that cannot be expressed without a full typed event map.
- **Version & Cache Sync** — Synchronized app metadata to `3.15.0` and bumped service worker cache namespace to `veo-prompt-generator-v3.15.0`.

## [3.14.0] - 2026-02-23

### Fixed

- **Electron download crash** — `download-update` IPC handler was constructed with `new Promise((resolve) =>` but called the undefined `reject` on network errors, throwing a `ReferenceError` at runtime. Fixed by passing `reject` as the second Promise parameter.
- **Error toasts auto-dismiss** — `Toast.tsx` ran a 6 s auto-dismiss timer for all toast types, silently overriding `useToastManager`'s intent to keep `error` toasts persistent until user dismissal. Error toasts now stay visible until dismissed.

### Changed

- **Performance — Header and Sidebar memoized** — Wrapped both components with `React.memo()` to prevent unnecessary re-renders when unrelated App-level state changes (undo stack, active panels, job counts, etc.). Callbacks are already `useCallback`-stabilised in `useAppHandlers`.
- **Toast container — mobile safety** — Toast wrapper now uses `max-w-[min(24rem,90vw)]` so toasts cannot overflow narrow viewports.
- **Toast container — visible cap** — At most 5 toasts are displayed simultaneously to prevent wall-of-errors on rapid error storms.
- **Toast container — Escape-key dismiss** — Pressing `Escape` while toasts are visible dismisses the most recent one.
- **OutputSection — loading skeleton** — When a prompt generation is in progress and no result exists yet (`isLoading && !generatedPrompt`), the output panel now shows a `SkeletonText` placeholder instead of the static summary, giving clear visual feedback that generation is underway.
- **Version & Cache Sync** — Synchronized app metadata to `3.14.0` and bumped service worker cache namespace to `veo-prompt-generator-v3.14.0`.

## [3.13.0] - 2026-02-23

### Added

- **`useViewport` hook** — new `src/shared/hooks/useViewport.ts` providing reactive viewport dimensions, DPI scale factor, and derived responsive breakpoint flags (`isMobile`, `isTablet`, `isDesktop`, `isCompact`, `isWide`) with debounced resize listener.

### Changed

- **UpdateSettings Tailwind rewrite** — rewrote `UpdateSettings.tsx` from inline `<style>` tags with undefined CSS custom properties to Tailwind CSS classes with `peer`/`peer-checked` toggle pattern; extracted `ToggleRow` sub-component.
- **Responsive Sidebar** — auto-collapses on compact viewports (`<1200px`), uses CSS variable widths (`--sidebar-width`, `--sidebar-width-collapsed`).
- **Header compact mode** — compact toolbar layout on narrow viewports via `useViewport` and `.compact-toolbar` CSS class.
- **SettingsPage responsive layout** — viewport-aware scrollable content with `max-h-[calc(100vh-12rem)]`.
- **App sidebar width** — switched from hardcoded `lg:ml-64` to `lg:ml-[var(--sidebar-width)]` CSS custom property.
- **Electron DPI-aware sizing** — `main.cjs` window dimensions account for DPI scale factor; `minHeight` reduced from 700 to 640.
- **Design tokens** — added `--sidebar-width-active`, `--content-padding-x`, and `.compact-toolbar` styles to `tokens.css`.
- **Version & Cache Sync** — synchronized app metadata to `3.13.0` and bumped service worker cache namespace.

### Fixed

- **UpdateSettings toggle switches** — toggles were non-functional due to undefined CSS custom properties; now use Tailwind's `peer-checked` pattern.
- **ComposerPanel positioning** — changed from `fixed inset-0` to `absolute inset-0` to prevent layout conflicts.

## [3.12.0] - 2026-02-23

### Added

- **`ConfirmDialog` component** — new `src/shared/components/ui/ConfirmDialog.tsx` wrapping `AppDialog` for imperative confirm flows; replaces all `window.confirm()` calls.
- **`safeIdbKeyval` utility** — wraps every `idb-keyval` call in try/catch with `QuotaExceededError` / `InvalidStateError` handling and in-memory fallback.
- **`performanceMarks` utility** — records `mark()` / `measure()` milestones via `performance.mark` with graceful no-op fallback.
- **App.tsx decomposition** — extracted `AppBackground`, `AppLoadingGate`, `AppCollaborationPanels`, and `useAppCollaborationState` (−112 lines from App.tsx).
- **`PromptOptions` type** — new exported type in `usePromptOptions` replacing `Record<string, any>` in prompt sections.

### Changed

- **Error Resilience Hardening** — wrapped all `localStorage` access, `matchMedia` calls, and `JSON.parse` in try/catch across `useSafeMode`, `App.tsx`, `OnboardingContext`, `AccessibilityContext`, `ariaUtils`, and `projectArchiver`.
- **Type Safety — 7 `any` suppressions eliminated** — reduced from 17 → 10 production suppressions: `chromaKey?: any` → `ChromaKeyConfig`, `validateEntry(entry: any)` → `(entry: unknown)`, `[key: string]: any` → `unknown` in `projectBundleService`, `ideaInputRef: any` → `React.Ref<HTMLTextAreaElement>`, `Record<string, any>` → `PromptOptions`, ShotCard value type → `Shot[keyof Shot]`.
- **Bundle Splitting** — added `react` vendor chunk to `manualChunks` in Vite config.
- **Coverage Thresholds Raised** — bumped from 49/37/44/50 to 52/40/47/53 (statements/branches/functions/lines).
- **Stability & UX Polish** — error boundary audit, `safeIdbKeyval` migration, crash-loop detection hardened, toast manager upgraded, `window.confirm()` eliminated, performance milestones via `performanceMarks`.
- **Version & Cache Sync** — synchronized app metadata to `3.12.0` and bumped service worker cache namespace.

### Fixed

- **Security — 3 `jspdf` vulnerabilities** resolved via `npm audit fix`.
- **`webkitAudioContext` type safety** — replaced `(window as any).webkitAudioContext` with proper Window type augmentation in `TimelineClip` and `AmbienceStudio`.

### Removed

- **Dead hooks** — deleted unused `useRafDebounce`, `useSceneAmbience`, and `useResolvedSettings` hooks and cleaned barrel exports.

## [3.11.0] - 2026-02-22

### Added

- **Hook Test Suite — `useKeyboardNavigation`** — 28 tests covering `useKeyboardNavigation` (Escape/Enter/Arrow keys, disabled state, cleanup, re-register), `useFocusTrap` (6 tests), and `useRovingTabIndex` (9 tests).
- **Hook Test Suite — `usePromptLogic`** — 40 tests covering the core prompt generation hook (handleGeneratePrompt, handleAutoFillModifiers, all suggest handlers, handleRefinePrompt, handleRestructurePrompt, handleGenerateVisualDNA, handleAnalyzeAudio, handleTriggerCharacterDetails).
- **Hook Test Suite — `useAppHandlers`** — 27 tests covering app-level event handlers (input/checkbox/audio changes, image/audio upload/clear, reset, save, share, download, target model change, enhance idea, use example, modal handlers, preset save).
- **Hook Test Suite — `useCollaborativeProject`** — 9 tests covering WebRTC collaboration (connect/disconnect, user color, abort previous connection, updateFocus, setEditing, canWrite, cleanup).
- **Hook Test Suite — `useDirectorsChain`** — 7 tests covering the director's chain workflow (idle status, expose functions, stop chain, audio error handling, skip title shots, skip completed shots, blob URL cleanup).
- **Utility Test Suite — `storage`** — 13 tests covering IDB-based dehydrate/rehydrate storage adapter (getItem with null/rehydrate/image/audio/assets/parse error, setItem with dehydrate/image/audio/assets/error, removeItem).

### Changed

- **Coverage Thresholds Raised** — raised minimum coverage gates from 40/29/38/41 to 49/37/44/50 (statements/branches/functions/lines) in both `vite.config.ts` and `scripts/check-coverage.mjs`, reflecting actual coverage of ~52/40/47/53.
- **Version & Cache Sync** — synchronized app metadata to `3.11.0` and bumped service worker cache namespace to `veo-prompt-generator-v3.11.0`.

## [3.10.0] - 2026-02-20

### Changed

- **Type Safety — `any` elimination continued** — replaced `any` types with proper interfaces in `geminiAudioService` (`RawCaptionEntry`), `geminiProductionService` (`RawBreakdownItem`), `constants` (`InspirationTranslation`, `InspirationPromptEntry`), `DiffViewer` (`DiffChange` import), `ChatBot`, `searchService`, and `AssetLibrary`. Added justification comments on remaining necessary suppressions.
- **Grounding Types** — replaced `any[]` in `CLIResult.groundingChunks` with typed `Array<{ web?: { title?: string; uri?: string } }>`.
- **Plugin Toggle Safety** — guarded `PluginList` toggle handler with proper state discriminant check instead of `as any` cast.
- **DetailsSection Type Assertions** — added explicit `SelectOption[]` assertions for audio/motion/model option props.
- **Auto-save Hook Extraction** — extracted 30-line debounced auto-save logic from `App.tsx` into `useAutoSaveHistory` custom hook for cleaner component composition.
- **Version & Cache Sync** — synchronized app metadata to `3.10.0` and bumped service worker cache namespace to `veo-prompt-generator-v3.10.0`.

### Added

- **New Tests** — added unit tests for `uiSlice`, `Header`, `ModalManager`, `Sidebar`, `CheckboxInput`, and `SelectInput` components.
- **`useAutoSaveHistory` Hook** — new custom hook handling debounced prompt-to-history persistence.

## [3.9.1] - 2026-02-20

### Added

- **Accessibility Regression Tests** — added a11y test suites for 5 UI components: `BatchGeneratorModal` (15 tests), `WorkspaceManagerModal` (23 tests), `WorkspaceSwitcher` (16 tests), `AudioUploadInput` (15 tests), `ImageUploadInput` (14 tests). Tests cover ARIA dialog semantics, label association, listbox/option roles, `aria-selected`, `aria-expanded`, `aria-live` regions, disabled state guards, and keyboard focus behavior.

### Changed

- **Coverage Threshold Alignment** — synchronized `scripts/check-coverage.mjs` thresholds to match `vite.config.ts` (statements 40%, branches 29%, functions 38%, lines 41%).
- **Version & Cache Sync** — synchronized app metadata to `3.9.1` and bumped service worker cache namespace to `veo-prompt-generator-v3.9.1`.

## [3.9.0] - 2026-02-22

### Changed

- **Type Safety — 55 `any` suppressions eliminated** — reduced `@typescript-eslint/no-explicit-any` suppressions from 148 → 93 total (37% reduction); production files from 79 → 43 (46% reduction). All remaining suppressions are justified with inline comments.
- **Service Type Hardening** — replaced `any` with precise types across 11 services: `loggerService` (6→0), `exportService` (13→0), `smartCropService` (4→0), `geminiPromptService` (4→0), `updateService` (3→0), `audioSeparationService` (3→0), `pluginService` (14→3), `sceneExportService`, `useAppStore`, `useAppHandlers`.
- **Plugin Type System Overhaul** — replaced 18 `any` usages in `plugin.ts` with `unknown`, proper generics, and React component types; 6 justified suppressions remain for `React.ComponentType` variance and event emitter contravariance.
- **Component Type Safety** — eliminated `as any` casts in `VideoGenerationStudio` (4→0), `TimelinePlayer` (2→0), `Timeline` (2→0), `ApiExportModal` (2→0), `WorkspaceSettingsPanel` (2→0) using Window type augmentations, proper prop types, and icon type extensions.
- **Utility Type Safety** — typed `variableParser.ts` (2→0) with `Partial<PromptState>` and structured variable objects; `useHotkeys.ts` (2→0) by removing unnecessary `as any` casts (store already typed with `temporal`).
- **Window Type Augmentations** — added `declare global` Window interface extensions for `aistudio`, `webkitAudioContext`, and `EyeDropper` vendor APIs.
- **Icon System Extension** — added `'api'` to the `IconName` union type and implemented its SVG in the `Icon` component.
- **Version & Cache Sync** — synchronized app metadata to `3.9.0` and bumped service worker cache namespace to `veo-prompt-generator-v3.9.0`.

### Added

- **New TypeScript Types** — `ExportData`, `ExportInput`, `DetectionResult`, `DetectorPipeline`, `GitHubRelease`, `GitHubAsset`, `LogEntry`, `LogLevel` for previously untyped service internals.

### Stability

- **Full Test Suite** — 2835/2835 tests pass (144 test files), zero TypeScript errors, lint clean, prettier clean.

## [3.8.1] - 2026-02-19

### Changed

- **Batch Template Accessibility** — associated the template `<select>` in `BatchGeneratorModal` with an explicit label/id and added an accessible control label.
- **Audio Upload Accessibility** — improved `AudioUploadInput` label association using stable input ids and separated upload vs. uploaded interaction containers to avoid nested interactive controls.
- **PWA Metadata** — added `apple-touch-icon` link in `index.html` for improved mobile install compatibility.
- **Workspace Accessibility** — improved keyboard visibility for workspace row actions, added required-name validation feedback, and strengthened color selector semantics for assistive technologies.
- **Batch Matrix Accessibility** — added dialog semantics, variable input labels, and progressbar ARIA attributes for active batch generation updates.
- **Upload Validation UX** — added explicit file type/size validation messaging and stable `aria-describedby` feedback for image/audio upload inputs.
- **Release Readiness Gate** — `pre-release-check` now enforces `test:ci` coverage gates and supports optional E2E smoke checks via `PRE_RELEASE_E2E=1`.
- **Coverage Reporting** — CI now uploads `coverage-summary.json` as an artifact for stable aggregate reporting visibility.
- **Version & Cache Sync** — synchronized app metadata to `3.8.1` and bumped service worker cache namespace to `veo-prompt-generator-v3.8.1`.

### Stability

- **Coverage Verification** — revalidated V8 aggregate coverage reporting with `pool: 'forks'` active; current aggregate summary is stable (~42.69% statements, ~30.73% branches, ~39.92% functions, ~43.41% lines).

## [3.8.0] - 2026-02-21

### Added

- **App Component Tests** — new `App.test.tsx` with 5 render/hydration/a11y tests covering the hydration gate, skip nav, and layout landmarks.
- **Export Service Branch Coverage** — 19 new tests for `exportService` covering all format branches (JSON, TXT, CSV, Markdown, PDF, XML, ZIP), queue processing, and edge cases (escaping, empty arrays, missing fields).

### Changed

- **Accessibility Hardening** — added `aria-label` to 3 icon-only buttons (Header disconnect, DiagnosticsPanel close, MotionEditorPanel close) and 3 unnamed selects (DiagnosticsPanel filter, DesktopSettings max reports, DesktopSettings min threshold).
- **ARIA Attribute Values** — converted boolean ARIA attributes to explicit string values (`'true'`/`'false'`) across InspectorPanel, WorkspaceSwitcher, WorkspaceManagerModal, and MotionCropEditor per WAI-ARIA spec.
- **Type Safety** — removed 5 `as any` casts: 2 in CharacterTab (`handleSeedLockToggle` event typing) and 3 in SunoSongStudio (voice, structure, tags indexing).
- **Coverage Pool** — added `pool: 'forks'` to Vitest config for more accurate V8 coverage aggregation.

### Fixed

- **CHANGELOG Date Correction** — v3.7.0 date corrected from `2026-02-20` to `2026-02-18` (was incorrectly postdating its patch v3.7.1); legacy pre-roadmap v3.5.0 entry disambiguated as `3.5.0-legacy`.

## [3.7.1] - 2026-02-18

### Changed

- **Stabilization Patch** — aligned unit test fixtures and mocks with current TypeScript contracts across diagnostics, composer, generation queue, cost tracking, and Gemini service tests.
- **Validation Reliability** — restored full green `npm run validate` pipeline (lint, typecheck, tests, format check) after contract drift in test suites.
- **README Polish** — refreshed the main project overview and feature presentation.

### Documentation

- Added `RELEASE-NOTES-v3.7.1.md` and synced release notes with the published GitHub release.

## [3.7.0] - 2026-02-18

### Added

- **Test Coverage Hardening** — new unit tests for `pluginStore`, `promptSlice`, `assetSlice`, `timelineSlice`, `errorLoggingService`, `exportService`, `effectPipeline`, and `montageService`; total coverage raised to ~41% statements, ~30% branches, ~39% functions, ~42% lines.
- **Arabic Locale Complete Rewrite** — `public/locales/ar/common.json` rewritten to mirror all 84+ keys from `en/common.json` with accurate Arabic translations, including full `sidebar` sub-tree.

### Changed

- **Coverage Thresholds Raised** — `vite.config.ts` and `scripts/check-coverage.mjs` thresholds updated to statements 40%, branches 29%, functions 38%, lines 41%.

### Documentation

- Updated `HANDOFF_SUMMARY.md` to reflect v3.7.0 sprint completion.

## [3.6.0] - 2026-02-19

### Added

- **Complete Collaboration Wiring** — connected all built collaboration UI into the live app shell
  - Added **Comments** nav item to Sidebar (💬 chat icon) — opens `CommentPanel`
  - Added **Roles** nav item to Sidebar (🔒 lock icon) — opens `RoleManager`
  - Lazy-loaded `ConflictResolutionPanel` and `ProfileSetup` in `App.tsx`
  - Auto-trigger `ProfileSetup` modal on first collaborative action if no profile set
  - Replaced manual peer avatar row in `Header.tsx` with `<PresenceIndicator />`
  - `sidebar.comments` + `sidebar.roles` i18n keys added to all 5 locales (en, es, fr, ja, ar)
  - Smoke tests added for `CommentPanel`, `ConflictResolutionPanel`, `RoleManager`, `ProfileSetup` (15 tests, all passing)

## [3.5.0] - 2026-02-18

### Added

- **Collaboration Suite integration** — wire the built-but-unconnected collaboration UI into the app
  - Added **Collaborate** nav item to Sidebar (🔗 share icon) — opens `ShareDialog` modal
  - Lazy-loaded `ShareDialog` in `App.tsx` with project ID + name scoping
  - `sidebar.collaborate` i18n key added to all 4 locales (en, es, fr, ja)
  - Smoke tests added for `ShareDialog` component (render, close, hidden-when-closed)

## [3.4.0] - 2026-02-18

### Added

- **AI-Driven Project Optimization** epic — intelligent prompt refinement, quality scoring, cost estimation, narrative analysis, and preset recommendation
  - `promptRefinementService`: Gemini-powered prompt analysis with heuristic fallback, LRU cache, AbortController
  - `assetIntelligenceService`: Gemini Vision asset tagging with metadata-based fallback
  - `costEstimationService`: 6-dimension local quality scoring and cost modeling
  - `narrativeAnalysisService`: Scene sequence coherence detection (transitions, pacing, character jumps, duplicate themes)
  - `presetMatchingService`: 5-dimension complexity analysis with model/export profile matching
  - `useOptimizationStore`: Zustand + Zundo + IndexedDB persist store for all optimization state
  - Optimization UI components: `OptimizePanel`, `InlineSuggestions`, `QualityScoreCard`, `CostEstimateCard`, `NarrativeHealthPanel`, `PresetRecommendCard`
  - Plugin API `optimization` namespace with `onPromptAnalysis`, `onScoreCalculation`, `onNarrativeCheck` hooks
  - Optimization i18n namespace (EN + AR translations)
  - Responsible AI ADRs: bias prevention (RAI-ADR-001), accessibility (RAI-ADR-002), evolution log
- **Developer tooling**: Added deterministic local configuration checks and shared workflow helpers
- **Configuration drift detection**: Added a CI gate for supported development configuration
- **Developer workflow templates**: Added reusable verify, new-feature, and refactor guidance
- **Auto-label workflow**: `.github/workflows/auto-label.yml` with path-based labeling via `.github/labeler.yml`
- **Chore issue template**: `.github/ISSUE_TEMPLATE/chore.yml` for maintenance tasks
- **Repository health checks**: Added automated checks for development and release readiness
- **Workflow validation gates**: Added detailed pre/post conditions and drift-prevention guidance
- **Plugin install button**: Wired RegistryBrowser "Install" button to `pluginInstallService.installFromRegistry()` with progress bar and error display
- **ProjectExportOptions interface**: Selective export with `includeHistory`, `includeTemplates`, `includePresets` flags
- **Enriched project export/import**: `projectService.exportProject()` now optionally includes history entries, user templates, and user presets; `importProject()` restores them

### Changed

- CI workflows now use a shared coverage gate script (`npm run test:ci`) to remove duplicated inline logic.
- Added GitHub Actions concurrency guards in build and validate workflows to cancel superseded runs.
- CLI command routing now lazy-loads command modules for faster startup on `--help`, `--version`, and profile listing.
- CLI export now reads stdin via file descriptor `0`, improving cross-platform pipe support.
- PR template now includes configuration validation in the CI checklist

### Fixed

- Fixed plugin registry install progress typing in `RegistryBrowser` to match `InstallProgress`.
- Fixed Vitest hoisted mock initialization in `aiClient.test.ts` to resolve CI `ReferenceError`.
- Updated stale fallback-language expectation in `SoraAdapter.test.ts` to match current adapter behavior.
- Regenerated supported developer configuration files to remove local-tool drift

### Integration

- Wired **OptimizePanel** into `App.tsx` as a lazy-loaded fixed right-side panel toggled via Sidebar "Optimize" button
- Added `InlineSuggestions` to `PromptWorkspace` — displays AI suggestions below the output column
- Added `sidebar.optimize` i18n key to all 5 locales (en, es, fr, ja, ar)
- `PromptWorkspace` gains optional `promptId` prop for suggestion namespacing (`currentProjectId || 'default'`)
- Smoke tests added for `OptimizePanel` and `InlineSuggestions` components

## [3.3.1] - 2026-02-18

### Changed

- AI Director no-key message now includes an explicit **Open Settings** action that routes directly to `/settings`.

### Fixed

- Startup crash when launching without a Gemini API key: ChatBot no longer initializes Gemini chat on mount and now fails gracefully.

## [3.3.0] - 2026-02-18

### Added

- **Theme preview**: Visual preview swatches for dark/light theme in Settings page with mini UI mockups
- **React.memo performance**: Added React.memo to 10 heavy components (InspectorPanel, VideoGenerationStudio, TimelineClip, Timeline, PromptOutput, VideoAnalysisStudio, MotionEditorPanel, VFXPanel, AudioMixer, ImageStudio)
- **3 new test files**: VeoAdapter (60 tests), SoraAdapter (44 tests), aiClient (35 tests) — +139 test cases
- **ImageStudio i18n**: Wrapped 7 hardcoded English strings in t() calls, added 8 new translation keys to all 4 locales (en/es/fr/ja)
- **closeModal i18n key**: Added to all 4 locale common.json files
- **Keyframe service**: Created `keyframeService.ts` singleton with CRUD, interpolation (4 easing modes), and property resolution
- **InspectorPanel keyframes**: Wired `toggleKeyframe()` and `isKeyframed()` to keyframeService — keyframes now functional
- **Arabic locale**: Added `ar` (العربية) with 13 namespace stub files, appears in language selector
- **RTL support**: `changeAppLanguage()` now sets `dir="rtl"` on document for RTL languages
- **InspectorPanel ARIA**: Added `role="tablist"`, `role="tab"`, `aria-selected`, `aria-label` on all buttons, `aria-pressed` on keyframe toggles
- **Plugin sandbox data routing**: Wired 5 data methods (`data.getProjects`, `data.getProject`, `data.saveProject`, `data.getHistory`, `data.getTemplates`) to real services
- **CSV import for history**: `historyService.importHistory(data, 'csv')` with quoted field parsing and duplicate deduplication
- **2 more test files**: keyframeService (73 tests), historyService CSV import (+15 tests) — +88 test cases

### Changed

- README.md: Version badge updated 2.7.0 → 3.2.0, AppImage paths updated, added v2.8–v3.2 release summary section
- lipSyncService: Removed dead `SYNC_API_KEY` constant, simplified conditional to check only `SYNC_API_ENDPOINT`, updated example code comment to reference apiKeyService

### Fixed

- ImageStudio: Fixed hardcoded English strings ("Upload a file", "Processing Image...", "Generating Art...", "Clear Upload", aria-labels, alt text) now use i18n t() calls

## [3.2.0] - 2026-02-18

### Security

- **CRITICAL**: Removed hardcoded DEFAULT_API_KEY from apiKeyService.ts — no API keys in source code
- **CRITICAL**: Removed `process.env.API_KEY` and `process.env.LIP_SYNC_API_KEY` from vite.config.ts define block — API keys no longer bundled into client
- Added Content Security Policy (CSP) meta tag to index.html — prevents XSS with restrictive directives
- All `process.env.API_KEY` references replaced with `getStoredApiKey()` across 5 service files

### Added

- Skip navigation link for keyboard/screen-reader users (WCAG compliance)
- `id="main-content"` anchor target for skip link

### Changed

- Header.tsx: All 14 hardcoded English strings wrapped in `useTranslation()` t() calls
- 14 new i18n keys added to en/es/fr/ja common.json locale files
- videoEditorService: fetch calls now wrapped in try/catch with logger error reporting
- Removed dead `/storyboard` and `/timeline` route constants from router config
- lipSyncService: removed `process.env.LIP_SYNC_API_KEY` reference

### Fixed

- useHistoryStore.test.ts: replaced `any` types with `Record<string, unknown>` to satisfy ESLint

## [3.1.0] - 2025-07-16

### Added

- **28 new service test files**: Comprehensive unit tests for all previously untested services:
  - Tier 1 (critical): videoEditorService, videoGenerationService, presetManager, collaborationService, performanceService
  - Tier 2 (data): apiExportService, apiKeyService, colorGradeService, effectPipeline, montageService
  - Tier 3 (media/AI): audioAnalysisService, audioSeparationService, beatDetection, lipSyncService, sfxService
  - Tier 4 (infra): segmentationService, smartCropService, imageEditService, keyboardShortcutManager, performanceProfiler, proxyService, stockMediaService, transitionAnalyst, updateService, upscaleService, communityService
  - Additional: commentService, settingsMigrationService
- **9 new store test files**: Unit tests for all previously untested Zustand stores:
  - useComposerStore, useCostStore, useDiagnosticsStore, useGenerationQueueStore, useHistoryStore
  - useJobQueueStore, useLocationStore, useProjectStore, useVideoStore

### Changed

- **Test count**: 1641 → 2364 tests (+723 new tests, +44% increase)
- **Test files**: 86 → 122 files (+36 new test files)
- **Coverage thresholds raised**: statements 20→35%, branches 15→23%, functions 20→32%, lines 21→36%
- **Coverage actuals**: statements 37.92%, branches 25.69%, functions 34.89%, lines 38.87%

## [3.0.0] - 2025-07-16

### Breaking Changes

- Removed `useUIStrings()` bridge hook — all components now use `useTranslation()` from react-i18next directly.
- Removed `t` prop-drilling from core hooks (`usePromptLogic`, `useAppHandlers`, `useGenerationState`) — hooks call `useTranslation()` internally.
- CSS `.light` class selectors replaced with `[data-theme='light']` attribute selectors.

### Added

- **Full i18n migration**: 35+ components migrated from `useUIStrings()` to `useTranslation()` with namespace-scoped translations.
- **Translation files populated**: Spanish (ES), French (FR), and Japanese (JA) translations across 13 namespaces (39 files).
- **Settings migration service**: `settingsMigrationService` handles legacy `body.light` class and `dark-theme` class migration to `data-theme` attribute on app startup.
- **CSS design token theming**: 54 light-theme rules moved from `index.css` to `tokens.css` using `[data-theme='light']` selectors.
- **Auto theme detection**: `themeService` now detects `prefers-color-scheme` media query for automatic light/dark mode.

### Changed

- Prompt sections and tabs (`StyleTab`, `CameraTab`, `SceneTab`, `CharacterTab`, `AudioTab`, `CoreConceptSection`, `DetailsSection`, `OutputSection`) use internal `useTranslation()` instead of receiving `t` as a prop.
- `PromptWorkspace` no longer accepts a `t` prop.
- `validation.ts` uses i18next `{{field}}` interpolation format.
- `pdfExport.ts` removed unused `UIStrings` parameter.

### Removed

- `src/shared/hooks/useUIStrings.ts` — legacy bridge hook deleted.
- All `.light` CSS class rules from `index.css` (migrated to `tokens.css`).

## [2.9.0] - 2026-02-19

### Code Quality

- Eliminated all 43 ESLint warnings (zero-warning policy enforced).
- Lowered `lint:ci` threshold from 630 to 0 in `scripts/lint-ci.mjs`.
- Audited all 155 `eslint-disable` directives — confirmed all necessary.

### Refactoring

- Decomposed `App.tsx` from 672 → 546 lines by extracting:
  - `useAppKeyboardShortcuts` hook (`src/shared/hooks/useAppKeyboardShortcuts.ts`)
  - `PromptWorkspace` component (`src/features/prompt/PromptWorkspace.tsx`)
  - `AppPanels` component (`src/shared/components/layout/AppPanels.tsx`)

### Testing

- Added 12 new test files with 280+ unit tests:
  - `search.test.ts`, `easing.test.ts`, `promptScoring.test.ts`, `variableParser.test.ts`
  - `diffService.test.ts`, `apiErrors.test.ts`, `loggerService.test.ts`, `retry.test.ts`
  - `edlExport.test.ts`, `cameraPhysics.test.ts`, `audio.test.ts`, `ariaUtils.test.ts`

## [2.8.0] - 2026-02-18

### Cleanup

- Deleted orphaned root files (`u00261`, `HANDOFF_SUMMARY.OLD.md`, `data/sunoTags.ts`).
- Removed legacy `src/components/` directory (dead Toast, accessibility, and onboarding code).
- Consolidated scattered `src/hooks/` into `src/shared/hooks/` and `src/utils/` into `src/core/utils/`.
- Cleaned `tsconfig.json` — removed stale `experimentalDecorators`, `useDefineForClassFields`, and `data` include.
- Synced version across `package.json`, `metadata.json`, and `manifest.json` to `2.8.0`.

### Accessibility

- Fixed a11y lint errors across 12 files (aria-labels, form labels, role containment).

### Resilience

- Added `ErrorBoundary` wrappers to 8 unwrapped components (5 in `App.tsx`, 3 in `ModalManager.tsx`).
- Deduplicated global error handlers — `crashReporterService._installGlobalHandlers()` no longer
  installs duplicate `window.addEventListener` listeners; consolidated to single pipeline via
  `globalUnhandledRejectionService`.
- Fixed silent error swallowing in `index.tsx` (4 `.catch(() => {})` replaced with proper logging)
  and `proxyService.ts` (added `logger.warn` to silent catch blocks).
- Debounced auto-save effect in `App.tsx` to avoid excessive history writes.

### Refactor

- Migrated ~114 raw `console.*` calls to centralized `logger` service across ~57 files.
- Fixed `ErrorBoundary` import from default to named export in `App.tsx`.
- Removed unused variables (`_isSafeMode`, `_handleExitSafeMode`) from `App.tsx`.
- Moved onboarding components from `src/components/onboarding/` to `src/features/onboarding/`
  with barrel re-export.

### Tests

- Added unit tests for `ErrorBoundary` (7 tests): render, catch, retry, logging, crash counter.
- Added unit tests for `globalUnhandledRejectionService` (8 tests): install guard, rejection
  handling (Error/string/non-serializable), window error events.
- Added unit tests for `errorLoggingService` (11 tests): log/persist/trim/clear/normalize.
- Added unit tests for `crashCounterService` (5 tests): increment, session guard, malformed values.

## [2.7.0] - 2026-02-17

### Added

- **Unified dialog primitive** (`AppDialog`) with standardized backdrop, focus trap,
  escape handling, placement, and layering controls.
- **UI foundation docs and task spec** for v2.7.0:
  - `docs/ui/v2.7.0-baseline.md`
  - `docs/ui/v2.7.0-foundations.md`
  - `.workflow/specs/tasks-v2.7.0.md`
- **Accessibility opt-in controls** for layout-impacting modes:
  - `enhancedTouchTargets`
  - `enhancedTextSpacing`
- **Expanded UI regression test coverage**:
  - dialog stack behavior (`e2e/modal-stack.spec.ts`)
  - responsive shell and utility dock bounds (`e2e/responsive.spec.ts`)
  - visual snapshots for shell parity and onboarding (`e2e/visual-regression.spec.ts`)

### Changed

- **Theme sync architecture** now flows through `ThemeService -> store -> DOM`,
  with `uiSlice.setTheme()` and startup synchronization in `src/index.tsx`.
- **Accessibility CSS de-globalized** to avoid baseline typography/layout overrides;
  layout-impacting adjustments are now class-scoped and opt-in.
- **Settings UX consolidated** to the routed settings page (`/settings`) and the
  duplicate settings modal path removed.
- **Sidebar utility actions normalized** (Help/Settings in shell dock) to prevent
  floating control overlap with content surfaces.
- **Dialog migration completed** for core panels and studio modals listed in the
  v2.7.0 plan using the shared `AppDialog` contract.
- **Onboarding target resolution modernized** from legacy selector assumptions to
  canonical `data-tour-id` with deterministic fallback selector support.
- **Prompt-builder visual refresh** applied to action surfaces and key sections:
  `ActionBar`, `CoreConceptSection`, `DetailsSection`, `OutputSection`, and
  `PromptBuilderSummary`.

### Tests

- Added unit tests for:
  - `AppDialog` focus/escape/backdrop/scroll-lock behavior
  - accessibility opt-in class application defaults
  - onboarding target fallback resolution
  - theme service/store synchronization updates
- Added/updated Playwright coverage for dialog stack, responsive shell behavior,
  and visual baselines.

## [2.6.0] - 2026-02-21

### Added

- **Collaboration Suite** — full team workflow and sharing system built on
  Yjs CRDTs and WebRTC awareness.
- **Local user identity** (`authService`) — persistent user profile stored in
  IndexedDB with display name, avatar color, and auto-generated user IDs.
  No external auth required.
- **Room management** (`collaborationService`) — create/join/leave/close
  collaboration rooms with 6-character share codes, member management,
  and IndexedDB persistence.
- **Role-based permissions** (`permissionService`) — three roles
  (viewer/editor/admin) with 7 permission actions. Owner always has full
  access. Client-side enforcement with role hierarchy validation.
- **Threaded comment system** (`commentService`) — comments on timeline
  shots with threading (parent/reply), emoji reactions (👍❤️🎬✅),
  resolve/unresolve, edit/delete, and per-project IndexedDB storage.
- **Collaboration store** (`useCollaborationStore`) — Zustand store managing
  user profile, active room, connected peers, comments, conflicts,
  connection status, and share links.
- **Enhanced collaborative project hook** (`useCollaborativeProject`) —
  integrated with collaboration store, auth service, and permission
  service. Added `setEditing()` and `canWrite()` methods, awareness-based
  presence state sync, and comment array sync via Yjs.
- **PresenceIndicator component** — displays connected user avatars with
  online/editing indicators, role tooltips, and connection status dot.
- **CommentPanel component** — full comment UI with threaded replies,
  emoji reactions, resolve/unresolve, edit/delete (author only),
  time-ago display, and CommentBadge for shot cards.
- **ShareDialog component** — modal for creating/joining rooms via share
  codes, managing share links, and configuring room settings.
- **ConflictResolutionPanel component** — floating panel showing CRDT merge
  conflicts with diff view, accept/revert/dismiss actions.
- **RoleManager component** — modal for managing team member roles with
  role badges, admin controls, and member removal.
- **ProfileSetup component** — onboarding modal for setting display name
  and avatar color before joining collaboration rooms.
- **Collaboration feature barrel** (`features/collaboration/index.ts`) —
  exports all collaboration components.

### Changed

- Updated services barrel (`core/services/index.ts`) with collaboration
  service exports.
- Updated store barrel (`core/store/index.ts`) with collaboration store
  export.
- Updated types barrel (`core/types/index.ts`) with collaboration type
  exports.

### Tests

- **119 new unit tests** across 4 test suites:
  - `authService.test.ts` (22 tests) — profile management, caching, reset
  - `permissionService.test.ts` (27 tests) — role enforcement, hierarchy
  - `commentService.test.ts` (36 tests) — CRUD, threading, reactions
  - `useCollaborationStore.test.ts` (34 tests) — all store actions

## [2.5.0] - 2026-02-20

### Added

- **Circuit breaker pattern** for API endpoints with automatic state machine
  (closed → open → half-open), configurable thresholds, rolling windows,
  and IndexedDB persistence (`circuitBreakerService`).
- **Enhanced retry utility** with maximum delay cap, `AbortSignal` support,
  `onRetry` callback, and circuit breaker integration.
- **API health monitoring** service tracking per-endpoint latency, error rates,
  and online/offline status with rolling window analysis (`apiHealthMonitorService`).
- **Cost tracking** with real Google API pricing for Gemini text models,
  Veo video models, and Imagen. Per-call cost estimation, session/lifetime
  recording, and monthly budget alerts (`costTrackingService`, `pricing.ts`).
- **Unified generation queue** with offline-aware scheduling, auto-resume
  on reconnection, executor registration pattern, priority sorting,
  and IndexedDB persistence (`generationQueueService`).
- **Service Worker refactoring** to thin executor model with `START_JOB`,
  `CANCEL_JOB`, `GET_STATUS` message types and `AbortController` support.
- **Model fallback chains** with config-driven fallback selection based on
  circuit breaker health. Five default chains for video, prompt, vision,
  and audio generation (`modelFallbackService`).
- **Streaming prompt generation** via `generateContentStream()` with async
  chunk callbacks, abort support, and `StreamingPromptDisplay` component.
- **Resilient API call wrapper** (`resilientCall`) integrating circuit breaker,
  API health tracking, and enhanced retry in a single function. Applied to
  primary endpoints across all four Gemini service modules.
- **Three new Zustand stores**: `useApiHealthStore`, `useCostStore`,
  `useGenerationQueueStore` — bridging resilience services to React components.
- **Five new UI components** in `shared/components/resilience/`:
  `CostBadge`, `HealthBar`, `QueuePanel`, `StreamingPromptDisplay`, `FallbackToast`.

### Changed

- `videoGenerationService` now routes through `generationQueueService` with
  cost estimates instead of directly posting to the Service Worker.
- `modelProfiles.ts` extended with optional `fallbackChainId` on model profiles.
- All Gemini service modules (`geminiPromptService`, `geminiVisionService`,
  `geminiAudioService`, `geminiProductionService`) updated to use `resilientCall`
  for primary entry-point functions.

## [2.4.0] - 2026-02-17

### Added

- **i18n infrastructure** via `react-i18next` with namespace-based JSON translations.
  - 13 translation namespaces: common, prompt, history, templates, studios, wizard,
    tutorial, tooltips, errors, project, search, settings, toasts.
  - Full English (EN) extraction from legacy `translations.ts` into JSON files.
  - Stub files for Spanish (ES), French (FR), and Japanese (JA).
  - `changeAppLanguage()` function with lazy-loading for non-EN bundles.
  - `I18nextProvider` wired into the app entry point.
  - Bridge hook `useUIStrings()` for gradual component migration.
- **Hash-based routing** via `react-router-dom` v6 with `createHashRouter`.
  - Core routes: `/` (prompt builder), `/composer`, `/settings`.
  - Lazy-loaded route components with catch-all redirect.
  - Electron `file://` protocol compatible.
- **Full-page Settings route** (`/settings`) with language selector, theme mode toggle,
  accent color picker, API configuration, plugin registry, and desktop settings tabs.
- **Theme accent color system** with 6 HSL-based presets:
  Default (Cyan), Midnight, Ocean, Forest, Sunset, Amethyst.
  - `ThemeService` singleton for mode/accent management with idb-keyval persistence.
  - CSS custom properties `--accent-hue`, `--accent-saturation`, and full
    `--accent-50` through `--accent-900` scale in `tokens.css`.
  - `theme-presets.css` with `[data-accent]` selectors.
  - `[data-theme='light']` selector in tokens.css for new component adoption.
- **Sidebar i18n migration** — all navigation labels now use `useTranslation('common')`.
- **`arrow-left` icon** added to `IconName` type and `Icon` component.
- **Translation coverage script** (`scripts/check-translations.mjs`) —
  reports missing keys per language vs EN reference.
- **31 new unit tests** for ThemeService, i18n config, and router config.

### Changed

- **App entry point** (`index.tsx`) — provider hierarchy updated with
  `I18nextProvider` and `RouterProvider`.
- **App.tsx** refactored to use `Outlet`, `useLocation`, `useNavigate` from
  react-router-dom. Composer and Settings are now routed, not state-driven.
- **Vite config** — added `router` and `i18n` manual chunks for code splitting.
- **test-utils.tsx** — `AllProviders` wrapper now includes `I18nextProvider`
  and `MemoryRouter`.

## [2.3.0] - 2026-02-17

### Added

- **Visual regression coverage** via new Playwright suite in `e2e/visual-regression.spec.ts`
  capturing stable snapshots for prompt shell, output panel empty state, Visual Composer, and
  Storyboard shell.
- **Additional visual snapshots** for workspace/project management surfaces:
  `project-manager-empty` and `workspace-manager-shell`.
- **Composer tour E2E coverage** in `e2e/onboarding-composer.spec.ts` to validate the full walkthrough.
- **Visual Composer onboarding walkthrough** with a dedicated `composer` tutorial flow, including
  toolbar/palette/canvas step targets and a new Composer toolbar `Tour` action.

### Changed

- **Progressive EmptyState adoption** expanded across key panels:
  `HistoryPanel`, `VariationsPanel`, `ScriptBreakdown`, `ProjectManager`, and
  `LocationManagerModal`.
- **Further EmptyState adoption** in `ProjectManagerModal`, `WorkspaceManagerModal`,
  and plugin `PluginList` empty views for consistent UX.
- **More EmptyState adoption** across jobs, variables, and batch generation empty views.
- **Additional EmptyState adoption** across `RegistryBrowser` and Marketplace empty states
  (`Browse`, `Installed`, `Updates`) for consistent UX.
- **E2E modal dismissal hardening** in `e2e/helpers.ts` and visual setup to reduce
  onboarding/overlay flake during screenshots.
- **Documentation refresh** in `docs/USER_GUIDE.md`, `docs/AUTO_UPDATE.md`, and
  `docs/CLAUDE_CONTINUATION_SUMMARY.md` for onboarding and empty-state behavior.
- **Cross-platform lint CI command** now uses `scripts/lint-ci.mjs` to read `.lint-threshold`
  without Unix shell substitution noise on Windows.

## [2.1.0] - 2026-02-15

**Theme**: Critical Fixes & Code Quality

### Fixed

- **Memory leak** in `videoEditorService.ts` — event listener now properly removed on cleanup
- **Security: process.env exposure** in `vite.config.ts` — replaced open `process.env` with explicit allowlist of safe variables
- **Plugin sandbox TODO** in `pluginSandboxService.ts:689` — now returns a descriptive error instead of silently failing
- **Project import/export TODOs** in `projectService.ts:378,414` — replaced with JSDoc documentation
- **Runtime bugs in ImageStudio** — `uiStrings.title`, `uiStrings.promptLabel`, `uiStrings.uploadLabel` were accessing non-existent keys, rendering `undefined`; added missing translation keys to `translations.ts`
- **Coverage thresholds** — aligned test thresholds with the actual configuration; raised to 20/15/20/20

### Changed

#### Console.log Migration (31+ statements)

- Migrated all `console.log`/`console.warn`/`console.error` calls to centralized `logger` service across 11 files: `pluginService.ts` (17), `PluginList.tsx`, `InspectorPanel.tsx`, `smartCropService.ts`, `sfxService.ts`, `lipSyncService.ts`, `videoGenerationService.ts`, `useVideoGeneration.ts`, `internalPlugins.ts`, `promptBuilder.ts` (2)

#### Type Safety Pass 1: `uiStrings: any` to `UIStrings` (11 occurrences)

- Typed `uiStrings` props in 10 component/utility files: `TutorialGuide.tsx`, `SunoSongStudio.tsx`, `ProjectManager.tsx`, `pdfExport.ts`, `ImageStudio.tsx`, `VideoGenerationStudio.tsx`, `VideoAnalysisStudio.tsx`, `SpatialDirectorModal.tsx`, `WizardModal.tsx`, `StoryBoard.tsx`
- Added `SectorId` type and `as const` assertion for SECTORS array in `SpatialDirectorModal.tsx`

#### Type Safety Pass 2: Service & Store Internals (30+ `any` eliminated)

- `autosaveService.ts` — 6 `any` replaced with `Record<string, unknown>`
- `jobQueueService.ts` — 1 `any` replaced with `unknown`
- `databaseService.ts` — 6 `any` replaced with `UseStore`, `unknown[]`; fixed `record` narrowing in restore loop
- `presetManager.ts` — 2 `any` replaced with `Record<string, string | number | boolean>`
- `settingsResolutionService.ts` — 1 `any` replaced with `Record<string, unknown>`
- `apiExportService.ts` — 5 of 7 `any` typed properly (JSONAPIDocument, HALDocument); 2 kept with justification (OpenAPI dynamic paths/schemas)
- `videoEditorService.ts` — `titleConfig?: any` replaced with inline type matching `Shot['titleConfig']`
- `videoGenerationService.ts` — `settings: any` replaced with new exported `VideoGenerationSettings` interface
- `types/index.ts` — `GenerationTask.settings: any` replaced with `Record<string, unknown>`
- `uiSlice.ts` — `as any` replaced with `as Partial<UiSlice>`
- `timelineSlice.ts` — `value: any` replaced with `Shot[keyof Shot]`
- `useAppStore.ts` — added justification comments to Zustand slice pattern `as any` casts

#### ESLint Suppression Audit (all 199 directives reviewed)

- Added justification comments to all 7 `react-hooks/exhaustive-deps` suppressions (legitimate patterns: cleanup-only effects, hydration triggers, store reference stability)
- Added justification comments to all 23 `jsx-a11y` suppressions (legitimate patterns: modal backdrop, stopPropagation, draggable canvas, resize handles, timeline ruler)

### Added

#### New Tests

- **`projectService.test.ts`** — 32 tests covering createProject, getProject, getAllProjects, updateProject, deleteProject, archiveProject, unarchiveProject, duplicateProject, setCurrentProject, getCurrentProjectId, exportProject, importProject, searchProjects, getStats, updateMetadata, initialize
- **`promptBuilder.test.ts`** — 27 tests covering `interpolateVariables` (6 tests), `buildGeminiPrompt` (6 tests), `buildShotPrompt` (9 tests), `enforceLore` (6 tests)
- **`geminiService.test.ts`** — 19 tests covering `cleanJson` helper (16 edge cases), `generateSoundEffect` delegation, `generateStoryboard` orchestration and error propagation
- Exported `cleanJson` helper from `geminiService.ts` for direct unit testing

## [2.0.0] - 2026-02-14

**Theme**: Platform Transformation

### Added

#### Visual Composer (Drag-and-Drop Prompt Block Builder)

- **Composer Types** (`src/core/types/composer.ts`) — `BlockType` (28 types), `BlockCategory` (8 categories), `BlockPort`, `BlockDefinition`, `PromptBlock`, `BlockConnection`, `CanvasViewport`, `ComposerState`, `PendingConnection`, `ComposerEvaluationResult`, `BlockEvaluationResult`, `TimelineLink`, `ComposerSnapshot`, `Position`, `BlockSize`, `ConnectionStyle`, `PortDataType`
- **ComposerService** (`src/core/services/composerService.ts`) — Singleton service with 28 block definitions across 8 categories (scene, character, camera, style, audio, effect, logic, output), block factory, connection validation, cycle detection (DFS), topological sort (Kahn's algorithm), graph evaluation with compiled prompt output, auto-layout algorithm, snap-to-grid
- **Composer Store** (`src/core/store/useComposerStore.ts`) — Zustand + Zundo temporal store for blocks, connections, viewport, selection, snapshots, timeline links, evaluation state, undo/redo history
- **ComposerCanvas** (`src/features/composer/ComposerCanvas.tsx`) — Main canvas with pan/zoom, drag-and-drop block placement, connection drawing, selection box, grid pattern, minimap overlay
- **BlockPalette** (`src/features/composer/BlockPalette.tsx`) — Searchable/filterable block palette with collapsible categories, drag-to-canvas initiation
- **PromptBlockNode** (`src/features/composer/PromptBlockNode.tsx`) — Block node renderer with header, port handles, inline field editing, collapse/disable/lock controls
- **ConnectionLine** (`src/features/composer/ConnectionLine.tsx`) — SVG connection rendering with bezier/straight/step path styles, selected state glow, active animation, inactive dashed style
- **ComposerToolbar** (`src/features/composer/ComposerToolbar.tsx`) — Toolbar with zoom controls, snap-to-grid toggle, auto-layout, connection style selector, evaluate, snapshot save, minimap toggle, select all, delete, clear canvas
- **BlockInspector** (`src/features/composer/BlockInspector.tsx`) — Inspector panel with field editing, connection list, timeline link management, evaluation results display
- **ComposerPanel** (`src/features/composer/ComposerPanel.tsx`) — Layout wrapper composing toolbar + palette + canvas + inspector with error boundaries
- **App.tsx Integration** — Lazy-loaded ComposerPanel with React.Suspense, conditional render on activeSection
- **Sidebar Integration** — 'Visual Composer' nav item with layers icon
- **38 unit tests** covering block registry, factory, connection validation, cycle detection, topological sort, graph evaluation, auto-layout, snap position

#### Extension Marketplace (Remote Plugin Install/Uninstall with Sandbox Execution)

- **Marketplace Types** (`src/core/types/marketplace.ts`) — `InstallState` (9 states), `InstallProgress`, `InstallResult`, `InstalledPluginBundle` (IDB-persisted), `SandboxMode` (worker|restricted|direct), `SandboxConfig`, `SandboxState`, `SandboxInfo`, `SandboxError`, `SandboxInMessage` (5 variants), `SandboxOutMessage` (7 variants), `PluginUpdateInfo`, `MarketplaceView`, `MarketplaceState`, `PendingConfirmation`
- **PluginSandboxService** (`src/core/services/pluginSandboxService.ts`) — Singleton service with Web Worker isolation (Blob URL worker, restricted globals, message protocol), restricted in-process mode, permission-gated API proxy, rate limiting, memory limits, sandbox lifecycle (create/activate/deactivate/destroy)
- **PluginInstallService** (`src/core/services/pluginInstallService.ts`) — Singleton service with 6-step install pipeline (download → SHA-256 checksum verification → manifest extraction → Ed25519 signature verification → IDB storage → sandbox activation), uninstall with cleanup, update checking, version comparison
- **Marketplace Store** (`src/core/store/useMarketplaceStore.ts`) — Zustand store with install progress tracking, installed bundles management, available updates, confirmation dialog flow (Promise-based), sandbox monitoring, error handling
- **MarketplacePanel** (`src/features/plugins/components/MarketplacePanel.tsx`) — Full marketplace UI with Browse/Installed/Updates tabbed views, search/category/sort filters, paginated results grid, entry detail with stats and install button, installed plugins list with uninstall, updates list with progress bars and new-permission warnings
- **InstallConfirmDialog** (`src/features/plugins/components/InstallConfirmDialog.tsx`) — Modal confirmation with trust badge, permission list with risk-level color coding (low/medium/high), sandbox notice for untrusted plugins, uninstall warning mode
- **SettingsModal Integration** — "Marketplace" tab replaces old "Registry" tab, rendering full MarketplacePanel

#### Production Desktop (Auto-Update, Crash Reporter, Telemetry, macOS Builds)

- **Desktop Production Types** (`src/core/types/desktopProduction.ts`) — `CrashSeverity`, `CrashSource`, `CrashReportState`, `CrashReport` (15-field interface), `CrashReporterConfig`, `CrashReporterState`, `TelemetryCategory` (7 values), `TelemetryEvent`, `TelemetryConfig`, `TelemetryState`, `UpdateStrategy`, `DiffUpdateState` (12 states), `BlockRange`, `Blockmap`, `DiffUpdateProgress`, `DiffUpdateConfig`, `RollbackSnapshot`, `DiffUpdateState_Full`, `DesktopHealthStatus`
- **CrashReporterService** (`src/core/services/crashReporterService.ts`) — Singleton service with global error/rejection handlers, rate-limited crash recording (30/min), IDB persistence, React ErrorBoundary integration, plugin crash isolation, PII sanitization, optional endpoint submission with retry logic, Electron main process forwarding
- **TelemetryService** (`src/core/services/telemetryService.ts`) — Privacy-first opt-in analytics (disabled by default), category-filtered event tracking, convenience methods (trackPerformance, trackFeature, trackPlugin, trackExport, trackUpdate), batch sync to endpoint, auto-sync timer, PII key stripping, IDB persistence
- **DifferentialUpdateService** (`src/core/services/differentialUpdateService.ts`) — Blockmap-based delta downloads, block-level diff calculation, selective block download with HTTP Range requests, SHA-256 checksum verification via crypto.subtle, staged install for next restart, rollback snapshot management, auto/differential/full strategy selection, fallback to full download
- **DesktopSettings** (`src/features/settings/desktop/components/DesktopSettings.tsx`) — Settings panel with 3 sub-tabs (Crash Reporting, Privacy & Telemetry, Update Strategy), crash report viewer with severity/source/timestamp, telemetry toggle with privacy notice, update strategy selector (auto/differential/full), rollback snapshot list, staged update banner
- **SettingsModal Integration** — New "Desktop" tab with monitor icon, fixed duplicate UpdateSettings rendering bug
- **Electron Main Process** (`electron/main.cjs`) — `crashReporter.start()` for native crash collection, `send-telemetry` IPC for NDJSON telemetry logging, `download-blockmap` IPC for blockmap JSON fetch, `download-block-range` IPC for HTTP Range block downloads, `create-rollback-snapshot` IPC for snapshot management, `get-crash-reports` IPC for native crash report access
- **Electron Preload** (`electron/preload.cjs`) — Exposed IPC channels: `sendTelemetry`, `downloadBlockmap`, `downloadBlockRange`, `createRollbackSnapshot`, `getCrashReports`
- **electron-builder Config** — Added GitHub publish provider, macOS DMG target (x64 + arm64) with hardened runtime and entitlements, macOS entitlements plist (`build/entitlements.mac.plist`)

#### Testing Maturity (Unit + Integration + CI Coverage + E2E + Build Reproducibility)

- **Global Test Setup** (`src/test-setup.ts`) — Centralized browser API mocks (matchMedia, crypto.subtle, URL.createObjectURL, AbortSignal.timeout), afterEach cleanup, guarded for non-jsdom environments
- **Coverage Thresholds** — Enforced in `vite.config.ts`: statements 30%, branches 25%, functions 25%, lines 30%; json-summary reporter for CI validation
- **CrashReporterService Tests** (`src/core/services/crashReporterService.test.ts`) — 30+ tests covering initialization, crash reporting, error boundary, unhandled rejection, plugin crash, submission, query, configuration, cleanup, subscription, rate limiting
- **TelemetryService Tests** (`src/core/services/telemetryService.test.ts`) — 35+ tests covering initialization, event tracking, convenience trackers, sync, query, configuration, cleanup, subscription, event pruning, session end
- **DifferentialUpdateService Tests** (`src/core/services/differentialUpdateService.test.ts`) — 20+ tests covering initialization, progress, config, staged updates, update strategies, cancellation, rollback, subscription
- **PluginInstallService Tests** (`src/core/services/pluginInstallService.test.ts`) — 20+ tests covering singleton, install pipeline (already installed, engine incompatible, download flow, failure), uninstall, update checking, query, progress, events
- **PluginSandboxService Tests** (`src/core/services/pluginSandboxService.test.ts`) — 28 tests covering sandbox modes (direct, restricted, worker), creation, activation, deactivation, destruction, permission checking (direct match, wildcard domain), subscription, destroyAll
- **useSettingsStore Tests** (`src/core/store/useSettingsStore.test.ts`) — 10+ tests covering defaults, partial updates, reset, persistence partialize (apiKey excluded), storage key
- **useMarketplaceStore Tests** (`src/core/store/useMarketplaceStore.test.ts`) — 20+ tests covering initial state, views, initialization, install with confirmation, uninstall, update checking, isInstalled, progress, confirmation flow, error clearing, sandbox refresh
- **CI: Coverage Enforcement** — validate.yml and build.yml run `vitest --coverage` and validate json-summary against thresholds
- **CI: E2E Smoke Tests** — New `e2e` job in validate.yml running Playwright chromium tests with artifact upload on failure
- **CI: Build Reproducibility** — build.yml double-build hash comparison (SHA-256 of all production JS/CSS assets)
- **App Initialization** — CrashReporterService, TelemetryService, DifferentialUpdateService initialized at app startup in `index.tsx`
- **Settings Store Wiring** — `enableAnalytics` and `enableCrashReporting` now connected to real service backends

## [1.9.0] - 2026-02-14

**Theme**: Platform Foundations

### Added

#### Multi-Workspace Support

- **Workspace Types** (`src/core/types/workspace.ts`) — `Workspace`, `WorkspaceMetadata`, `WorkspaceSettings`, `WorkspaceSettingsOverrides`, `CreateWorkspaceData`, `ResolvedSetting`, `SettingSource` interfaces
- **WorkspaceService** — Singleton service for workspace CRUD, project grouping, default workspace migration, idb-keyval storage with `workspace_` prefix
- **Workspace Store** (`useWorkspaceStore`) — Zustand store with persist middleware for workspace state management (create, update, delete, switch, search)
- **WorkspaceSwitcher** — Sidebar dropdown with workspace list, inline create, color-coded dots, collapsed mode support, keyboard navigation
- **WorkspaceManagerModal** — Full CRUD modal with list/create/settings views, inline rename, delete confirmation with project migration warning, color picker
- **ProjectService Integration** — Projects are workspace-scoped; `createProject` auto-assigns to current workspace; `moveProjectBetweenWorkspaces` support added
- **Data Migration** — Default workspace auto-created on first run; existing projects assigned to default workspace idempotently

#### Workspace-Level Settings

- **Settings Resolution Types** — `OverridableSettingKeys`, `ResolvedSetting<T>`, `SettingSource` for layered settings hierarchy
- **SettingsResolutionService** — Resolves settings in order: workspace-level → global-level → hard-coded defaults; type-safe per-key resolution with source tracking
- **WorkspaceSettingsPanel** — Toggle-based override panel for 6 overridable settings (autoSave, autoSaveInterval, defaultExportFormat, defaultExportQuality, compactMode, enableExperimentalFeatures) with "Reset All to Global" button
- **`useResolvedSettings` Hook** — Returns resolved settings for current workspace context with source tracking per key, stale-closure guards, and fallback to global settings

#### Remote Plugin Registry Foundation

- **Registry Types** (`src/core/types/registry.ts`) — `RegistryEntry`, `RegistryIndex`, `RegistrySearchParams`, `RegistrySearchResult`, `RegistryConfig`, `RegistryCategory` (9 categories), `RegistrySortField`
- **RegistryService** — Singleton service for fetching/caching remote registry index (static JSON), search/filter with pagination, TTL-based cache, graceful offline fallback
- **Registry Store** (`useRegistryStore`) — Zustand store for registry browsing state (entries, search, categories, tags, selection, loading/error)
- **RegistryBrowser** — Full browse/search panel with real-time search, category/sort filters, paginated grid of entry cards, entry detail panel with stats/permissions/tags, disabled install button ("Coming in v2.0")
- **RegistryEntryCard** — Card component with category badge (color-coded), star rating, download count, size, date, tags
- **Registry Configuration** — `registryUrl` field added to settings store; configurable registry URL in Settings → General with validation

#### Plugin Signing System (Ed25519)

- **Plugin Signing Types** — `PluginSignature`, `PluginVerificationResult`, `PluginTrustLevel` ('trusted' | 'untrusted' | 'unsigned' | 'invalid') added to plugin type system
- **Crypto Utilities** (`src/core/utils/pluginCrypto.ts`) — Ed25519 key generation, manifest signing, signature verification using Web Crypto API (SubtleCrypto); deterministic field ordering; ECDSA P-256 fallback for environments without Ed25519 support
- **Trusted Keys Store** (`src/core/config/trustedKeys.ts`) — Bundled trusted public key entries for signature verification
- **PluginService Integration** — Signature verification on plugin load; `trustLevel` field set per plugin; `getTrustLevel()`, `refreshTrustLevel()`, `getPluginsByTrust()` methods added; soft enforcement (warnings only) in v1.9.0
- **TrustBadge** — Shield icon badge component (green=trusted, amber=untrusted, gray=unsigned, red=invalid) with tooltip and accessible screen reader text; shown next to plugins in PluginList

### Changed

- **Sidebar** — WorkspaceSwitcher added above "Current Project" section; new `onOpenWorkspaceManager` prop
- **SettingsModal** — New "Registry" tab for RegistryBrowser; registry URL configuration in General tab
- **PluginList** — TrustBadge rendered next to each plugin name
- **App.tsx** — Workspace manager modal state and render; `onOpenPlugins` callback now opens Settings (plugins tab)
- **Plugin barrel exports** updated with RegistryBrowser, RegistryEntryCard, TrustBadge

### Engineering

- 22 new files created across types, services, stores, utilities, config, hooks, and UI components
- 13 existing files modified for integration
- Full unit test coverage for workspace service, workspace store, registry service, settings resolution, and crypto utilities
- 0 type errors, 0 lint errors, all tests passing

---

## [1.8.0] - 2026-02-15

**Theme**: Workflow Automation & Batch System

### Added

#### Batch Prompt Generation

- **BatchPromptService** — Generate multiple prompt variations from a single idea with configurable count, target model, and creativity settings
- **BatchGeneratorModal** — Full modal UI for batch generation with progress tracking and inline results
- **Batch Prompt Store** (`useBatchPromptStore`) — Zustand store managing batch state, progress, and results

#### Multi-Scene Export

- **SceneExportService** — Export individual scenes or all scenes in bulk; supports JSON, TXT, and Markdown formats with per-scene or consolidated output
- Export includes scene metadata (duration, shot count, transition info)

#### Export Profiles

- **Model Profiles Config** (`modelProfiles.ts`) — 7 pre-configured export profiles: 4 Veo (Cinematic, Social, Abstract, Fast Draft) + 3 Sora (Cinematic, Social, Extended)
- `applyProfile()` merges profile defaults into PromptState with one call
- Profile metadata includes recommended aspect ratios, max duration, and tags

#### Project Export Bundles

- **ProjectBundleService** — Package entire projects into zip bundles with manifest.json, scene exports, settings, and version metadata
- Configurable: include/exclude scenes, settings, history
- Validation and manifest generation for reproducible builds

#### CLI Mode for Headless Generation

- **CLI Entry Point** (`src/cli/index.ts`) — Node.js CLI with `generate`, `export`, and `profiles` commands
- **Generate Command** — `veo generate --idea "..." [--profile, --api-key, --format, --offline]` for API-powered or offline prompt generation
- **Export Command** — `veo export --input file.json --format markdown` for format conversion
- **Profiles Command** — `veo profiles` to list available model profiles
- API key resolution chain: `--api-key` flag → `VEO_API_KEY` env → `GEMINI_API_KEY` env → error
- Offline mode builds prompts locally without API calls
- Output formats: JSON, TXT, Markdown; pipe-friendly (stdout/stderr separation)
- Uses Node.js built-in `parseArgs` — zero additional CLI dependencies

#### Job Queue & Background Processing

- **JobQueueService** — Priority-based job queue with configurable concurrency, automatic retries, and timeout handling
- **Job Queue Store** (`useJobQueueStore`) — Zustand store for reactive job status tracking
- **JobsPanel** — Sidebar panel showing active/completed/failed jobs with progress bars and action buttons

### Engineering

- 226 new unit tests across 7 test files (28 CLI + 17 batch + 46 scene + 58 profile + 53 bundle + 24 queue)
- `tsx` added as dev dependency for CLI execution
- Package version bumped to 1.8.0
- 0 type errors, 0 lint warnings

---

## [1.7.0] - 2026-02-14

**Theme**: Architecture Hardening, Plugin API v1 & Project Intelligence Layer

### Added

#### Project Intelligence

- **Project Health Scoring** — 4-dimension health score (Content Completeness, Prompt Quality, Timeline Completeness, Project Organization) with tier system (Excellent/Good/Needs Work/Critical) and circular progress badge
- **Scene Consistency Validator** — Validates character/location references, transition patterns, duration sanity (zero/negative, >60s), style drift detection, and cross-scene character continuity
- **Timeline Integrity Checker** — Detects timeline gaps (>0.1s), clip overlaps, orphan clips referencing deleted shots, and unlinked shots without timeline clips
- **Dependency Map Visualization** — SVG radial layout graph showing project → characters → locations → shots → clips dependency relationships with color-coded nodes and edge types
- **Diagnostics Panel** — Full modal panel with 3 tabs (Issues, Health Score, Dependency Map), severity/category filtering, dismissable issues with fix actions
- **Health Badge** — Compact circular SVG progress indicator for sidebar with color-coded health tier

#### Analysis Engine

- **Project Analysis Service** (`projectAnalysisService`) — Singleton orchestrator running health scoring, scene consistency, timeline integrity, and dependency mapping in a single pass
- **Analysis Worker** (`analysisWorker.ts`) — Web Worker for background analysis with 30s timeout and synchronous fallback
- **Diagnostics Store** (`useDiagnosticsStore`) — Zustand store with severity/category filtering, auto-analyze toggle, issue dismissal, and computed selectors

#### Prompt Quality Refinement

- **Quality Dimension Breakdown** — `QualityDimension` interface with 5 refined scoring dimensions: Core Content (30), Visual Style (20), Cinematic Properties (20), Environment & Lighting (20), Character & Constraints (15)
- **New Scoring Criteria** — Detailed Vision (idea > 100 chars), Custom Art Style, Sensory Details, Character Nuances, Visual DNA Lock, Voice Direction

#### Documentation

- **Plugin API Reference** (`docs/PLUGIN_API.md`) — Comprehensive API documentation covering StudioPlugin contract, manifest schema, PluginContext, all API surfaces (UI, Data, Export, Settings, Storage, Events, Logger), permission system, health tracking, semver engine, internal plugins, lifecycle state machine, and full type reference
- **Architecture Diagrams v2** (`docs/ARCHITECTURE_DIAGRAMS.md`) — New plugin system architecture diagram, plugin error boundary flow diagram, and service layer architecture diagram
- **Extension Development Guide** (`docs/PLUGIN_DEVELOPMENT.md`) — Rewritten with StudioPlugin interface examples, internal plugin pattern, version compatibility ranges, health tracking documentation, and 4 complete example plugins (Hello World, Markdown Export, Prompt Enhancer, Internal Studio)

#### Types

- **Diagnostic Types** (`src/core/types/diagnostics.ts`) — 18 new types/interfaces: `DiagnosticIssue`, `DiagnosticSeverity`, `DiagnosticCategory`, `ProjectHealthScore`, `HealthTier`, `HealthDimension`, `SceneConsistencyResult`, `ShotConsistencyDetail`, `TimelineIntegrityResult`, `TimelineGap`, `TimelineOverlap`, `DependencyMap`, `DependencyNode`, `DependencyEdge`, `AnalysisResult`, `AnalysisRequest`, `AnalysisWorkerMessage`

#### Testing

- **26 new unit tests** for `projectAnalysisService` covering health scoring, scene consistency, timeline integrity, dependency map, quickHealthCheck, and issue sorting
- **Total: 202 tests passing across 15 files**

### Changed

#### UI Integration

- **Sidebar** — Added "Diagnostics" nav item with issue count badge
- **App.tsx** — Lazy-loaded DiagnosticsPanel with Suspense boundary, wired diagnostics store

#### Documentation

- **Architecture Diagrams** — Updated to v2 with plugin system, error boundary flow, and service layer visualizations
- **ARCHITECTURE.md** — Added Plugin System section with component file map, updated test count to 202 tests across 15 files, corrected bundle size reference
- **PLUGIN_DEVELOPMENT.md** — Migrated from function-based hooks to typed `StudioPlugin` interface pattern, added `engineVersion` semver range documentation, added crash isolation section, added internal plugin registration pattern

#### Quality

- **0 lint warnings**, **0 type errors**, **202 tests passing**, build passing (655 KB main chunk)

## [1.6.0] - 2026-02-14

**Theme**: Performance & Stability — Make the system fast, reliable, and scalable.

### Added

#### Performance

- **Performance Marks** — `performance.mark/measure` instrumentation for app startup, prompt generation, and export-prompt flows via `performanceService`
- **ShotCard Component** — React.memo'd shot row extracted from StoryBoard (~180 lines), prevents unnecessary re-renders
- **useRafDebounce Hook** — requestAnimationFrame-based debounce for high-frequency timeline events (scrub, drag, scroll)
- **Bundle-Size Budget CI** — New CI step enforcing 800 KB main chunk / 3,000 KB total thresholds

#### Plugin System

- **StudioPlugin Interface Contract** — Formal `StudioPlugin` interface with typed `activate`, `deactivate`, and `dispose` lifecycle hooks
- **Plugin Health Tracking** — `PluginHealth` type with status (healthy/degraded/crashed), crash count, auto-disable at 3 crashes
- **PluginErrorBoundary** — Specialized error boundary for plugin crash isolation with retry/disable controls
- **Semver Utility** — Lightweight semver parser supporting exact, caret (`^`), tilde (`~`), and gte (`>=`) range matching
- **Plugin Data API Wiring** — `getProjects()`, `getProject()`, `saveProject()`, `getHistory()`, `getTemplates()` delegate to real services via dynamic imports
- **Plugin State Filtering** — Studios hide when parent plugin is disabled; `pluginService` tracks UI element ownership
- **Video Generation Studio Plugin** — Decoupled from core using `useVideoStore` and `videoGenerationService`

#### Architecture

- **App.tsx Decomposition** — 1,456 → ~612 lines via 7 extracted hooks and section components
- **Typed Electron Bridge** — `getElectron()` and `isElectronEnvironment()` replace all `(window as any).electron` casts
- **Custom Test Utilities** — Shared render with providers and userEvent setup
- **Extracted Hooks** — `usePromptOptions`, `useHelpPanel`, `useSafeMode`, `useGenerationState`, `useToastManager`, `useAppInitialization`, `useAppHandlers`
- **Database optimize()** — History trimming (configurable max entries) + orphan record removal
- **UI Component Consolidation** — Merged legacy `src/components/ui/` into `src/shared/components/ui/`; deleted 12 dead components

#### Stability

- **Safe Mode Reset IPC** — `reset-safe-mode` IPC handler + preload API; exit safe mode resets both localStorage and Electron crash counter
- **Migration Hydration Test** — 5 tests verifying legacy persisted data hydration
- **PR Changelog Validation CI** — Enforces `CHANGELOG.md` updates on PRs with code changes

#### Testing

- **Test Coverage: 44 → 176 tests** across 14 test files
- **Semver Tests** — 15 tests for `parseSemver`, `compareSemver`, `satisfiesSemver`
- **Plugin Lifecycle Tests** — 16 tests: health tracking, version compatibility, typed lifecycle, manifest validation
- **Database Service Tests** — 22 tests for optimize, history trimming, orphan cleanup
- **Template Manager Tests** — 24 tests for CRUD, validation, import/export
- **Autosave Service Tests** — 26 tests for auto-save lifecycle, debounce, recovery
- **History, Toast, Error Handler Tests** — 25 tests across 3 files
- **Playwright E2E Infrastructure** — 9 tests across smoke and workflow specs

### Changed

#### Performance

- **60% Main Bundle Reduction** — Main chunk from 1,595 KB → 655 KB via dynamic `import()` for FFmpeg, MediaPipe, and Transformers
- **Vite Chunk Splitting** — 4 manual chunks: `vendor` (React), `state` (Zustand), `export` (jsPDF/JSZip), `collaboration` (Yjs)
- **StoryBoard Optimization** — `<ShotCard>` component with `useCallback` to reduce re-render cost

#### Security Hardening

- **Electron `webSecurity`** — Changed from `false` to `true`, closing a critical security gap
- **Electron `sandbox`** — Enabled `sandbox: true` for renderer process isolation
- **DevTools** — Now conditional on `!app.isPackaged` (disabled in production)

#### Stability & UX

- **Safe Mode Threshold** — Increased from 2 to 3 abnormal exits before triggering safe mode
- **Hotkey Conflict Resolution** — `RESERVED_COMBOS` set, modal suppression, browser-native undo/redo passthrough
- **Settings Store Partialize** — `useSettingsStore` excludes `apiKey` from IndexedDB persistence
- **Blob URL Lifecycle Cleanup** — `useSceneAmbience`, `useDirectorsChain`, and StoryBoard SFX track and revoke blob URLs on unmount
- **Yjs Race Condition Mitigation** — `AbortController` cancels stale connection attempts; stale-closure guards on callbacks

#### Plugin System

- **Typed Plugin Instances** — `Plugin.instance` typed as `StudioPlugin` instead of `any`
- **Direct Lifecycle Dispatch** — Plugin hooks invoked via typed interface methods instead of dynamic string-based dispatch
- **All 3 Studio Plugins** — `VideoStudioPlugin`, `AudioStudioPlugin`, `ImageStudioPlugin` implement `StudioPlugin` interface
- **Semver Engine Compatibility** — `checkVersionCompatibility()` uses proper semver comparison

#### Type Safety

- **TypeScript Errors: 68 → 0** — Full type resolution across all services
- **`as any` Casts: 69 → 62** — Replaced with proper typing
- **`tsconfig.json`** — Added `forceConsistentCasingInFileNames: true`

#### CI & DevOps

- **LF Line Endings** — `.gitattributes` enforces LF across all text files
- **GitHub Actions** — Updated `actions/checkout`, `actions/setup-node`, `actions/upload-artifact` to v6
- **Dependabot Changelog Exemption** — Dependabot PRs no longer blocked by changelog validation
- **ESLint Plugins** — Added `eslint-plugin-react`, `eslint-plugin-react-hooks`, `eslint-plugin-jsx-a11y`
- **0 lint warnings**, **0 type errors**, build passing (655 KB main chunk)

#### Architecture Cleanup

- **Eliminated Duplicate State** — `currentProjectId`/`currentProjectName` derived from `useProjectStore`
- **Named Export** — `App.tsx` converted from default to named export
- **Project Store** — Added `clearCurrentProject()` action
- **Toast Warning Type** — `ToastMessage.type` now supports `'warning'` with amber styling

### Fixed

- **Dependency Refresh** — Clean `node_modules` reinstall resolving broken vite binary and stale dependency tree
- **Nested Directory Cleanup** — Removed accidentally cloned nested directory that doubled ESLint warnings
- Null-safety fixes in `geminiService`, `pluginService`, `updateService`, `cameraPhysics`
- Fixed `ApiErrorType` string enum reverse lookup in `errorHandler`
- Fixed `VideoGenerationProgress` stage key indexing
- Fixed `SettingsModal` optional `onApiKeySet` prop forwarding
- Fixed `updateService.electronDownload` to match `ElectronAPI` signatures

## [1.5.0] - 2026-02-10 (Merged into v1.6.0)

### Added

- **Panel Error Boundaries (baseline)** - Studio and overlay failures are now isolated at panel level instead of collapsing the full app shell.
- **Performance Profiler Service (baseline)** - Added `performanceProfiler` for hydration and studio-open latency measurements with structured log output.
- **v1.5.0 Workflow Plan** - Added sprint-level implementation plan at `.agent/workflows/v1.5.0-performance-stability.md`.
- **Electron Safe Mode (baseline)** - Added crash-loop and manual (`--safe-mode`) detection path with renderer-visible status for stability-first startup.

### Changed

- **Studio Opening Path** - Added studio-open timing marks in modal/studio orchestration for initial performance baseline.
- **Lazy Overlay Loading** - Global Search, Variables, and New Project Wizard now lazy-load only when opened.
- **Studio Loading UX** - Replaced blocking backdrops with structured loading skeletons for heavy studios.
- **Safe Mode UX** - Added safe-mode notice in Settings and temporary blocking of heavy studios when safe mode is active.

## [1.1.0] - 2026-02-09

### Added

- **Centralized Settings Store** - Persistent settings system with IndexedDB storage
  - Auto-save configuration
  - API settings management
  - UI preferences (tooltips, compact mode)
  - Performance settings
  - Export preferences
  - Privacy controls
- **Structured Logging System** - Comprehensive logging service with multiple log levels
  - Console output with appropriate styling
  - In-memory log buffering (last 1000 entries)
  - File output for errors in Electron
  - Log export functionality
  - Configurable log levels (DEBUG, INFO, WARN, ERROR, FATAL)
- **Enhanced Error Handling** - Integrated logging into error handler
  - Automatic error logging with context
  - Improved error categorization
  - Better error messages for users
- **CI/CD Pipeline** - Automated build and release system
  - GitHub Actions workflow for Linux and Windows builds
  - Automatic artifact upload to releases
  - Release notes extraction from CHANGELOG
- **Documentation** - Comprehensive project documentation
  - CHANGELOG.md with full version history
  - CONTRIBUTING.md with development guidelines
  - LICENSE file (MIT)
  - Issue templates (bug report, feature request)
  - Pull request template
  - Workflow documentation
- **Project Structure** - Improved organization
  - `.github` directory with templates and workflows
  - `.agent/workflows` for development workflows
  - Better separation of concerns

### Changed

- **Version Scheme** - Switched to semantic versioning starting from 1.1.0
  - Previous version 3.5.0 represents pre-roadmap state
  - All future versions follow strict semver
- **State Management** - Enhanced Zustand store architecture
  - Persistent settings separated from app state
  - Better state hydration/dehydration
- **Error Logging** - All errors now logged with appropriate context
  - Network and service errors logged as warnings
  - Critical errors logged with full stack traces

### Fixed

- Improved error handling throughout the application
- Better TypeScript type safety in error handling
- Consistent logging across all services

### Documentation

- Complete CHANGELOG with historical changes
- Development guidelines in CONTRIBUTING.md
- Issue and PR templates for better collaboration
- CI/CD documentation in workflow files

## [1.4.0] - 2026-02-10

### Added - v1.4.0 Week 5: Auto-Update System + Release Channels

- **Auto-Update Service** - Automatic update detection and installation
  - GitHub Releases API integration for update checking
  - Semantic version comparison for update detection
  - Platform-specific asset detection (Linux AppImage, Windows EXE)
  - Download progress tracking with real-time updates
  - Configurable auto-check intervals (30 minutes to 24 hours)
  - Update notification system with subscription pattern
  - LocalStorage persistence for user preferences
  - Background update downloads
  - Install and restart functionality
- **Release Channel System** - Multi-channel release management
  - Stable channel for production-ready releases
  - Beta channel for early access to new features
  - Dev channel for latest development builds
  - Channel-specific update filtering
  - Channel switcher in settings
  - Pre-release detection and tagging
- **Update UI Components** - User-friendly update management
  - UpdateNotification component with toast-style notifications
  - Download progress indicator with percentage
  - Changelog preview in notification
  - "Remind Me Later" and "Install Now" options
  - UpdateSettings panel with comprehensive controls
  - Release channel selector with descriptions
  - Auto-check, auto-download, and auto-install toggles
  - Manual "Check for Updates" button
  - Last check timestamp display
- **Electron Integration** - Desktop app update support
  - IPC handlers for download and install operations
  - Download manager with progress reporting
  - Platform information exposure (OS, architecture, version)
  - Secure context bridge with preload script
  - Install and restart functionality
  - Background download support
- **Configuration & Types** - TypeScript support and environment setup
  - Vite environment variable declarations
  - Electron API interface definitions
  - App version injection from package.json
  - Comprehensive type safety for update system
  - UpdateConfig, ReleaseInfo, and UpdateStatus interfaces

### Changed

- **Vite Configuration** - Enhanced build configuration
  - Inject app version from package.json into environment
  - Version available at `import.meta.env.VITE_APP_VERSION`
- **Electron Main Process** - Enhanced with update capabilities
  - Added IPC handlers for update operations
  - Download manager with progress events
  - Platform information API
  - Preload script for secure renderer communication
- **App Integration** - Update system initialization
  - UpdateNotification component rendered at app root
  - Update service initialized on app mount
  - Cleanup on app unmount

### Technical

- **Services Added**:
  - `updateService.ts` - Update detection, download, and installation
- **Components Added**:
  - `components/updates/UpdateNotification.tsx` - Update notification UI
  - `components/updates/UpdateSettings.tsx` - Update settings panel
- **Electron Files Added**:
  - `electron/preload.cjs` - Secure context bridge for updates
- **Types Added**:
  - `vite-env.d.ts` - Vite and Electron API type declarations
- **Configuration Updated**:
  - `vite.config.ts` - Version injection and environment setup
  - `electron/main.cjs` - IPC handlers and download manager
- **Features**:
  - Multi-channel release support (stable/beta/dev)
  - Automatic update detection and notification
  - Download progress tracking
  - One-click install and restart
  - Configurable auto-update behavior
  - Platform-specific installer detection
  - Changelog preview before update
  - User-controlled update preferences

### Documentation

- Created Week 5 implementation summary
- Documented update service API
- Added update flow documentation
- Documented release channel system

### Added - v1.4.0 Week 4: Plugin Architecture Foundation

- **Plugin System Core** - Extensible plugin architecture
  - Plugin manifest schema (JSON) with metadata, permissions, and extension points
  - Plugin lifecycle management (load, unload, activate, deactivate)
  - Plugin state tracking (unloaded, loaded, active, inactive, error)
  - Plugin versioning and engine compatibility checks
  - Plugin dependency management
  - Comprehensive TypeScript type definitions for plugin development
- **Plugin Permission System** - Granular permission control
  - 15+ permission types for fine-grained access control
  - Storage permissions (read, write, full access)
  - Data permissions (projects, history, templates - read/write)
  - UI permissions (sidebar, toolbar, modal registration)
  - Event permissions (subscribe, publish)
  - Export permissions for custom formats
  - Permission validation before API access
  - Permission caching for performance
- **Plugin API** - Rich API for plugin developers
  - UI API: Register sidebar items, toolbar buttons, and modals
  - Data API: Access projects, history, and templates
  - Export API: Register custom export formats
  - Settings API: Plugin-specific configuration management
  - Storage API: Isolated plugin data storage with IndexedDB
  - Events API: Subscribe and publish application events
  - Logger API: Structured logging for plugins
  - Notification API: Show user notifications
- **Plugin Manager UI** - User-friendly plugin management
  - Plugin list with state indicators (active, inactive, error)
  - Plugin details view with metadata and permissions
  - Install plugin from manifest JSON
  - Activate/deactivate plugins with one click
  - Uninstall plugins with confirmation
  - Plugin settings configuration
  - Extension points visualization
  - Error display for failed plugins
  - Responsive design for all screen sizes
- **Plugin Storage** - Isolated data storage
  - IndexedDB-based storage per plugin
  - Namespaced keys to prevent conflicts
  - Full CRUD operations (get, set, delete, clear, keys)
  - Permission-based access control
  - Persistent storage across sessions
- **Plugin Events** - Event-driven architecture
  - Subscribe to application events
  - Publish custom plugin events
  - Event handler registration and cleanup
  - Error handling in event handlers
  - Permission-based event access
- **Example Plugins** - Reference implementations
  - Hello World plugin - Basic structure and lifecycle
  - Markdown Export plugin - Custom export format
  - Prompt Enhancer plugin - Data access and UI integration
  - Complete manifest examples with all features
- **Plugin Development Documentation** - Comprehensive guide
  - Plugin structure and manifest schema
  - Permission system documentation
  - API reference with code examples
  - Lifecycle hooks explanation
  - Best practices and security considerations
  - Example plugins with step-by-step tutorials
  - Publishing guidelines (coming soon)
- **Sidebar Integration** - Plugin access in navigation
  - Plugins menu item in sidebar
  - Quick access to Plugin Manager
  - Plugin count badge (future enhancement)

### Changed

- **Sidebar Component** - Added Plugins navigation item
  - New `onOpenPlugins` prop for plugin manager access
  - Plugins menu item between Templates and Storyboard
  - Puzzle icon for plugins
- **Type System** - New plugin type definitions
  - `types/plugin.ts` with comprehensive interfaces
  - Plugin manifest, context, API, and registry types
  - Extension point and permission type definitions

### Technical

- **Services Added**:
  - `pluginService.ts` - Plugin lifecycle and API management
- **Stores Added**:
  - `pluginStore.ts` - Plugin state management with Zustand
- **Components Added**:
  - `PluginManager.tsx` - Plugin management UI
  - `InstallPluginModal.tsx` - Plugin installation dialog
- **Types Added**:
  - `types/plugin.ts` - Plugin system type definitions
- **Examples Added**:
  - `examples/plugins/hello-world/` - Basic plugin example
  - `examples/plugins/markdown-export/` - Export format plugin
  - `examples/plugins/prompt-enhancer/` - Advanced plugin example
- **Documentation Added**:
  - `docs/PLUGIN_DEVELOPMENT.md` - Plugin development guide
  - `examples/plugins/README.md` - Example plugins overview
- **Features**:
  - Plugin loading and lifecycle management
  - Permission-based API access
  - Isolated plugin storage
  - Event-driven plugin communication
  - Plugin settings management
  - Extension point system
  - Plugin Manager UI
  - Example plugins for reference

### Documentation

- Created comprehensive plugin development guide
- Documented plugin manifest schema
- Added API reference with examples
- Documented permission system
- Added best practices and security guidelines
- Created example plugins with documentation

### Added - v1.4.0 Week 3: Accessibility Improvements

- **Keyboard Navigation System** - Full keyboard navigation support
  - Custom hooks for keyboard event handling (`useKeyboardNavigation`)
  - Focus trap implementation for modals and dialogs (`useFocusTrap`)
  - Roving tabindex navigation for lists and menus (`useRovingTabIndex`)
  - Tab/Shift+Tab navigation throughout the application
  - Escape key to close modals and dialogs
  - Enter/Space to activate buttons and controls
  - Arrow key navigation for interactive elements
- **Skip Links** - Accessibility navigation shortcuts
  - "Skip to main content" link for keyboard users
  - Visible on focus with smooth scroll behavior
  - Positioned at top of page for immediate access
- **Screen Reader Support** - Comprehensive ARIA implementation
  - ARIA labels for all interactive elements
  - ARIA live regions for dynamic content announcements
  - ARIA descriptions for complex components
  - Proper heading hierarchy (h1 → h2 → h3)
  - Screen reader-only text for context (`.sr-only` class)
  - ARIA utilities for managing accessibility attributes
  - Announcement system for user actions and state changes
- **Accessibility Context** - Global accessibility settings management
  - Reduced motion preference detection and control
  - High contrast mode with enhanced color contrast
  - Font size adjustment (75% to 200%)
  - Screen reader announcement toggle
  - Keyboard navigation enable/disable
  - Focus indicator visibility control
  - System preference detection (prefers-reduced-motion, prefers-contrast)
  - Persistent settings in localStorage
- **Accessibility Settings Panel** - User-facing accessibility controls
  - Comprehensive settings UI for all accessibility options
  - Real-time preview of accessibility changes
  - Reset to defaults functionality
  - Keyboard shortcuts reference guide
  - Screen reader announcements for setting changes
  - Responsive design for all screen sizes
- **WCAG 2.1 AA Compliance** - Color contrast and visual accessibility
  - Color contrast ratios: 4.5:1 for normal text, 3:1 for large text
  - WCAG AA compliant color palette for light and dark themes
  - Primary colors: Blue (#2563eb - 4.54:1 on white)
  - Semantic colors: Success (#059669), Error (#dc2626), Warning (#d97706)
  - Text colors with proper contrast ratios (15.3:1 to 3.54:1)
  - High contrast mode with black/white color scheme
  - Focus indicators with 3px amber outline (#fbbf24)
  - Minimum touch target size (44x44px) for interactive elements
- **Reduced Motion Support** - Respect user motion preferences
  - CSS class for reduced motion (`.reduced-motion`)
  - Media query support for `prefers-reduced-motion`
  - Disabled animations and transitions when enabled
  - Smooth scroll behavior override
  - Animation duration reduced to 0.01ms
- **Focus Management** - Enhanced focus indicators
  - Visible focus outlines (3px solid with 2px offset)
  - Focus-visible pseudo-class support
  - Custom focus color (amber #fbbf24)
  - Focus trap for modals and dialogs
  - Focus restoration after modal close
  - Keyboard navigation active state
- **ARIA Utilities** - Helper functions for accessibility
  - `generateAriaId()` - Generate unique ARIA IDs
  - `announceToScreenReader()` - Announce messages to screen readers
  - `setAriaExpanded()`, `setAriaPressed()`, `setAriaSelected()` - State management
  - `createLiveRegion()`, `updateLiveRegion()` - Live region management
  - `getFocusableElements()` - Query focusable elements
  - `trapFocus()` - Implement focus trapping
  - `createFocusRestorer()` - Restore focus after interactions
  - User preference detection (reduced motion, high contrast, dark mode)
- **Accessibility Styles** - Global WCAG-compliant CSS
  - Screen reader-only utility class (`.sr-only`)
  - Focus-visible styles for keyboard navigation
  - High contrast mode styles
  - Reduced motion styles
  - Accessible form input styles with clear states
  - Error and success message styles with icons
  - Loading state indicators
  - Accessible tooltip styles
  - Modal/dialog accessibility styles
  - Print styles for accessible printing

### Changed

- **App Integration** - Wrapped app with AccessibilityProvider
  - Accessibility context available throughout the application
  - Global accessibility styles imported
  - System preferences automatically detected on load
- **Index.tsx** - Updated app providers
  - Added AccessibilityProvider wrapper
  - Imported accessibility.css for global styles
  - Proper provider nesting (Accessibility → Onboarding → App)

### Technical

- **Components Added**:
  - `src/components/accessibility/SkipLink.tsx` - Skip to main content link
  - `src/components/accessibility/AccessibilitySettings.tsx` - Settings panel
  - `src/components/accessibility/index.ts` - Barrel export
- **Contexts Added**:
  - `src/contexts/AccessibilityContext.tsx` - Global accessibility state
- **Hooks Added**:
  - `src/hooks/useKeyboardNavigation.ts` - Keyboard navigation utilities
- **Utilities Added**:
  - `src/utils/ariaUtils.ts` - ARIA helper functions
- **Styles Added**:
  - `src/styles/accessibility.css` - WCAG 2.1 AA compliant styles
- **Features**:
  - Full keyboard navigation support
  - Screen reader compatibility
  - WCAG 2.1 AA color contrast compliance
  - Reduced motion support
  - High contrast mode
  - Adjustable font sizes
  - Focus management and trapping
  - ARIA live regions for announcements

### Documentation

- Updated CHANGELOG with v1.4.0 Week 3 features
- Accessibility utilities documented in code
- ARIA patterns and best practices implemented
- Keyboard shortcuts documented in settings panel

### Added - v1.4.0 Week 2: Onboarding Flow

- **Welcome Screen** - First-time user onboarding experience
  - Welcome modal on first launch with product highlights
  - Feature showcase with 4 key capabilities (Projects, Templates, Export, History)
  - Animated logo and gradient design
  - "Take the Tour" and "Skip for Now" options
  - Onboarding completion tracking in localStorage
  - Responsive design for mobile and desktop
- **Interactive Tutorial System** - Step-by-step guided tour
  - 6-step tutorial overlay with spotlight highlighting
  - Contextual tooltips positioned around target elements
  - Progress indicator showing current step (e.g., "Step 2 of 6")
  - Visual progress bar with gradient fill
  - Navigation controls (Previous, Next, Skip Tour, Finish)
  - Smooth animations and transitions
  - Backdrop with blur effect and spotlight cutout
  - Arrow indicators pointing to highlighted elements
  - Tutorial steps cover: Welcome, Create Project, Generate Prompt, Templates, Export, Advanced Features
  - Restart tutorial functionality from Help Panel
- **Help Panel** - Comprehensive help center
  - Searchable help topics with fuzzy search
  - Category-based organization (Getting Started, Features, Advanced, Troubleshooting)
  - Topic detail view with formatted content
  - Keyboard shortcuts reference
  - FAQ section
  - Direct topic/category navigation support
  - "Restart Tutorial" button in footer
  - Link to external documentation
  - Smooth slide-in animation from right
  - ESC key to close
  - Responsive design for all screen sizes
- **Contextual Help System** - Inline help throughout the UI
  - Context-aware help buttons (? icon) in prompt builder sections
  - Tooltip-based help with "Learn more" action
  - Integration with Help Panel for deep-dive topics
  - Help triggers on Prompt Idea and Reference Image inputs
  - Consistent styling and placement
  - Support for both tooltip and help panel navigation
- **Onboarding Context** - State management for onboarding flow
  - React Context API for global onboarding state
  - Persistent state in localStorage
  - Tutorial step tracking and navigation
  - Welcome screen shown/hidden state
  - Tutorial completion tracking
  - `startTutorial()`, `nextStep()`, `previousStep()`, `skipTutorial()` actions
  - `completeTutorial()`, `resetOnboarding()`, `restartTutorial()` methods
  - `setWelcomeShown()` and `goToStep()` utilities
  - Timestamp tracking for analytics
- **Keyboard Shortcuts for Help** - Quick access to help
  - `?` key opens Help Panel
  - `F1` key opens Help Panel
  - Global keyboard event handling
  - Help button in floating action buttons (bottom-left)

### Changed

- **Header Component** - Enhanced with tutorial integration
  - "Start Tutorial" button now connected to OnboardingContext
  - Proper tutorial restart functionality
- **ImageUploadInput Component** - Enhanced label support
  - Labels now support React nodes (not just strings)
  - Enables contextual help integration in labels
  - Improved TypeScript typing
- **App Layout** - Integrated onboarding components
  - WelcomeModal rendered at app root
  - TutorialOverlay rendered with portal
  - HelpPanel with topic/category support
  - Floating help button in bottom-left corner
  - Help panel state management with topic/category routing

### Technical

- **Components Added**:
  - `src/components/onboarding/WelcomeModal.tsx` - Welcome screen
  - `src/components/onboarding/TutorialOverlay.tsx` - Tutorial overlay
  - `src/components/onboarding/index.ts` - Barrel export
  - `src/components/help/HelpPanel.tsx` - Help center panel
  - `src/components/help/ContextualHelp.tsx` - Inline help buttons
  - `src/components/help/index.ts` - Barrel export
- **Contexts Added**:
  - `src/contexts/OnboardingContext.tsx` - Onboarding state management
- **Data Files Added**:
  - `src/data/tutorialSteps.ts` - Tutorial step definitions
  - `src/data/helpContent.ts` - Help topics and categories
- **Utilities Added**:
  - Tutorial step navigation logic
  - Help search with fuzzy matching
  - Category-based topic filtering
- **Styling**:
  - CSS custom properties for theming
  - Smooth animations and transitions
  - Responsive breakpoints for mobile
  - Gradient backgrounds and glassmorphism effects
  - Accessible focus states and hover effects

### Documentation

- Updated CHANGELOG with v1.4.0 Week 2 features
- Tutorial steps documented in code
- Help content structured and searchable
- Component props and interfaces documented

### Added - v1.4.0 Performance Optimization

- **Performance Optimization** - Code splitting and lazy loading for heavy studio components
  - Vite rollupOptions with manual chunk splitting (vendor, state bundles)
  - React.lazy() for heavy studio and modal components
  - Suspense fallback component for graceful loading states
  - Reduced initial bundle size through deferred loading

## [1.3.0] - 2026-02-23

### Added

- **Prompt History System** - Complete history tracking with IndexedDB storage
  - Automatic history capture on prompt generation with full metadata
  - History search and filtering by date, tags, favorites, and project
  - Favorite prompts feature with toggle
  - Tag management for history entries
  - History statistics dashboard (total entries, favorites, projects)
  - Export history to JSON or CSV
  - Import history from JSON
  - History cleanup with configurable max entries (1000)
  - Project-based history organization
- **Diff Comparison** - Side-by-side prompt comparison
  - Visual diff highlighting for text changes
  - Compare any two prompts from history
  - Restore from history functionality
  - Show changes in prompt structure (style, camera, scene, etc.)
  - Syntax highlighting for better readability
- **Project-Based Organization** - Multi-project workspace management
  - Create, edit, and delete projects
  - Project metadata (name, description, tags, status)
  - Project archiving and unarchiving
  - Project duplication with new name
  - Project search functionality with fuzzy matching
  - Default project auto-creation on first run
  - Project-specific history and settings
  - Recent projects tracking
- **Lightweight Local Database** - Enhanced IndexedDB architecture
  - Centralized database service with singleton pattern
  - Database migrations system with version tracking
  - Automatic schema upgrades
  - Database backup/restore functionality
  - Database size monitoring with storage API
  - Database health checks
  - Cleanup utilities for old entries
  - Export/import database to JSON
- **Structured API Export Mode** - API-ready export formats
  - JSON-API compliant format
  - cURL command generation
  - Code snippet generation (Python, JavaScript, TypeScript)
  - Batch export for multiple prompts
  - Export validation
  - Copy to clipboard functionality
- **Sidebar Navigation** - Improved navigation UX
  - Collapsible sidebar with smooth animations
  - Main navigation sections (Prompt Builder, History, Projects, Templates, Settings)
  - Active state highlighting
  - Responsive layout with sidebar offset
  - Quick access to key features
  - Project name display in sidebar
- **Global Search Service** - Fuzzy search across all content
  - Search across history and projects
  - Intelligent similarity scoring with multiple algorithms
  - Character-level and word-level matching
  - Search suggestions based on recent queries
  - Configurable search options (types, limit, threshold)
  - Result ranking by relevance score
- **Zustand State Management** - Dedicated stores for new features
  - `useProjectStore` - Project state management with persistence
  - `useHistoryStore` - History state management with filtering
  - Automatic initialization on app startup
  - Error handling with user notifications
- **Auto-Save Integration** - Seamless history tracking
  - Automatic save to history after prompt generation
  - Full metadata capture (style, camera, scene, character, audio)
  - Project association for all history entries
  - Background saving without UI blocking

### Changed

- Enhanced state management with project isolation
- Improved database performance with IndexedDB indexes
- Better error handling throughout new services
- Optimized queries for large datasets
- Main layout adjusted for sidebar navigation
- Database initialization moved to app startup

### Technical

- **Services Added**:
  - `historyService.ts` - History CRUD operations
  - `diffService.ts` - Text diff comparison
  - `projectService.ts` - Project management
  - `databaseService.ts` - Database abstraction layer
  - `apiExportService.ts` - API export utilities
  - `searchService.ts` - Global fuzzy search
- **Components Added**:
  - `HistoryPanel.tsx` - History browser with filters
  - `DiffViewer.tsx` - Side-by-side diff comparison
  - `ProjectManager.tsx` - Project CRUD interface
  - `Sidebar.tsx` - Navigation sidebar
  - `ApiExportModal.tsx` - API export dialog
- **Stores Added**:
  - `useProjectStore.ts` - Project state with IndexedDB
  - `useHistoryStore.ts` - History state with filtering
- **Icons Added**:
  - `code`, `document`, `menu` icons for new features

### Documentation

- Updated README with v1.3.0 features
- Added project management documentation
- Added history system guide
- Added API export documentation
- Updated progress tracking documents

## [1.2.0] - 2026-02-09

### Added

- **Template System** - Save, manage, and reuse prompt configurations
  - Create custom templates from current prompt state
  - Template library with search and filtering
  - Template categories and tags
  - Import/export templates as JSON
  - Duplicate and edit existing templates
  - Built-in starter templates (Cinematic, Documentary, Music Video, etc.)
- **Variable Placeholders** - Dynamic variables in prompts with auto-fill
  - Variable syntax: `{{variable_name}}` or `{{variable_name:default_value}}`
  - Built-in variables for character, location, time, camera, and style
  - Custom variable creation
  - Variable autocomplete suggestions
  - Variable validation and error handling
  - Variable import/export
- **Preset Management** - Reusable preset configurations
  - Preset categories (Camera, Lighting, Style, Character, Environment, Audio, Effects, Workflow)
  - 10+ built-in presets (Cinematic Camera, Golden Hour, Film Noir, etc.)
  - Preset favorites and recent tracking
  - Quick-apply preset buttons
  - Preset import/export
  - Preset versioning
- **Autosave & Recovery** - Automatic saving and crash recovery
  - Periodic autosave with configurable interval
  - Crash detection on startup
  - Recovery prompt with snapshot selection
  - Autosave history (last 5 versions)
  - Manual save points
  - Autosave indicator in UI
  - Force autosave option
- **Keyboard Shortcuts** - Comprehensive shortcut system
  - 20+ default shortcuts for common actions
  - Customizable shortcut keys
  - Shortcut conflict detection
  - Context-aware shortcuts
  - Shortcut help overlay (`?` key)
  - Import/export shortcut profiles
  - Enable/disable shortcuts globally
- **Enhanced Export** - Improved export with retry logic and multiple formats
  - Export queue with progress tracking
  - Retry logic with exponential backoff
  - Multiple formats: JSON, TXT, PDF, CSV, Markdown, XML, ZIP
  - Export validation
  - Batch export operations
  - Export history
  - Quick export for single files
- **GitHub Issue Templates** - Standardized community contributions
  - Bug report template with severity levels
  - Feature request template with priority
  - Documentation request template
  - Issue template configuration

### Changed

- Improved export reliability with queue system
- Enhanced error handling in all new services
- Better TypeScript type safety throughout

### Documentation

- Updated README with v1.2.0 features
- Added template system documentation
- Added preset management guide
- Added keyboard shortcuts reference
- Updated CONTRIBUTING.md with issue template usage

## [3.5.0-legacy] - 2026-02-09

> **Note:** This entry records the pre-roadmap application state. The semver v3.5.0 release is listed above.

### Added

- Windows build configuration
- Standalone desktop app with Electron
- Magic Mask feature with blocking generation
- Film emulation and B-roll generation
- "Takes" system for prompt variations
- Razor tool for splitting clips
- Global style lock with unlock icons
- Undo/redo functionality with modular effects
- Image-to-video bridging support
- Camera effects and frame extraction
- Visual DNA and Identity Lock features
- Script Studio functionality
- Text track type and caption support
- AI scene analysis and semantic search
- Chroma key effect and B-roll suggestions
- AI agent for storyboard control
- Lyric-to-video and audio visualizer features
- New Project Wizard
- Suno Music Studio integration
- Motion configuration for video clips
- Variables panel
- AI-powered director agent (chatbot)
- Color grading and ambience audio generation
- Scene bridging functionality
- Text overlay functionality
- Script doctor and title card generation
- Collaborative editing with Yjs
- Table read functionality
- Imagen inpainting and StyleTuner
- Location management features
- Concept image generation and video critique
- Asset library with keyboard shortcuts
- Video take switching and filtering
- SFX generation and EDL export
- FFmpeg video export
- Project management functionality
- Character Bank
- Batch video generation
- Visual DNA feature
- History panel with date filtering
- Video generation functionality
- Camera and action suggestions
- Copy to clipboard for prompt output
- Concept art generation support
- Global hotkeys
- Prompt variations and model comparison
- Audio upload and mix controls
- Tooltips and UI string integration
- Sora emulation optimization options
- Character cameo functionality
- Interactive tutorial
- Tabbed interface for prompt generation
- Sound effects intensity control
- Prompt refinement functionality
- Character action suggestions
- Custom preset functionality
- Advanced scene and character modifiers
- Sensory details and character nuances suggestions
- History feature
- Theme switching and light theme support
- Target model selection (Veo, Sora)
- Local state persistence
- Audio suggestions
- Image upload for Veo prompts
- Character detail suggestions
- Art style suggestions
- Skin tone and clothing validation
- Character mood and pose options
- Storyboard generation
- Series generation with placeholder support
- Suno AI song generation
- Image studio feature
- Save to history functionality
- Variations generation
- Character archetype selection
- Model selection for prompt generation
- Real-time sync and toast notifications

### Changed

- Refactored timeline and clip data structure
- Improved Suno generation and UI
- Enhanced song generation error handling
- Improved layout and responsiveness of tabs
- Consolidated character bank to Zustand store
- Improved error handling throughout the application
- Enhanced UI animations and visual feedback
- Updated README and USER_GUIDE for Veo Studio rebrand
- Improved prompt generation with validation
- Enhanced input validation and error handling
- Improved UI and added more generation options
- Updated dependencies

### Fixed

- SunoSongStudio empty lyrics handling
- UI layout and responsiveness issues
- Error handling and user feedback
- Download button error handling
- Various minor bugs and improvements

### Removed

- Unused semantic search code
- Deprecated Webpack CI workflow
- Voice assistant functionality (temporarily)
- Unused AI suggestion states and services

## [1.0.0] - Initial Release

### Added

- Initial Veo Prompt Generator project
- Basic prompt generation functionality
- Core UI components
- Gemini API integration
- Basic video analysis functionality

---

**Note:** Version 3.5.0-legacy represents the state before the structured roadmap implementation. Starting with v1.1.0, we follow strict semantic versioning and release discipline.
