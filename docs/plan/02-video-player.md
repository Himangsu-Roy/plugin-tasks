> Advice from ChatGPT plans (read in full on 1 Dec 2026). NOT confirmed decisions. Digest written by Claude, in English.

Source: "# Video Player Block — Complete Development Plan.txt" (3483 lines, 2 parts: Part A plan "Product 2 of 7", Part B "Complete Management System Blueprint"; Part B quotes older v2.2.0). ChatGPT advice, NOT user decisions.

## Vision
"Professional Video Playback Platform for WordPress" (not just a YouTube/MP4 player). Gallery = organize/display videos; Player = playback, streaming, controls, a11y, performance, viewer experience. Keep responsibilities separate; integration optional both ways (Gallery works without Player and vice versa).
Audience (top 3 first): Education/Course creators, Business/Video publishers, Agencies/developers. Also YouTube creators, membership sites, podcasters.

## Current state (as plan states)
- v2.3.0 (24 Nov 2026), 2,000+ installs, WP 6.5+, PHP 7.4+, tested 7.1.5 (Part B: 2.2.0, 8 five-star reviews).
- Free: HTML5 MP4/WebM/OGG, YouTube, Vimeo, responsive, basic controls, rewind/FF, restart, download toggle, PiP, AirPlay, poster, autoplay/mute, shortcode generator `[video_player id="123"]` (uses Player CPT), multiple players; Plyr-based.
- Pro: React player engine, Video.js, Vidstack, HLS, DASH, Mux, S3, DigitalOcean Spaces, BunnyCDN, Gallery, Playlist, Lightbox, Reels, Comparison, Testimonial Card, Transcript, multiple VTT, speed, lazy load, Google Cast, aspect ratio, shadows/borders.
- 2.3.0 added: Video/Poster Fit, Poster Position, draggable caption list, live YouTube/Vimeo editor preview, Vimeo quality menu, better lazy load, sidebar, mobile controls, empty-player fix.
- Plan's view: many controls already exist; do NOT make "more simple controls" the strategy. Needs architecture, presets, learning, analytics, source compatibility. Code quality unverified without audit.

## Competitors
Presto Player (100,000+ installs): presets, LMS controls, LearnDash progression, multilingual captions, branding, lazy load, global video hub, Bunny.net, analytics, HLS, chapters, private video. Lesson: they sell player + learning + branding + management + analytics. Do not copy everything; improve what they solve poorly. Differentiators: engine selection per source, presets/global settings, chapters/resume/LMS, HLS/DASH/Mux, multilingual captions+transcript, CTA/events, source-aware lazy load.

## Key technical decision
Source != Engine. Matrix: YouTube -> IFrame API; Vimeo -> Player SDK; MP4/WebM -> native/Plyr; OGG native; HLS -> native or hls.js; DASH -> dash.js engine; Mux -> Mux player/Video.js; S3/Bunny/Spaces are storage/delivery (format decides engine).
- NEVER use Video.js as universal YouTube engine.
- Vidstack 1.x is security-only until Jan 2028; docs recommend Video.js 10 (stable, UI/renderer split, not drop-in). Do NOT remove Vidstack now; don't make it sole foundation; prototype Video.js 10; audit current Video.js version.
- If user-selected engine unsupported, don't silently run another; show supported alternative.

## Features (Part A)
1 Global Player Preset Manager (P1 highest): ready-made/create/edit/duplicate/global default/per-player override/import-export/live preview; presets Default, Minimal, Professional, Education, Cinema. Free: basic presets; Pro: create/save/global/advanced/bulk apply.
2 Chapters & Timeline (P1): markers, titles, thumbnails, descriptions, skip intro/outro, timeline preview thumbs; seek via provider adapter. Free basic, Pro advanced editor.
3 Resume Watching/Progress (P1): localStorage for guests, user meta/custom table for logged-in; save on interval, not per second; LMS (Tutor, LearnDash, LifterLMS) later; progress != LMS completion. Free local resume; Pro user-based + LMS.
4 Subtitle & Accessibility (P1): multi-language, default lang, position, size, background, caption search, keyboard, screen reader, transcript navigation. Pro: styling, searchable transcript, subtitle packs, translation workflow.
5 Quality Manager (P1): auto/manual quality, only real renditions from manifest/provider API; YouTube/Vimeo/HLS selectors differ underneath; buffering/error info.
6 Video Analytics Dashboard (P1, Pro sales): plays, unique viewers (approx), watch time, completion, 25/50/75%, buffering, errors, CTA clicks; device/source breakdown, date filter, export. Tables wp_vpb_video_events, wp_vpb_analytics_daily; REST collector; keep existing GA4. Pro.
7 Interactive Video CTA (P2): time/chapter CTA, product button, hotspot, end screen, overlay, CTA analytics; disable gracefully per provider capability.
8 Private Video Access (P2): login/role/page/membership, signed/expiring URLs (Mux signed playback), server-side authorization. Hiding download/right-click/PiP is NOT security; no DRM claims.
9 Global Settings (P2): defaults + per-player override. Priority: Plugin Defaults > Global > Preset > Player > effective; document it.
10 Live Streaming (P3): states Upcoming > Live > Ended > Recorded, DVR, reconnect. Not now.

