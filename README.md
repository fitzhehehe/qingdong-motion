<p align="center">
  <img src="assets/og-cover.png" alt="Qingdong Motion" width="100%">
</p>

# Qingdong Motion

**[Live Showcase](https://qingdong-motion.pages.dev/)** · [All components](COMPONENTS.md) · [License](LICENSE)

151 zero-dependency animated UI components written in vanilla HTML, CSS and JavaScript. No React, no Tailwind, no build step. Each component is one HTML file you can open in a browser and copy from. The pages support light and dark themes, keyboard focus states and `prefers-reduced-motion`.

<p align="center">
  <img src="assets/preview-light.png" alt="Qingdong Motion showcase in the light theme" width="100%">
</p>

## What is inside

- **Zero dependencies.** Plain HTML, CSS and JavaScript. Drop a component into any page or framework.
- **One file per component.** Markup, styles and behavior live together, with comments marking where each part starts and ends.
- **Light and dark themes.** Components read shared CSS variables from [tokens/qingdong.css](tokens/qingdong.css). Pages start in the light theme and remember a saved choice.
- **Reduced motion.** Every component includes a `prefers-reduced-motion` rule that keeps it usable with movement removed.
- **Keyboard focus.** Interactive elements show a visible focus ring.
- **Nine categories:** Buttons, Toggles, Cards, Navigation, Forms, Feedback, Overlays, Text, Backgrounds.

## Quick start

1. Open any file under [components/](components/) in a browser, for example [components/buttons/magnetic-button.html](components/buttons/magnetic-button.html).
2. Copy the component markup between the `<!-- ==== Component markup ==== -->` comments.
3. Copy the CSS between the `/* ---- Component CSS ---- */` comments, and the JavaScript between the `/* ---- Component JS ---- */` comments if the component has any.
4. Paste them into your page, with the component styles after the shared tokens.

Each file also contains the shared tokens, a small demo frame and a theme toggle. Those parts are only there so the file works on its own; you do not need to copy them.

### Shared tokens

The tokens are inlined in every component file. If you use several components, you can load them once instead:

~~~html
<link rel="stylesheet" href="tokens/qingdong.css">
~~~

The token file defines the dark values by default. Add `data-theme="light"` to the `<html>` element to switch to the light theme:

~~~html
<html lang="en" data-theme="light">
~~~

## Categories

| Category | Count | Folder | Examples |
| --- | ---: | --- | --- |
| Buttons | 19 | [components/buttons/](components/buttons/) | [Magnetic Button](https://qingdong-motion.pages.dev/components/magnetic-button), [Slide to Confirm](https://qingdong-motion.pages.dev/components/slide-to-confirm), [Sync Check Button](https://qingdong-motion.pages.dev/components/sync-check-button) |
| Toggles | 15 | [components/toggles/](components/toggles/) | [Spring Toggle](https://qingdong-motion.pages.dev/components/spring-toggle), [Segmented Control](https://qingdong-motion.pages.dev/components/segmented-control), [Star Rating](https://qingdong-motion.pages.dev/components/star-rating) |
| Cards | 27 | [components/cards/](components/cards/) | [Fan Focus Deck](https://qingdong-motion.pages.dev/components/fan-focus-deck), [Accordion Focus Row](https://qingdong-motion.pages.dev/components/accordion-focus-row), [Spotlight Card](https://qingdong-motion.pages.dev/components/spotlight-card) |
| Navigation | 18 | [components/nav/](components/nav/) | [Sliding Tabs](https://qingdong-motion.pages.dev/components/sliding-tabs), [Path Step Nav](https://qingdong-motion.pages.dev/components/path-step-nav), [Dock Magnify](https://qingdong-motion.pages.dev/components/dock-magnify) |
| Forms | 21 | [components/forms/](components/forms/) | [Upload Progress Morph](https://qingdong-motion.pages.dev/components/upload-progress-morph), [OTP Digits](https://qingdong-motion.pages.dev/components/otp-digits), [Settings Disclose](https://qingdong-motion.pages.dev/components/settings-disclose) |
| Feedback | 24 | [components/feedback/](components/feedback/) | [State Morph Dots](https://qingdong-motion.pages.dev/components/state-morph-dots), [Progress Ring](https://qingdong-motion.pages.dev/components/progress-ring), [Stacked Toast](https://qingdong-motion.pages.dev/components/stacked-toast) |
| Overlays | 11 | [components/overlays/](components/overlays/) | [Spring Dialog](https://qingdong-motion.pages.dev/components/spring-dialog), [Command Palette](https://qingdong-motion.pages.dev/components/command-palette), [Side Drawer](https://qingdong-motion.pages.dev/components/side-drawer) |
| Text | 12 | [components/text/](components/text/) | [Value Swap Fade](https://qingdong-motion.pages.dev/components/value-swap-fade), [Scramble Decrypt](https://qingdong-motion.pages.dev/components/scramble-decrypt), [Word Rotate](https://qingdong-motion.pages.dev/components/word-rotate) |
| Backgrounds | 4 | [components/backgrounds/](components/backgrounds/) | [Aurora Wash](https://qingdong-motion.pages.dev/components/aurora-wash), [Animated Grid](https://qingdong-motion.pages.dev/components/animated-grid), [Particle Field](https://qingdong-motion.pages.dev/components/particle-field) |
| **Total** | **151** | | |

The full list, with a short description and a live demo link for every component, is in [COMPONENTS.md](COMPONENTS.md).

<details>
<summary>All 151 components</summary>

**Buttons** (19): [Confetti Button](components/buttons/confetti-button.html) · [Copy Button](components/buttons/copy-button.html) · [Hold to Confirm](components/buttons/hold-to-confirm.html) · [Like Burst](components/buttons/like-burst.html) · [Liquid Fill Hold](components/buttons/liquid-fill-hold.html) · [Loading Button](components/buttons/loading-button.html) · [Magnetic Button](components/buttons/magnetic-button.html) · [Morphing FAB](components/buttons/morphing-fab.html) · [Neon Trace Button](components/buttons/neon-trace-button.html) · [Paper Plane Send](components/buttons/paper-plane-send.html) · [Radial Quick Menu](components/buttons/radial-quick-menu.html) · [Reaction Picker](components/buttons/reaction-picker.html) · [Ribbon Burst](components/buttons/ribbon-burst.html) · [Ripple Ink Button](components/buttons/ripple-ink-button.html) · [Slide to Confirm](components/buttons/slide-to-confirm.html) · [Speed Dial FAB](components/buttons/speed-dial-fab.html) · [Split Button](components/buttons/split-button.html) · [Sticky CTA](components/buttons/sticky-cta.html) · [Sync Check Button](components/buttons/sync-check-button.html)

**Toggles** (15): [Bounce Checkbox](components/toggles/bounce-checkbox.html) · [Chip Select](components/toggles/chip-select.html) · [Filter Chip Reflow](components/toggles/filter-chip-reflow.html) · [Magnet Chip Dock](components/toggles/magnet-chip-dock.html) · [Mood Emoji Row](components/toggles/mood-emoji-row.html) · [Multi Select Tiles](components/toggles/multi-select-tiles.html) · [Physical Toggle](components/toggles/physical-toggle.html) · [Price Toggle](components/toggles/price-toggle.html) · [Ripple Radio Cards](components/toggles/ripple-radio-cards.html) · [Segmented Control](components/toggles/segmented-control.html) · [Spring Toggle](components/toggles/spring-toggle.html) · [Star Rating](components/toggles/star-rating.html) · [Swatch Picker](components/toggles/swatch-picker.html) · [Theme Switch](components/toggles/theme-switch.html) · [Tri-state Checkbox](components/toggles/tri-state-checkbox.html)

**Cards** (27): [Accordion Focus Row](components/cards/accordion-focus-row.html) · [Avatar Stack](components/cards/avatar-stack.html) · [Compare Slider](components/cards/compare-slider.html) · [Coupon Flip](components/cards/coupon-flip.html) · [Cursor Glow Follow](components/cards/cursor-glow-follow.html) · [Cursor Trail](components/cards/cursor-trail.html) · [Detail Expand Card](components/cards/detail-expand-card.html) · [Fan Focus Deck](components/cards/fan-focus-deck.html) · [Flip Card 3D](components/cards/flip-card-3d.html) · [Glow Trace Border](components/cards/glow-trace-border.html) · [Hover Reveal Card](components/cards/hover-reveal-card.html) · [Interactive 3D Card Stack](components/cards/metal-card-stack.html) · [Kanban Lift Card](components/cards/kanban-lift-card.html) · [Magnetic Cursor Dot](components/cards/magnetic-cursor-dot.html) · [Parallax Tilt](components/cards/parallax-tilt.html) · [Peek Carousel](components/cards/peek-carousel.html) · [Pin Spotlight](components/cards/pin-spotlight.html) · [QR Scan Pulse](components/cards/qr-scan-pulse.html) · [Select Grow Grid](components/cards/select-grow-grid.html) · [Shuffle Deck](components/cards/shuffle-deck.html) · [Spectrum Peaks](components/cards/spectrum-peaks.html) · [Spotlight Card](components/cards/spotlight-card.html) · [Stack Dismiss Card](components/cards/stack-dismiss-card.html) · [Status Ring Avatar](components/cards/status-ring-avatar.html) · [Ticket Tear](components/cards/ticket-tear.html) · [Waveform Bars](components/cards/waveform-bars.html) · [Zoom Lens](components/cards/zoom-lens.html)

**Navigation** (18): [Breadcrumb Collapse](components/nav/breadcrumb-collapse.html) · [Dock Magnify](components/nav/dock-magnify.html) · [Drag Reorder List](components/nav/drag-reorder-list.html) · [Elastic Nav Pill](components/nav/elastic-nav-pill.html) · [Hover Icon Bar](components/nav/hover-icon-bar.html) · [Liquid Glass Navigation](components/nav/liquid-glass-nav.html) · [Morph Search](components/nav/morph-search.html) · [Orbit Nav](components/nav/orbit-nav.html) · [Path Step Nav](components/nav/path-step-nav.html) · [Scroll Progress](components/nav/scroll-progress.html) · [Scroll Reveal Cards](components/nav/scroll-reveal-cards.html) · [Sliding Tabs](components/nav/sliding-tabs.html) · [Step Progress](components/nav/step-progress.html) · [Story Segments](components/nav/story-segments.html) · [Stretch Underline](components/nav/stretch-underline.html) · [Timeline Reveal](components/nav/timeline-reveal.html) · [Tree Row Expand](components/nav/tree-row-expand.html) · [Vertical Stepper](components/nav/vertical-stepper.html)

**Forms** (21): [AI Dropzone Input](components/forms/ai-dropzone-input.html) · [Arc Volume](components/forms/arc-volume.html) · [Calendar Pick](components/forms/calendar-pick.html) · [Color Dropper](components/forms/color-dropper.html) · [Dual Range Thumbs](components/forms/dual-range-thumbs.html) · [Error Shake Field](components/forms/error-shake-field.html) · [File Dropzone](components/forms/file-dropzone.html) · [Floating Label](components/forms/floating-label.html) · [Glow Range Slider](components/forms/glow-range-slider.html) · [Inline Edit Pencil](components/forms/inline-edit-pencil.html) · [Knob Dial](components/forms/knob-dial.html) · [OTP Digits](components/forms/otp-digits.html) · [Password Peek](components/forms/password-peek.html) · [Password Strength](components/forms/password-strength.html) · [Settings Disclose](components/forms/settings-disclose.html) · [Signature Pad](components/forms/signature-pad.html) · [Step Morph Form](components/forms/step-morph-form.html) · [Tag Input](components/forms/tag-input.html) · [Temperature Slider](components/forms/temperature-slider.html) · [Tick Snap Slider](components/forms/tick-snap-slider.html) · [Upload Progress Morph](components/forms/upload-progress-morph.html)

**Feedback** (24): [Bell Shake](components/feedback/bell-shake.html) · [Chat Bubble Pop](components/feedback/chat-bubble-pop.html) · [Circular Percent](components/feedback/circular-percent.html) · [Count Burst](components/feedback/count-burst.html) · [Countdown Ring](components/feedback/countdown-ring.html) · [Gauge Meter](components/feedback/gauge-meter.html) · [Inbox Swipe Row](components/feedback/inbox-swipe-row.html) · [Insert Slide List](components/feedback/insert-slide-list.html) · [Map Pin Drop](components/feedback/map-pin-drop.html) · [Meter Label Ride](components/feedback/meter-label-ride.html) · [Number Ticker](components/feedback/number-ticker.html) · [Progress Ring](components/feedback/progress-ring.html) · [Pull to Refresh](components/feedback/pull-to-refresh.html) · [Pulse Badge](components/feedback/pulse-badge.html) · [Reflow Remove List](components/feedback/reflow-remove-list.html) · [Segment Charge](components/feedback/segment-charge.html) · [Skeleton Shimmer](components/feedback/skeleton-shimmer.html) · [Soft Undo Bar](components/feedback/soft-undo-bar.html) · [Stacked Toast](components/feedback/stacked-toast.html) · [Stamp Approve](components/feedback/stamp-approve.html) · [State Morph Dots](components/feedback/state-morph-dots.html) · [Status Morph Pill](components/feedback/status-morph-pill.html) · [Success Check](components/feedback/success-check.html) · [Typing Dots](components/feedback/typing-dots.html)

**Overlays** (11): [Bottom Sheet](components/overlays/bottom-sheet.html) · [Command Palette](components/overlays/command-palette.html) · [Fold Reveal Panel](components/overlays/fold-reveal-panel.html) · [Folder Spring Open](components/overlays/folder-spring-open.html) · [Link Preview Pop](components/overlays/link-preview-pop.html) · [Panel Swap Morph](components/overlays/panel-swap-morph.html) · [Side Drawer](components/overlays/side-drawer.html) · [Smooth Accordion](components/overlays/smooth-accordion.html) · [Spotlight Tour](components/overlays/spotlight-tour.html) · [Spring Dialog](components/overlays/spring-dialog.html) · [Spring Tooltip](components/overlays/spring-tooltip.html)

**Text** (12): [Blur Fade In](components/text/blur-fade-in.html) · [Char Cascade](components/text/char-cascade.html) · [Gradient Shine Text](components/text/gradient-shine-text.html) · [Infinite Marquee](components/text/infinite-marquee.html) · [Liquid Metal Typography](components/text/liquid-metal-type.html) · [Scramble Decrypt](components/text/scramble-decrypt.html) · [Scribble Strike](components/text/scribble-strike.html) · [Stagger List](components/text/stagger-list.html) · [Text Reveal](components/text/text-reveal.html) · [Typewriter Line](components/text/typewriter-line.html) · [Value Swap Fade](components/text/value-swap-fade.html) · [Word Rotate](components/text/word-rotate.html)

**Backgrounds** (4): [Animated Grid](components/backgrounds/animated-grid.html) · [Aurora Wash](components/backgrounds/aurora-wash.html) · [Beam Sweep](components/backgrounds/beam-sweep.html) · [Particle Field](components/backgrounds/particle-field.html)

</details>

## Voluntary support

Qingdong Motion is free and open source under the MIT license. If it saves you time and you want to support its development, you can leave a voluntary tip through [PayPal](https://www.paypal.com/ncp/payment/PLB-89N6JREQPCFZ). Tips are optional and do not change the license.

## License

MIT. See [LICENSE](LICENSE).
