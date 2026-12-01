> Advice from ChatGPT plans (read in full on 1 Dec 2026). NOT confirmed decisions. Digest written by Claude, in English.

Source: "# All In One Image Viewer — Complet Development Plan.txt" (4079 lines, 2 parts: strategy plan + "Management System Blueprint"). Plan admits NO source ZIP was audited; all from wp.org/bplugins pages.

## Vision
"Interactive Image Experience Platform": one image to Explore/Inspect/Compare/Interact. Zoom, magnifier, image map/hotspots, 360 panorama, before/after, transform, masking, multi-layer overlay, annotation.
Boundaries: Image Gallery Block = many images; Image Viewer = ONE image interactive; 3D Viewer = 3D models; Video Player = video. Do not duplicate features across them.

## Current state (as plan states, 2026)
- wp.org slug image-viewer, v1.1.2, 300+ installs, 1 review 5/5, WP 6.5+, PHP 7.4+, tested 7.1.5, updated 17 Nov 2026.
- 4 modes: Zoom (zoom, pan, X/Y axis, start scale, step), Magnify (speed, timeout), Image Map (multi items, link, title, pos, W/H, drag-drop), Pano/Rotation (auto rotate, speed, controls). Block + shortcode [bpivb id=123] + do_shortcode, responsive/touch.
- Changelog: 1.0.5 hotspot annotation size/text; 1.0.8 XSS fix; 1.0.9 Interactive Image Accordion theme; 1.1.0 pano rendering fix + shortcode; 1.1.1 pano security (signed proxy) + 4 patterns (Product Detail with Zoom, Magnifier over Fine Detail, Interactive Floor Plan w/ 4 areas, 360 Panorama Tour); 1.1.2 admin UI/compat.
- bPlugins pro page: 8 premium styles, advanced zoom/pan, rotate/flip/adjust, masking, before/after, device-based viewport, multi-image overlay, hotspot annotations, aspect ratio/object-fit, typography, border/shadow/spacing. Price shown: $29 single, $79 3-site, $199 unlimited; 7-day trial mentioned.
- CONFLICT: wp.org says "Every feature is included for free. No pro version, no locked styles, no upsells" vs bplugins sells Pro. Plan: decide before building any Pro feature. Option A fully free (remove Pro claims) or Option B free plugin + separate paid add-on (free never locked; add-on installs independently; follows wp.org Guideline 5). Never remove existing free core.
- Unknown: whether CPT/table/storage exists; whether before/after exists in free zip (audit).

## Competitors
Draw Attention 20,000+ (image map, polygons, hover); WP VR 10,000+ (panorama tours, scenes); Magic Zoom Plus (commercial product zoom, Woo); SR Product 360 200+ (frame-sequence spin; different tech from equirectangular pano). Learn: Zoom+Map in one viewer; light single-image pano; Gutenberg-first product experience. Don't chase install counts; differentiate: Zoom+Magnify+Map+Pano in one plugin. Validate demand before product spin.

## Audience
Primary: ecommerce/product, real estate/architecture (floor plans). Growth: travel/hospitality, education/technical diagrams, photography/art. Start with ecommerce, real estate, interactive diagram.

## Features (10, priorities as stated)
1. Advanced Zoom & high-res engine (P1): smooth zoom, click/dblclick/wheel/pinch, fit, reset, max limit, step; preview url + highResolutionUrl loaded on demand. Free keeps basic; Pro advanced.
2. Advanced Image Map & Hotspot editor (P1): rect/circle/polygon/point, tooltip, popup, highlight, custom icon, groups, URL, description, multi-image, touch; percentage coords; SVG overlay. Pro: advanced editor/custom shapes/popup/layers.
3. Multi-scene 360 pano (P1/P2): scenes, navigation hotspots, initial yaw/pitch, fullscreen, gyroscope, scene menu. Keep security proxy. NOT full VR/tour platform; don't fight WPVR yet.
4. Before/After (P1): two images, h/v slider, labels, handle, keyboard. Already listed Pro; audit & improve existing, no new data system.
5. Transform, masking, layers (P2): rotate/flip/scale, circle/ellipse/rounded/polygon/custom CSS shape masks, overlays (opacity/order/position); one unified transform engine.
6. WooCommerce product viewer (P1/P2): Woo zoom, variation images, hotspots, detail popup. Simple product first, then variable. Free basic block; Pro hotspot/variation/overlay. No cart/checkout/inventory/pricing; Woo optional.
7. Presets & patterns (P1, install growth): Product Zoom, Detail Magnifier, Floor Plan, Panorama, Before/After, Infographic, Annotation, Product Feature Map; "Choose your image experience" picker on block insert; later save/duplicate/import/export presets. Snapshot preset default, Linked optional.
8. Deep zoom & tiled/IIIF (P3): start with IIIF/external tiled source, no own tiling server; only on proven demand.
9. Accessibility & mobile (P1): pinch, dbl tap, keyboard pan/zoom, hotspot keyboard nav, SR labels, focus, reduced motion, high contrast; WCAG 2.2; image drag must not block page scroll (touch-action).
10. Developer API (P3): viewer.reset/zoomIn/setScale/goToHotspot, events, import settings.