## Part B modules
Dashboard menus: Dashboard, Players, Presets, Sources, Playback Diagnostics, Analytics, Settings, Tools. Modules: Player Config Manager (saved players, duplicate/export/usage), Source Manager (validate URL/type, error reasons), Playback Engine Manager (PlaybackAdapterInterface + capability declaration), Preset Manager (Linked vs Snapshot presets, versioning), Playback Settings, Captions/A11y (VTT validation), Chapters (no duplicate start times), Resume (privacy, retention), Streaming/Quality, Access/Privacy (embed privacy, click-to-load, consent), Analytics+Diagnostics, Advanced features (Popup P2, End Screen P1, Sticky P2, Branded Overlay P2, Transcript P1, Featured Video P2, Playlist P2, Email Capture P3, VAST Ads P3).
Presets ideas: Course, Minimal, Marketing, Product Demo, Podcast, Full-width, Mobile-first.

## Architecture
Layers: Admin/Gutenberg > Player Config Core > Source Adapter > Playback Engine (Plyr/Native/Video.js) > Unified Playback Interface (mount/play/pause/seek/getCurrentTime/getDuration/setVolume/destroy) > UI > Services (analytics/progress/LMS/access) > frontend. Capability matrix hides unsupported UI. Proposed PHP folders includes/{Core,Sources,Engines,Presets,Access,REST,Database}; src/{blocks,components,engines,services,styles}. Do not move/rename files before repo audit.
Data: keep existing CPT + post meta for players, WP options for global, custom tables only for high-volume (wp_vpb_analytics_events, wp_vpb_playback_progress, wp_vpb_diagnostic_logs) after perf tests. schemaVersion on every config.
REST /v1/players, /presets, /sources/validate, /diagnostics, /analytics. Hooks vpb_before_player_render, vpb_after_player_render, vpb_register_playback_engine, vpb_register_source_provider, vpb_register_player_preset, vpb_player_configuration. JS events vpb:player-ready, play, pause, ended, error, quality-change.
Frontend: PHP render + poster fallback, load only needed engine near viewport, cleanup listeners.

## Free/Pro split
Free keeps core: HTML5/YouTube/Vimeo, responsive, controls, poster, shortcode, basic captions, basic presets, local resume, basic chapters, basic diagnostics/hooks. Pro: advanced engines, HLS/DASH, Mux, quality, native analytics, advanced CTA, LMS, signed playback, advanced presets, API/webhooks. Don't re-invent a feature already in Free/Pro under a new name; audit license matrix first. No locked core settings in Free; WP.org: no license-locked functionality in directory plugin.

## Roadmap
Part A: Phase 0 source audit (PHP, React, SCSS, dependencies; deliverables 7 reports) > P1 stabilize playback architecture (source detection, adapters, capability matrix, event standardization, cleanup, fallback) > P2 presets/chapters/subtitles > P3 resume/quality/timeline/skip/error/buffering > P4 LMS/membership/private/CTA/transcript > P5 analytics/GA4/export/API/webhooks > P6 AI (transcript, translation, chapters, summary) + live; no mandatory cloud dependency.
Part B: Phase 0 audit > 1 core+compat layer > 2 management dashboard > 3 source/engine adapters (HTML5, YouTube, Vimeo, HLS, DASH, Mux, storage, Video.js 10 prototype, Vidstack assessment) > 4 presets/experience > 5 streaming+resume > 6 access/analytics/diagnostics > 7 integrations/API > 8 QA/release. No durations given.
Priority rank: 1 source/engine architecture, 2 presets, 3 chapters, 4 resume, 5 subtitles, 6 quality, 7 analytics, 8 LMS, 9 private, 10 CTA, 11 global settings, 12 live, 13 AI, 14 API/webhooks. Final order: reliability > customization > learning > analytics/business > AI/cloud. First big target: Reliable Player Core + Source/Engine compatibility + Presets.

## Compatibility / migration
Preserve `[video_player id]` shortcode, block names, CPT slug, attributes, meta keys (read via adapter), URLs, posters, captions, Pro blocks/settings. Schema-version migration, never delete old data, rollback, Block Deprecation API, legacy renderer fallback, no design/behavior change without consent. Free works if Pro deactivated; Pro->Free keeps content. Automated regression test of old frontend output. Uninstall: option to keep data.

## Security / performance / privacy
SSRF protection (block private IPs, redirect/MIME validation), API keys/S3 secrets server-side and masked, nonce+capability+permission_callback, sanitize/escape, prepared SQL, XSS/CSRF tests. Lazy load, poster-first, conditional assets, dynamic engine imports, fixed aspect ratio (CLS). Privacy: consent/click-to-load embeds, anonymous analytics, no unneeded IP storage, retention, data export/delete. Analytics: dedupe, rate limit, batch.
Do not claim: DRM, guaranteed autoplay (browser policy), guaranteed unique viewers, same events from all providers. Player does not do library mgmt, hosting/transcoding, full LMS, own DRM, bypass YouTube/Vimeo restrictions.

## Other
KPIs: first player published, playback success/error rate, weekly active sites, Pro conversion/renewal. Release checklist (20 items) and browser matrix. Needs Free + Pro ZIP for audit (Free repo github.com/bPlugins/video-player-block-free).
