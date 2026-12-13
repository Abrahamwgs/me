# 🚀 Abraham Worku — Portfolio Website Documentation

Comprehensive architectural and implementation guide for the personal portfolio and developer workbench of **Abraham Worku Gebreselassie** (*Front-End Web Developer*).

---

## 📑 Table of Contents
1. [Project Overview](#-project-overview)
2. [Key Architecture & Core Principles](#-key-architecture--core-principles)
3. [File & Directory Structure](#-file--directory-structure)
4. [HTML Architecture & Structure](#-html-architecture--structure)
   - [Document Head, Meta & SEO](#1-document-head-meta--seo)
   - [Structured Data (Schema.org JSON-LD)](#2-structured-data-schemaorg-json-ld)
   - [Header & Single-Row Navigation](#3-header--single-row-navigation)
   - [Hero Section & Telemetry HUD](#4-hero-section--telemetry-hud)
   - [About Section & Interactive IDE Workbench](#5-about-section--interactive-ide-workbench)
   - [Services Section](#6-services-section)
   - [Skills & System Stack](#7-skills--system-stack)
   - [Why Work With Me](#8-why-work-with-me)
   - [Work Experience Timeline](#9-work-experience-timeline)
   - [Featured Projects](#10-featured-projects)
   - [Verified Credentials & Badges (52 Badges)](#11-verified-credentials--badges-52-badges)
   - [Curriculum Vitae (CV) Section](#12-curriculum-vitae-cv-section)
   - [Call to Action (CTA) & Footer](#13-call-to-action-cta--footer)
   - [Command Palette Modal & Toast Notifications](#14-command-palette-modal--toast-notifications)
5. [CSS Architecture & Design System](#-css-architecture--design-system)
   - [Design Tokens & Variables (`:root`)](#1-design-tokens--variables-root)
   - [Cyberpunk & Telemetry Aesthetic Elements](#2-cyberpunk--telemetry-aesthetic-elements)
   - [Responsive Breakpoints & Media Queries](#3-responsive-breakpoints--media-queries)
   - [Accessibility & Motion Control](#4-accessibility--motion-control)
6. [JavaScript Modules & Interactive Engine](#-javascript-modules--interactive-engine)
   - [1. 2D Canvas Particle Network](#1-2d-canvas-particle-network)
   - [2. CLS-Free Typewriter Engine](#2-cls-free-typewriter-engine)
   - [3. Interactive Credential Filter](#3-interactive-credential-filter)
   - [4. Zero-Thrash Scroll Reveal Animations](#4-zero-thrash-scroll-reveal-animations)
   - [5. High-Performance Nav Scrollspy](#5-high-performance-nav-scrollspy)
   - [6. Mobile Drawer Navigation & Scroll Locking](#6-mobile-drawer-navigation--scroll-locking)
   - [7. Interactive IDE Workbench & Code Copier](#7-interactive-ide-workbench--code-copier)
   - [8. Desktop Spotlight Cursor Tracking](#8-desktop-spotlight-cursor-tracking)
   - [9. Command Palette Modal (⌘K / Ctrl+K)](#9-command-palette-modal-k--ctrlk)
   - [10. Accessible Toast Feedback System](#10-accessible-toast-feedback-system)
7. [Maintenance & How-To Guides](#-maintenance--how-to-guides)
   - [How to Add a New Certificate](#how-to-add-a-new-certificate)
   - [How to Add a New Project](#how-to-add-a-new-project)
   - [How to Modify the IDE Code Tabs](#how-to-modify-the-ide-code-tabs)
   - [Local Development & Deployment](#local-development--deployment)

---

## 🌟 Project Overview

This repository houses a high-performance, single-page developer portfolio designed to showcase front-end engineering expertise, verified credentials, and client-focused freelance services for platforms like Upwork.

The design combines a **charcoal, sand and electric-blue liquid-glass look with wide Archivo headlines** with **rigorous modern front-end best practices** (zero runtime dependencies, semantic HTML5, fluid typography, smooth animations, and WCAG accessibility).

---

## ⚡ Key Architecture & Core Principles

| Principle | Implementation Details |
| :--- | :--- |
| **Zero Runtime Dependencies** | No React, Vue, jQuery, or heavy JS bundles required at runtime. The entire experience runs on native HTML5, CSS3, and modern vanilla ES6+ JavaScript. |
| **Performance-First (100 Core Web Vitals)** | Optimized font loading via `preconnect`, canvas frame throttling, debounced listeners, and layout-shift-free typewriter rendering. |
| **Accessibility (a11y)** | Includes `.skip-link`, `aria-label`, `aria-expanded`, `aria-modal`, `aria-live="polite"`, role attributes, focus rings, and full `prefers-reduced-motion` compliance. |
| **Responsive Everywhere** | Mobile-first architecture with custom fluid typography (`clamp()`), safe-area-inset padding for iOS devices, and scroll-snap badge filters. |
| **Interactive Developer Workstation** | Built-in IDE simulator with tabbed syntax-highlighted code, interactive command palette (`⌘K`), and real-time particle canvas. |

---

## 📁 File & Directory Structure

```text
my-site-main/
├── index.html                   # Complete single-page application (HTML, CSS, JS)
├── Abraham-Worku-CV.pdf         # Official Curriculum Vitae / Resume PDF
├── README.md                    # This complete documentation file
├── images/                      # Hero portrait (480w/800w WebP + 800w JPEG fallback)
└── certificates/                # Local verified credential documents & previews
    ├── Coursera-Johns-Hopkins-Web-Development-Specialization.pdf
    ├── Coursera-Johns-Hopkins-Web-Development-Specialization-preview-1.png
    └── BVXDIL43FKOJ.pdf
```

---

## 🏗️ HTML Architecture & Structure

The document is organized into semantic landmark sections:

```mermaid
flowchart TD
    HEAD["<head>: SEO, Meta, Fonts, CSS & Schema.org JSON-LD"]
    HEADER["<header>: Single-Row Nav & Brand Identity"]
    MAIN["<main>: Primary Content"]
    HERO["Hero & Telemetry HUD"]
    ABOUT["About Me & Interactive IDE Card"]
    SERVICES["Services & Capabilities (5 items)"]
    SKILLS["Tech Stack (Core, Frameworks, AI)"]
    WHYME["Why Work With Me (Client Value)"]
    EXPERIENCE["Work Experience Timeline (3 roles)"]
    PROJECTS["Featured Projects (4 projects)"]
    CREDENTIALS["52 Verified Credentials & Spotlight"]
    CTA["Call to Action (Hire on Upwork)"]
    FOOTER["<footer>: Social Profiles & Copyright"]
    MODALS["Modals: Command Palette (⌘K) & Tech Toast"]

    HEAD --> HEADER
    HEADER --> MAIN
    MAIN --> HERO
    MAIN --> ABOUT
    MAIN --> SERVICES
    MAIN --> SKILLS
    MAIN --> WHYME
    MAIN --> EXPERIENCE
    MAIN --> PROJECTS
    MAIN --> CREDENTIALS
    MAIN --> CTA
    MAIN --> FOOTER
    FOOTER --> MODALS
```

### 1. Document Head, Meta & SEO
* **Viewport Configuration:** `viewport-fit=cover` ensures full edge-to-edge rendering on modern notch-screen mobile devices.
* **Social Graph Tags:** Complete Open Graph (`og:*`) and Twitter Card (`twitter:*`) meta tags for rich link previews on Upwork, LinkedIn, Discord, and Slack.
* **Data-URI Favicon:** Inline SVG favicon (`AW` monogram on charcoal with an electric-blue glow), eliminating extra HTTP roundtrips.
* **Typography:** Preconnected Google Fonts loading:
  * `Archivo` (variable): expanded width (125%) for headings, normal width for body text and labels.
  * `JetBrains Mono`: only inside the code window, shell and CV file header.
* **Icons:** Font Awesome 6.5.1 CDN for interface iconography.

### 2. Structured Data (Schema.org JSON-LD)
Line `2258` embeds rich schema markup:
```json
{
  "@context": "https://schema.org",
  "@type": "Person",
  "name": "Abraham Worku Gebreselassie",
  "alternateName": "Abraham Worku",
  "jobTitle": "Front-End Web Developer",
  "url": "https://www.upwork.com/freelancers/~01ae0d1ace8d1442d3",
  "sameAs": [
    "https://github.com/abrahamwgs",
    "https://www.linkedin.com/in/abraham-worku-286339231",
    "https://www.credly.com/users/abraham-worku.1b641880"
  ],
  "knowsAbout": [...]
}
```
Enhances search engine indexing and knowledge-graph understanding of developer skills.

### 3. Header & Single-Row Navigation
* **Brand Identity:** Avatar pill (`AW`) and the name set in wide Archivo.
* **Navigation Links:** Smooth scrolling links targeting `#about`, `#services`, `#skills`, `#why-me`, `#experience`, `#projects`, and `#credentials`.
* **Action Utilities:**
  * Day / night mode toggle (sun / moon), remembered between visits. The Command Palette opens with `⌘K` / `Ctrl+K`.
  * Direct Upwork hire CTA styled in electric blue.
  * Mobile animated hamburger toggle with accessibility attributes (`aria-expanded`, `aria-controls`).

### 🔤 Type & Labels Pass (latest update)
* **One type family**: Archivo (variable). Headings, the hero name and the wordmark use its expanded width (`font-stretch: 125%`, weight 800). Card titles use 112%, and body text the normal width. The wide, two-line hero name is the page's single loud typographic moment.
* **Monospace only for code**: `--font-mono` now points at Archivo, and `.ide-window`, `.cv-preview-header`, `pre`, `code` and `kbd` reset it to JetBrains Mono.
* **Less chrome above headings**: each section is now a heading plus one sentence. The removed pieces are:
  * the `// 0N.` label bars and the fake status strings (`[SPEC: …]`, `ID: 01 // …`, `DEV_READY`, `developer.specialization =`);
  * the small labels above each heading, the gradient underline and the `+` corner marks;
  * the text-scramble script that animated those labels.
* **Sentence-case labels**: metric, project-type, credential-group and hint labels are no longer forced into spaced capitals.

### 💧 Liquid Glass UI
* **Where**: the nav pill, every card (services, why-me, projects, timeline, metrics, about and CV cards), the CTA banner, the spotlight, the ⌘K palette, toasts, outline buttons, the theme and menu toggles, social icons and the portrait chips.
* **Recipe** (one rule at the end of the `<style>` block):
  * a translucent tint plus `backdrop-filter: blur(20px) saturate(180%)`;
  * a 1px light edge, a bright inset specular line along the top, a faint inner glow, and a soft diagonal sheen gradient.
* **Day mode**: the tokens (`--glass-tint`, `--glass-edge`, `--glass-hi`, `--glass-lo`, `--glass-sheen`) switch to frosted white. Inside `.keep-dark` panels they stay dark.
* **Accessibility**: `prefers-reduced-transparency: reduce` gets solid surfaces instead.
* **Cost**: the cards' blur was switched off in the earlier performance pass and is back on, because the glass needs it. Each visible glass card re-blurs what's behind it every frame while the 3D objects move. Only one or two panels are on screen at a time in horizontal mode. The wide marquee and the dev HUD stay unblurred.

### 🔷 Scroll-Driven 3D Shapes · GSAP ScrollTrigger · Lenis
* **3D tech objects**: a fixed Three.js layer with a React atom, a CPU chip, `</>` code brackets, a database stack and a git branch graph. They are built from boxes, spheres, tori and cylinders, so there are no fonts or model files to download. They are electric blue and sand, and kept to the sides of the content.
* **ScrollTrigger**: one GSAP timeline is scrubbed across the whole page (`start: 0, end: 'max'`). It makes the shapes tumble, drift and swell as you scroll, in both the horizontal and the vertical layout. It is refreshed whenever horizontal mode switches on or off.
* **Lenis** (1.1.20): smooth wheel scrolling driven by `gsap.ticker`, so ScrollTrigger updates in the same frame. Touch scrolling stays native. The horizontal mode's smooth jumps (nav, arrow keys, swipes, sideways wheel) go through `lenis.scrollTo`. Anything that scrolls on its own, such as the ⌘K list or code panes, keeps the wheel through Lenis's `prevent` hook.
* **Cost control**: the shapes load only on desktop (≥769px), not with reduced motion or data saver, and only once the browser is idle. They draw only while the hero's own scene is off screen, and free their buffer (1×1) when you return to the hero. Pixel ratio is capped at 1.25 with no MSAA. Three.js is imported from the same URL as the hero, so it is downloaded once.
* **Libraries**: GSAP 3.12.5, ScrollTrigger and Lenis load from jsDelivr with `defer`. If they fail to load, the page works as before.

### ☀️ Day Mode
* **Toggle**: the sun/moon button left of "Hire on Upwork", the ⌘K palette entry "Toggle Day / Night Mode", or `theme day|night` in the try-me shell.
* **Saved and flash-free**: the choice is stored in `localStorage` (`aw-theme`), and a tiny script in `<head>` applies it before first paint. Night (charcoal) is the default for first-time visitors. The browser `theme-color` updates too.
* **How it works**: colours in the CSS are written as `rgba(var(--ink-rgb), a)`, `rgba(var(--surface-rgb), a)`, `rgba(var(--sand-rgb), a)` and so on, plus `--text`, `--muted` and `--primary`. `html.day` swaps those values to sand paper `#f3eee4`, charcoal ink `#161618`, bronze sand `#7a5c2b` and a deeper electric blue `#1f5af0`. All body text keeps at least 4.5:1 contrast. Shadows are scaled down through `--shadow-k`.
* **Stays dark on purpose**: the IDE code window, the CV viewer and the portrait name tag carry `.keep-dark`, which restores the night values inside them.
* **Special cases**: the primary button becomes charcoal with sand text, and the additive WebGL hero is inverted into ink-blue lines through a CSS filter, since glow disappears on paper.
* **Transition**: the new theme grows as a circle from the button (View Transitions). Other browsers get a 0.4s colour fade, and reduced-motion users get an instant switch.
* **Fix**: the ⌘K palette and the toast markup sat after the script that looks them up, so ⌘K and the "copied" toasts silently did nothing. Both now sit above the script.

### 🪶 Memory Pass 2
* **WebGL hero frees its GPU buffers off screen**: once the hero leaves view, its drawing buffer shrinks to 1×1, which frees about 15–22 MB of colour and depth buffer on a 2× display. It is resized and redrawn as soon as the hero comes back. The desktop pixel-ratio cap also drops from 1.5 to 1.25, so the buffer is about 30% smaller.
* **Horizontal mode keeps at most two panel layers**: only the panel being scrolled (and the one next to it) is promoted with `will-change`. Panels you've passed use a plain 2D offset instead of `translate3d`, so they no longer each keep a tall GPU texture alive.
* **Background painted once**: in horizontal mode the glow and grid are painted on the screen-sized sticky view rather than across the roughly 17,700px scroll spacer, so scrolling no longer re-rasterises background tiles.
* **Hero name shimmer** runs twice on load and then rests. It animated a background position, which repainted the largest text on the page on every frame.
* Removed a redundant `translateZ(0)` layer on the nav pill (the fixed header is already its own layer).

### 🎨 Charcoal · Sand · Electric Blue Palette
* **Charcoal** (`#141414`, `#1b1b1d`) for the page, cards and code panels.
* **Sand** (`#d8c7a3`, `#e9ddc4`) for headings and body text (warm off-whites), section eyebrow labels, the secondary buttons ("View My Work", "View Live Site"), and the second colour in gradients.
* **Electric blue** (`#3d7eff`, `#7aa7ff`) for the main accent: the Upwork CTAs, links, active nav, status dots, the typed role, focus outlines and the WebGL scene.
* The palette is stored as `--primary*` and `--sand*` variables in `:root`. A backup of the previous colours is in `../index.before-charcoal-sand-blue.html`.

### ↔️ Whole-Page Horizontal Scroll
* **Every screen, phones included** (anything at least 360px tall): the site becomes a row of full-screen panels: hero (with the tech marquee), About, Services, Stack, Why Me, Experience, Projects, Badges, CV, and the CTA with the footer. Scrolling down slides the page sideways.
* **Native scrolling**: the page keeps its real vertical scroll position and maps it onto the horizontal track. Mouse wheel, trackpad, Space/Page Down, the progress bar and scroll restoration therefore all keep working, and nothing intercepts the visitor's scroll. A panel taller than the screen scrolls its own content first, then the page slides on.
* **Extras**: trackpad side-swipes and Shift+wheel also move between panels, and ← / → jump one panel. Nav links, the command palette, the shell's `goto` command and back-to-top all go to the right panel. Pressing Tab into another panel brings it into view.
* **Phones and tablets**: swiping up and down scrolls natively, with momentum, and slides the page. A clear left or right swipe flips to the next or previous panel. Panels are sized to the smallest viewport height (`svh`), so the address bar hiding or showing never re-flows the page mid-scroll. Gestures that start on content that scrolls sideways by itself, such as code blocks, are left to that content.
* **Where it doesn't apply**: reduced motion and tiny landscape windows (under 360px tall) keep the normal vertical page. Resizing or rotating switches between the two layouts and keeps the visitor on the same section.
* The panels use `overflow: clip` rather than `hidden`, so the browser can't scroll them out of step with the transforms.

### ↔️ Projects Strip
* **Desktop, when whole-page mode is off** (kept as a fallback): the Featured Projects section pins and vertical scrolling slides the cards sideways, with a gradient progress bar, an `01 / 05` counter and a parallax "PROJECTS" word. When the window is short, the cards switch to more compact sizes so their buttons always stay visible.
* **Whole-page horizontal mode**: the projects show as a normal grid (a single stack on phones) inside their panel, because the page is already moving sideways.
* **Phones and tablets with whole-page mode off**: the cards are a native swipe row with snap points and a progress bar.
* A **"More on GitHub"** end card links to the full repository list.

### 🖼️ 3D Parallax Portrait
* **Two-column hero from 1100px wide**: the text sits on the left and the portrait card on the right, with the WebGL orb centered behind the card. Narrower screens stack the card under the buttons.
* **Layered depth**: a dotted gradient plate, the photo, HUD corner brackets, the name tag and three chips sit at different `translateZ` depths inside a `preserve-3d` card. The photo also slides inside its frame, and a glare follows the pointer.
* **Motion**: on a mouse or trackpad, the card tilts toward the pointer anywhere in the hero. The animation loop stops itself once the card settles. Touch screens get a slow automatic sway instead. Everywhere, the card drifts slower than the page on scroll and floats gently. With reduced motion turned on, the card stays still.
* **Image**: about 11 KB (480w WebP) or 24 KB (800w WebP), picked with `srcset`. There is a JPEG fallback and fixed `width`/`height` so nothing jumps while it loads.

### ⚡ Performance Pass
* **Removed the full-screen 2D particle canvas** (it ran an O(n²) draw loop for the life of the page; the WebGL star field replaces it).
* **WebGL hero is lighter:** capped at 30 fps, pixel ratio ≤ 1.5 (1 on mobile), no MSAA, ~70% fewer triangles and ~45% fewer stars. Three.js is loaded only when the browser is idle, skipped on low-end devices / Data Saver, paused off-screen or in background tabs, and its GPU memory is released on page unload.
* **Off-screen pausing:** every section's CSS animations and the typewriter pause when not visible (`.anim-paused`, toggled by an IntersectionObserver).
* **Fewer GPU layers:** `backdrop-filter` removed from cards/buttons/metrics/timeline (kept on nav, mobile drawer and ⌘K modal); stray `will-change` hints removed; aurora blobs use radial gradients instead of an animated 80px blur; the full-screen `mix-blend-mode` grain overlay was removed; the nav status dot no longer pulses inside the blurred navbar.
* **CV PDF preview is click-to-load,** so the browser's PDF viewer process (often 50–150 MB) only starts when a visitor asks for it.

### 🧊 V4 3D & Advanced Features
* **WebGL hero scene (Three.js r160 via CDN ES module):** a morphing wireframe blob driven by a simplex-noise vertex shader with fresnel glow, three orbital rings with satellites, and a 1,600-point star field. Reacts to pointer movement (rotation + distortion energy) and scroll (rotation + camera dolly). Renders only while the hero is visible and the tab is active; falls back to the CSS aurora if WebGL or the CDN is unavailable; renders a single still frame under `prefers-reduced-motion`.
* **Interactive 3D tech globe** (Skills section): 26 technologies on a Fibonacci sphere, projected with depth-based scale/opacity; drag to spin with momentum, slows on hover, pauses off-screen.
* **Interactive shell** (`try-me.sh` tab in the About IDE): commands `help, about, skills, projects, experience, contact, social, hire, cv, goto <section>, whoami, date, clear`, with history (↑/↓) and Tab completion. Output is built with `textContent` only (no HTML injection). Also reachable from the ⌘K palette.
* **3D scroll reveals:** sections swing in with a perspective `rotateX` transition.
* **3D tilt** on project, service, and "why me" cards; **3D pointer tilt** on the hero name.
* **Custom cursor** (dot + lagging ring that grows on interactive elements).
* Note: the site now has one runtime dependency — Three.js, loaded lazily from jsDelivr only for the hero scene.

### ✨ V3 Polish Layer
* **Hero redesign:** large animated-gradient name headline, aurora background, staggered entrance, focused CTAs (Upwork / Work / CV) plus social icon row, count-up metrics, scroll cue.
* **Tech marquee:** infinite scrolling strip of technologies below the hero (pauses on hover).
* **Motion & depth:** scroll progress bar, cursor glow, film-grain overlay, gradient borders on card hover, staggered grid reveals, 3D tilt on project cards, magnetic hero buttons, back-to-top button.
* **Credentials:** each group shows 6 badges with a "Show all N credentials" toggle.
* **Services:** 6th "Have something custom in mind?" CTA card.
* All new motion respects `prefers-reduced-motion`. Styles live in the `V3 POLISH LAYER` block at the end of the `<style>` tag; scripts in the `V3 Interaction Layer` block at the end of the `<script>`.

### 4. Hero Section & Telemetry HUD
* **Status Badges:** `Available for Freelance Opportunities on Upwork` & `AI-Accelerated`.
* **Developer Telemetry HUD:** High-tech header bar with live simulated metrics:
  * `SYS: ONLINE` &bull; `git:main` &bull; `AI_ACCELERATED` &bull; `OPEN FOR CONTRACTS`.
* **Dynamic Typewriter Headline:**
  * `developer.specialization =` followed by an auto-typing loop alternating between *Front-End Web Developer*, *Modern UI Specialist*, and *AI-Assisted Developer*.
* **Client Vision Box:** Direct client-facing quote addressing prospective clients.
* **Metrics Matrix:** 4 cards presenting key stats (52+ Badges, 100% Responsive, Fast Velocity, Modern Architecture).

### 5. About Section & Interactive IDE Workbench
* **Profile Narrative:** Clear value statement on combining foundational coding standards with AI-accelerated workflows.
* **Interactive IDE Card:** A three-tab code simulator mimicking a modern editor:
  * **Tab 1 (`developer.config.ts`):** TypeScript interface defining Abraham's stack, guarantees, and methods.
  * **Tab 2 (`terminal.sh`):** Simulated shell output displaying clean Git status, Lighthouse 100/100 audit scores, and badge verification.
  * **Tab 3 (`design-tokens.css`):** Design tokens matrix documenting the palette, typography, and elevations.
  * **Interactive Code Copy:** One-click copy button with clipboard API integration and checkmark feedback.

### 6. Services Section
Five structured cards detailing frontend solutions:
1. Full Website Design & Development
2. Landing Pages & Business Websites
3. Portfolios & Academic Hubs
4. Fully Responsive UI
5. Bug Fixing & Performance Optimization

### 7. Skills & System Stack
Categorized skill pill badges:
* **Core Standards:** Semantic HTML5, CSS3 (Modern Flex/Grid), JavaScript (ES6+), Web Accessibility (a11y), Responsive Layouts.
* **Frameworks & Libraries:** React, Bootstrap, Tailwind CSS, Three.js, GSAP.
* **Workflow & AI Tools:** Git, GitHub, Cursor AI, AI-Assisted Workflows, Prompt Engineering.

### 8. Why Work With Me
Three core client value pillars:
1. `01 // Fast Delivery` (AI acceleration without cutting quality)
2. `02 // Pixel-Perfect & Responsive` (standards-compliant code across all screens)
3. `03 // Clear Communication` (proactive collaboration, regular updates, milestone tracking)

### 9. Work Experience Timeline
Vertical timeline featuring 3 career milestones:
* **Freelance Front-End Developer** &bull; *Upwork & Independent Clients* (2024 – Present)
* **Web Developer** &bull; *Habiye Academy* (Custom multi-step student registration platform)
* **Web Development Intern** &bull; *CodeAlpha* (Virtual engineering internship)

### 10. Featured Projects
Showcase grid of practical systems:
* **Habiye Academy:** Custom registration and admission portal (PHP / Full-Stack).
* **Dr-Goraw:** Interactive frontend web application deployed live on Netlify.
* **AskDocs:** Document exploration & QA platform with vector search and AI workflows.
* **SentimentScope:** Real-time NLP sentiment analysis and visual reporting tool.

### 11. Verified Credentials & Badges (52 Badges)
Interactive credential section syncing 52 verified credentials across Cisco, IBM, Meta, Scrimba, O'Reilly, MongoDB, Coursera, Udacity, and Udemy.
* **Interactive Category Filtering:**
  * `all`: All 52 credentials
  * `web`: Front-End & Modern Web Architecture
  * `ai`: AI Engineering, Cursor AI & Agentic Workflows
  * `data`: Data, Databases & Vector Search
  * `foundations`: Languages, Mobile & Foundations
* **Specialization Spotlight:**
  * Dedicated banner highlighting the **Johns Hopkins University: HTML, CSS, and Javascript for Web Developers Specialization** (4/4 courses completed).
  * Direct link to local PDF certificate (`certificates/Coursera-Johns-Hopkins-Web-Development-Specialization.pdf`) and Coursera verification (`BVXDIL43FKOJ`).

### 12. Curriculum Vitae (CV) Section
* **Official CV Release:** Dedicated `#cv` section hosting Abraham's verified 3-page Curriculum Vitae.
* **Interactive PDF Viewer:** Embedded responsive preview iframe with full-screen popout and graceful fallback.
* **Direct Actions:** One-click "Open CV in New Tab" and "Download PDF" buttons linking to `Abraham-Worku-CV.pdf`.

### 13. Call to Action (CTA) & Footer
* **Conversion Banner:** Clear prompts to start a contract on Upwork or connect via LinkedIn.
* **Footer:** Social icons (Upwork, GitHub, LinkedIn, Credly) and copyright notice.

### 14. Command Palette Modal & Toast Notifications
* **Command Palette Modal (`#cmd-palette-backdrop`):** Floating keyboard-driven spotlight dialog (`⌘K` / `Ctrl+K`) for fast keyboard navigation and actions.
* **Tech Toast (`#tech-toast`):** Minimal popup element informing the user of copy actions.

---

## 🎨 CSS Architecture & Design System

### 1. Design Tokens & Variables (`:root`)
All styling is parameterized through CSS Custom Properties defined at the root:

```css
:root {
  /* Palette: charcoal (surfaces) · sand (text + secondary accent) · electric blue (primary accent) */
  --primary: #3d7eff;             /* Electric Blue */
  --primary-hover: #7aa7ff;
  --primary-dim: rgba(61, 126, 255, 0.12);
  --primary-glow: rgba(61, 126, 255, 0.28);
  --primary-border: rgba(61, 126, 255, 0.24);
  --sand: #d8c7a3;                /* Sand */
  --sand-light: #e9ddc4;

  /* Upwork CTA (electric blue to match the palette) */
  --upwork: #3d7eff;

  /* Charcoal Surfaces */
  --bg: #141414;
  --bg-surface: #1b1b1d;
  --card-bg: rgba(27, 27, 29, 0.75);
  --card-bg-hover: rgba(36, 36, 39, 0.85);

  /* Sand-tinted Typography */
  --text: #f4eee3;
  --text-soft: #d6cdbc;
  --muted: #a39b8c;
  --muted-2: #7b7468;

  /* Borders & Radii */
  --border: rgba(243, 236, 223, 0.08);
  --border-hover: rgba(61, 126, 255, 0.4);
  --radius-sm: 8px;
  --radius: 16px;
  --radius-lg: 24px;
  --radius-pill: 999px;
  --header-h: 72px;
  --font-mono: 'JetBrains Mono', monospace;
}
```

### 2. Cyberpunk & Telemetry Aesthetic Elements
* **Background Grid & Radial Glows:** Dual-layer background with a soft electric-blue glow and a faint sand light cone over charcoal, with a 36px &times; 36px sand-tinted grid.
* **Crosshair Corners (`.card-crosshair` / `.metric-corner-*`):** Technical plus signs (`+`) positioned at card vertices for a blueprint engineering feel.
* **Pulsing Status Dots (`.status-dot` / `.hud-led`):** CSS keyframe animated electric-blue indicators showing live readiness.

### 3. Responsive Breakpoints & Media Queries
* **Desktop (>1024px):** Multi-column project grids, full IDE code workbench, horizontal telemetry HUD.
* **Tablet (840px):** Single-column layout adjustments, navigation collapses into slide-down mobile drawer.
* **Mobile (<=640px):**
  * Credential filter buttons switch to horizontal scrollable bar with scroll-snapping (`scroll-snap-type: x proximity`).
  * Full-width action buttons with vertical stacking.
  * Automatic padding protection for safe-area insets (`env(safe-area-inset-*)`).

### 4. Accessibility & Motion Control
* **`prefers-reduced-motion` Media Query:** Automatically halts the canvas particle engine, disables typewriter animations (defaults to static text), and skips reveal transitions to respect user preferences.
* **Strict Focus Visibility:** High-contrast electric-blue outline (`2px solid var(--primary)`) with positive offset (`outline-offset: 3px`) for all keyboard navigators.
* **Touch Optimization:** `touch-action: manipulation` applied to interactive targets to eliminate double-tap zoom delays on mobile browsers.

---

## ⚙️ JavaScript Modules & Interactive Engine

The script at the bottom of `index.html` (lines `3327–3893`) is organized into dedicated, conflict-free modules:

### 1. 2D Canvas Particle Network
* **Element:** `<canvas id="bg-canvas">`
* **Mechanics:** Spawns particles (60 on desktop, 22 on mobile) that drift with subtle randomized velocity vectors (`vx`, `vy`).
* **Connection Distance:** Connects neighbouring nodes when within `110px`, and connects to the cursor position within `125px`.
* **Battery & CPU Throttling:** Listens to `document.visibilitychange` to completely pause the animation loop (`cancelAnimationFrame`) when the user switches tabs.

### 2. CLS-Free Typewriter Engine
* **Cumulative Layout Shift Prevention:** Before starting the animation, the script uses an invisible off-screen probe (`probe.style.cssText = 'position:absolute;visibility:hidden...'`) to measure the widest string among all titles, then sets `min-width` on the container. This guarantees zero layout shifting while typing.
* **State Machine:** Steps through `charIndex` for forward typing (90ms) and reverse deleting (45ms) with natural pausing (1800ms) between words.

### 3. Interactive Credential Filter
* Filters credential groups (`.cert-group`) using the `data-category` attribute.
* Toggles `.active` classes on filter buttons and smoothly scrolls selected chips into view on mobile viewports.

### 4. Zero-Thrash Scroll Reveal Animations
* Uses high-efficiency `IntersectionObserver` with a `-40px` root margin to trigger `.reveal.active` CSS transitions when elements enter the viewport.
* Immediately unobserves revealed elements, eliminating ongoing scroll performance penalties.

### 5. High-Performance Nav Scrollspy
* Uses an IntersectionObserver threshold matrix (`[0, 0.2, 0.4, 0.6, 0.8, 1.0]`) to continuously measure section visibility ratios and highlight the corresponding active link in the navigation bar.
* Features a fallback requestAnimationFrame scroll listener for legacy browsers.

### 6. Mobile Drawer Navigation & Scroll Locking
* Toggles `.open` state on the navigation drawer and hamburger button.
* Temporarily sets `document.body.style.overflow = 'hidden'` when open to prevent background scrolling on mobile.
* Closes gracefully on backdrop click, link click, or pressing `Escape`.

### 7. Interactive IDE Workbench & Code Copier
* Handles tab switching (`developer.config.ts`, `terminal.sh`, `design-tokens.css`) by toggling `.active` classes and updating `aria-selected` states.
* Integrates `navigator.clipboard.writeText()` with a temporary button icon swap (`check` icon for 2s) and toast notification.

### 8. Desktop Spotlight Cursor Tracking
* Gated behind `(hover: hover) and (pointer: fine)`.
* Listens to mouse coordinates within cards and updates `--mouse-x` and `--mouse-y` CSS properties to render a radial spotlight glow underneath the cursor.

### 9. Command Palette Modal (⌘K / Ctrl+K)
* **Global Shortcut:** Listens for `Ctrl + K` (Windows/Linux) or `Cmd + K` (macOS) anywhere on the page.
* **Instant Filtering:** Real-time search across item titles and `data-keywords` attributes.
* **Keyboard Navigation:** Full support for `ArrowDown`, `ArrowUp`, `Enter` to select, and `Escape` to dismiss.
* **Built-in Actions:**
  * Jumps to sections (`#about`, `#services`, `#skills`, etc.).
  * One-click copy email (`workuabraham68@gmail.com`).
  * One-click copy active IDE code.
  * Direct external links (Upwork, GitHub, LinkedIn, Credly).

### 10. Accessible Toast Feedback System
* Provides non-intrusive confirmation messages via an accessible live region (`role="status"`, `aria-live="polite"`).
* Automatically dismisses after 2.8 seconds.

---

## 🛠️ Maintenance & How-To Guides

### How to Add a New Certificate
When you earn a new certification:

1. **Locate the Target Category in `index.html`:**
   * Category 1: Web & Architecture (`data-category="web"`, ~line 3008)
   * Category 2: AI & Agentic Workflows (`data-category="ai"`, ~line 3109)
   * Category 3: Databases & Vector Search (`data-category="data"`, ~line 3200)
   * Category 4: Languages & Foundations (`data-category="foundations"`, ~line 3245)

2. **Insert the New Badge Link:**
   ```html
   <a href="YOUR_VERIFICATION_URL" target="_blank" rel="noopener noreferrer" class="cert-tag">
     <span class="cert-tag-title"><i class="fa-solid fa-award" aria-hidden="true"></i> Certificate Title</span>
     <span class="cert-tag-issuer">Issuing Organization</span>
   </a>
   ```

3. **Update the Total Count Numbers (e.g. from 52 to 53):**
   * **Hero metric:** `<div class="metric-num">53+</div>`
   * **IDE config tab:** `<span class="c-prop">credentialsVerified</span>: <span class="c-num">53</span>,`
   * **IDE terminal tab:** `<span class="t-yellow">&check; 53 Verified Credentials Synced ...</span>`
   * **Cert stats banner:** `53 Verified Credentials & Badges`
   * **Filter button:** `<button class="filter-btn active" data-filter="all">All Credentials (53)</button>`
   * **Command palette:** `<span>Verified Credentials (53)</span>`

---

### How to Add a New Project
In the `<section id="projects">` grid (~line 2874):

```html
<div class="project-card">
  <div>
    <div class="project-top-meta">
      <span class="project-kicker">Application Type</span>
      <span class="project-status-tag"><i class="fa-solid fa-code-branch"></i> Live / Repository</span>
    </div>
    <h3 class="project-title">Your Project Name</h3>
    <p class="project-desc">Clear, 2-line summary of what the system does and key user benefits.</p>
    <div class="project-tags">
      <span class="p-tag">React</span>
      <span class="p-tag">Tailwind CSS</span>
      <span class="p-tag">TypeScript</span>
    </div>
  </div>
  <div class="project-actions">
    <a href="URL" target="_blank" rel="noopener noreferrer" class="btn btn-outline">
      <i class="fa-brands fa-github"></i> View Repository
    </a>
  </div>
</div>
```

---

### How to Modify the IDE Code Tabs
To customize the snippet displayed inside the IDE simulator in the About section:
* Edit lines `2498–2515` for the TypeScript profile (`#tab-config`).
* Edit lines `2517–2530` for the Terminal console (`#tab-terminal`).
* Edit lines `2532–2545` for the CSS tokens matrix (`#tab-tokens`).

Syntax highlighting is achieved with custom CSS utility classes:
* `.c-keyword` (Cyan / Purple)
* `.c-type` / `.c-var` (Yellow / White)
* `.c-prop` (Sky Blue)
* `.c-string` (Green)
* `.c-comment` (Muted Grey)

---

### Local Development & Deployment

#### Running Locally
Because this project uses native web standards with zero dependencies, you can run it using any simple static file server:

```bash
# Using Python 3 built-in HTTP server:
python3 -m http.server 8000

# Or using Node.js npx:
npx serve .
```
Then visit `http://localhost:8000` in your browser.

#### Deploying to GitHub Pages
1. Push this directory to your GitHub repository (e.g., `https://github.com/Abrahamwgs/my-site`).
2. Go to **Settings** &rarr; **Pages**.
3. Under **Build and deployment**, select `Deploy from a branch` and choose the `main` branch with folder `/ (root)`.
4. Click **Save**. Your site will be live within seconds with HTTPS enabled.

---

## 📜 Credits & License

* **Developer:** [Abraham Worku Gebreselassie](https://www.upwork.com/freelancers/~01ae0d1ace8d1442d3)
* **Design & Code:** Crafted with semantic HTML5, modern CSS3, and ES6+ JavaScript.
* **Fonts:** [Archivo](https://fonts.google.com/specimen/Archivo) and [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono).
* **Icons:** [Font Awesome 6](https://fontawesome.com/).