## Management blueprint (part 2)
Admin menu: Dashboard, All Viewers, Add New, Hotspots & Maps, Scenes, Presets, Patterns, Diagnostics, Settings, Tools. 14 modules: viewer config manager (CRUD, duplicate, usage refs, shortcode copy), image source manager, zoom/pan, magnify (lens size/ratio/shape), hotspot editor, pano scene manager, before/after, transform/mask/layers, presets, responsive/interaction, Woo, deep zoom, diagnostics/import/export, basic admin-only analytics (visitor tracking later, privacy/consent). Dashboard numbers must be real, not static.
Diagnostics: missing image, invalid URL, pano ratio (equirectangular 2:1 warning), hotspot out of bounds, failed proxy, broken shortcode ref.

## Architecture
Shared Viewer Core: config normalizer + schemaVersion, Image Source Resolver (attachment/external/preview/high-res), engines with mount/destroy/resize/reset/getState (zoom, magnify, image-map, panorama, comparison, transform), shared interaction/a11y layer. PHP folders (Core, Viewer, Sources, Engines, Security, Proxy, Presets, Migration...), React components (ViewerModeSelector, HotspotCanvas, SceneManager...), per-engine SCSS, REST /v1/viewers,/sources/validate,/hotspots,/scenes,/presets,/patterns,/diagnostics,/export,/import with permission_callback. Hooks bpivb_before_viewer_render, bpivb_after_viewer_render, bpivb_register_viewer_engine/mode, bpivb_viewer_configuration; JS events bpivb:viewer-ready, zoom-change, hotspot-click, scene-change, comparison-change, viewer-error. Check namespace conflicts. Don't move files before repo audit; no new CPT/table/REST/engine before audit report. No custom DB table until large data.

## Free/Pro (proposal)
Free: basic zoom, pan, magnifier, image map, basic single-scene pano, responsive controls, shortcode, basic patterns. Pro/add-on: premium styles, advanced zoom, rotate/flip, masking, before/after, device viewport, overlays, advanced hotspots, typography, custom design, multi-scene tour, advanced Woo, advanced reports. Matrix is not an order to lock; verify vs real free zip. Don't strip current free features.

## Roadmap (no durations given)
P0 audit (packaging, structure, modes, data, 4 patterns, security; status Existing/Partial/Broken/Missing/Duplicate/Refactor) -> P1 core arch + backward compat -> P2 zoom/magnify stabilisation -> P3 map/hotspot editor (polygon last) -> P4 pano reliability then multi-scene -> P5 comparison/transform -> P6 presets/patterns -> P7 Woo -> P8 deep zoom (only on demand) -> P9 dev API/diagnostics -> P10 security/QA/release/rollback.
Priority rank: 1 core arch, 2 zoom/magnify, 3 map editor, 4 mobile/a11y, 5 presets, 6 before/after (P1); 7 pano scenes, 8 Woo, 9 transform/mask, 10 overlay (P2); 11 deep zoom/IIIF, 12 AI & dev API (P3).
First release: zoom/magnify reliability, source manager, config manager, map editor, pano proxy security, 4 patterns, shortcode compat, responsive/a11y, original image preservation, diagnostics. Later: comparison, transform, presets, multi-scene, Woo. Long-term: deep zoom, IIIF, API, analytics, cloud.
Final first targets: config manager, reliable zoom/magnify, hotspot editor, secure pano, presets. Do one feature fully tested before next.

## Compatibility/migration
Preserve block name, attributes, zoom/magnify values, map items + hotspot positions, pano settings, image URLs, [bpivb id=123], 4 patterns, proxy behaviour, default mode. Versioned schema (v1/v2), legacy reader + adapter; migration failure falls back to legacy renderer; never delete original config; backup first; Free works if Pro off; plugin delete never deletes media.

## Security/performance
Pano proxy (1.1.0/1.1.1 fixes must never be removed): only images referenced by the viewer, signed token with expiry bound to viewer/image, no arbitrary URL, block private IP/localhost/redirect abuse (SSRF), MIME + size limit + timeout, same-site media loaded directly, safe cross-origin fallback, no admin permission for public visitors (earlier 401 bug). Sanitize hotspot URLs/HTML, no javascript: URLs, no arbitrary SVG upload (clip-path/safe SVG only), REST permission checks, never modify original attachment (effects at render layer). Perf: preview first, high-res on zoom, pano init in viewport, conditional per-mode JS/CSS, shared lib loaded once, cleanup listeners, test multiple panos (GPU/memory). Privacy: document external image loading; gyroscope permission; auto-rotate off option.

## Do NOT
Not an image gallery/library manager, not 3D viewer, not full VR platform, not Photoshop, no cloud hosting/transcoding, no claim that right-click block protects images, no own tiling server yet, no Woo cart/inventory/pricing or replacing Woo gallery, no visitor analytics in v1, no new Pro work before Free/Pro conflict decided, no big install targets (measure monthly downloads/activation instead).
KPIs: downloads, activation, first viewer published, zoom/hotspot/pano usage, viewer errors, weekly active sites, Pro conversion, support resolution. 28-item QA checklist; demo site, 4 mode demos, listing keywords (image zoom block, magnifier, image map, 360 panorama, floor plan, hotspot).
