# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.15] - 2026-12-21

### 📝 De-slop & Carlessian Voice Rewrite for Fourier Italian Puffin Post (`v1.1`) (by Gemini/Antigravity)
- ✍️ Updated `zzo.ricc.rocks/content/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/index.md` to `version: "1.1"`: removed AI-generated bold-bullet spam, em-dash crutches, and promotional fluff while restoring Riccardo's conversational voice, personal touches ("Puffin" nickname, Ruby wink), and translated Part 2 prompt with a direct link to the original Italian prompt on GitHub.
- 📊 Preserved all 4 KaTeX equations, exact DFT metrics (`M = 2..2,049`, `60.20% -> 0.12%`), `<video>`/`<audio>` embeds, convergence table, and interactive studio / GitHub links.

## [0.5.14] - 2026-11-16

### ⚡👀 Fix Busuanzi `...` Counter via First-Party Netlify Function Proxy (by Gemini/Antigravity)
- 🐛 **Root Cause of `...` in Chrome**: `busuanzi.ibruce.info`'s JSONP endpoint responds with `Content-Type: application/json` inside a cross-origin `<script>` tag, which modern Chrome blocks via **ORB (`net::ERR_BLOCKED_BY_ORB` — Opaque Response Blocking)** (and ad-blockers block `busuanzi.ibruce.info`).
- ⚡ **Added First-Party Netlify Serverless Function ([`zzo.ricc.rocks/netlify/functions/busuanzi.mjs`](file:///home/riccardo/git/ricc.rocks/zzo.ricc.rocks/netlify/functions/busuanzi.mjs))**:
  - Proxies `busuanzi.ibruce.info` server-side from `/.netlify/functions/busuanzi` (first-party on `ricc.rocks`), strips the JSONP wrapper, preserves the `busuanziId` UV cookie, and returns clean `application/json` to `fetch()`.
- 🔧 **Created Layout Override ([`zzo.ricc.rocks/layouts/partials/service/busuanzi.html`](file:///home/riccardo/git/ricc.rocks/zzo.ricc.rocks/layouts/partials/service/busuanzi.html))**:
  - Replaces `<script src="https://busuanzi.ibruce.info/...">` with a same-origin `fetch('/.netlify/functions/busuanzi?url=...')` call that populates `#busuanzi_value_site_uv`, `#busuanzi_value_site_pv`, and `#busuanzi_value_page_pv` without ORB or ad-blocker interference.

## [0.5.13] - 2026-11-15

### 🛡️⚡👀 Netlify MCP Audit: Robots.txt, Edge Cache/Security Headers & Busuanzi Page-View Counter (by Gemini/Antigravity)
- 🤖 **Enabled `enableRobotsTXT: true` ([`config.yaml`](file:///home/riccardo/git/ricc.rocks/zzo.ricc.rocks/config/_default/config.yaml))**:
  - Automatically generates `/robots.txt` with `Sitemap: https://ricc.rocks/sitemap.xml`, resolving the recurring `/robots.txt` 404 errors surfaced in Netlify Edge Logs.
- ⚡🛡️ **Added 8 `[[headers]]` Blocks in [`netlify.toml`](file:///home/riccardo/git/ricc.rocks/netlify.toml)**:
  - Configured security headers (`X-Frame-Options: SAMEORIGIN`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`) across `/*`.
  - Added immutable & long-lived `Cache-Control` headers for `/js/*`, `/css/*`, `/sass/*`, `/fonts/*`, `/favicon*`, `/images/*`, and `/gallery/*` to boost Netlify Edge cache hit rates (previously ~12%).
- 👀 **Activated Free Busuanzi Page-View & Site UV/PV Counter ([`params.yaml`](file:///home/riccardo/git/ricc.rocks/zzo.ricc.rocks/config/_default/params.yaml))**:
  - Set `enableBusuanzi: true` so articles display the live `👀` view counter and the footer displays site-wide Unique Visitors (`UV`) and Page Views (`PV`).
- 🔀 **Added 301 Redirects for Residual Edge 404s ([`_redirects`](file:///home/riccardo/git/ricc.rocks/zzo.ricc.rocks/static/_redirects))**:
  - Added redirects for `/*/palladiusbonton`, `/*/riccardocarlesso`, `/en/showcase/shortcodes*`, and `/en/showcase/test-*`.

## [0.5.12] - 2026-11-10

### 🧪 Enabled `🧪Demos` Showcase Section (`/en/showcase/` & `/it/showcase/`)
- 🧭 Activated the `showcase` top navigation menu item (`🧪Demos`) in both `menus.en.yaml` and `menus.it.yaml`.
- 🗂️ Replaced template placeholders in `content/en/showcase/` and `content/it/showcase/` with Riccardo's Top 4 Open-Source Demos (`2,049 Fourier Epicycles Italian Puffin`, `Antigravity Ruby SDK`, `Agentic SRE Extension`, and `Rails 8 on Google Cloud Codelab`), complete with direct links to GitHub repositories, live interactive demos/codelabs, and blog articles.

## [0.5.11] - 2026-11-06

### 📝 Extracted YouTube Encoding Pro-Tip to `protip.md` (by Gemini/Antigravity)
- ✂️ Removed the `💡 Pro-Tip: Why Fourier Epicycle Videos Look Pixelated on YouTube (and How to Fix It)` section from [`zzo.ricc.rocks/content/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/index.md`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/content/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/index.md) and moved it to a standalone [`protip.md`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/content/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/protip.md) inside the article folder.

## [0.5.10] - 2026-11-06

### 📐 15s Math Layover Toggle (`NO (Never)` Default) & Nyquist Contour Trace (by Gemini/Antigravity)
- 📐 **Added `📐 15s Math Layover (f(t), R₁, R₂): NO (Never) / YES` Toggle (`static/demos/fourier-italian-puffin/index.html`)**:
  - Defaults to **`NO (Never)`** so the `13.5s–19.5s` (~15s) background mathematical diagram (`f(t) = \sum c_n e^{int}`, $R_1$, $R_2$, $V_{\text{cycle}}$ in `layer_mono.png`) never appears unless explicitly toggled ON.
  - Added a tight 41-vertex silhouette clip polygon (`PUFFIN_BIKE_CLIP_POLY`) so that when `🖼️ Juxtapose Final Puffin (20s): YES` is active while `📐 15s Math Layover` is `NO (Never)`, only the Puffin & Bicycle appear at 20s and the outer $f(t)$, $R_1$, $R_2$, $V_{\text{cycle}}$ math annotations remain 100% masked out.
- ⭕ **Added `⭕ Live Fourier Curve: YES / Hide at 15s+ / NO (Never)` Toggle & 2,049-Sample Nyquist Trace**:
  - Upgraded `CURVE_SAMPLES` to `2,049` (the exact arc-length parameterized contour resolution) and replaced the 60fps aliased `trail` buffer with a Nyquist-accurate contour slice so high-harmonic curves never alias across the Puffin.

## [0.5.9] - 2026-11-06

### 🎛️ Interactive Fourier Studio Toggle: Juxtapose Final Puffin YES/NO (by Gemini/Antigravity)
- 🖼️ **Added `🖼️ Juxtapose Final Puffin: YES / NO (Pure Math)` Toggle Button (`static/demos/fourier-italian-puffin/index.html`)**:
  - Allows toggling the raster Puffin & Google Tri-Suit image layover (`layer_mono.png` + 4 Google color layers) ON or OFF at any timestamp (including $t > 20\text{s}$).
  - Added incremental $1,200$-point closed $M$-harmonic Fourier curve evaluation ($z_M(\tau)$ for $\tau \in [0, 1)$) so that in **Pure Math (`NO`)** mode, you see 100% pure Fourier epicycles and the exact $M$-harmonic mathematical contour without any raster overlay.

## [0.5.8] - 2026-11-06

### 🧮 KaTeX LaTeX Math Rendering Fix (by Gemini/Antigravity)
- 📐 **Enabled KaTeX (`libraries: [katex]`) & Native LaTeX Equations on Puffin Fourier Article**:
  - Added `libraries: [katex]` to [`zzo.ricc.rocks/content/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/index.md`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/content/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/index.md) and [`zzo.ricc.rocks/content/en/posts/technology/2026-10-15-carchess3d-family-chess/index.md`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/content/en/posts/technology/2026-10-15-carchess3d-family-chess/index.md).
  - Replaced plain-text `<pre><code>` (` ```text `) pseudo-equations in the Puffin Fourier article with real LaTeX display equations (`$$ ... $$`) wrapped in `.math-block` containers and styled in [`custom.scss`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/assets/sass/custom.scss).
- 🧪 **Added Rule 5 to [`compliance_test.rb`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/tests/compliance_test.rb)**:
  - Automatically fails if any post uses LaTeX math (`$...$` or `$$...$$`) without declaring `libraries: [katex]` (or `mathjax`) in its YAML frontmatter.
- 🔧 **Pinned Local `~/.local/bin/hugo` to `v0.128.2+extended`**:
  - Matches `netlify.toml` (`HUGO_VERSION = "0.128.2"`) 1:1 so `content/it/gallery` symlink and all 79 homepage/parity checks pass identically to production.

## [0.5.7] - 2026-11-06

### 🧹 Chore & Local Tooling Fix (by Gemini/Antigravity)
- 🗑️ Removed stale `s` conflict diff dump and stray `<<<<<<< HEAD` marker in [`AI_FINDINGS.md`](file:///usr/local/google/home/ricc/git/ricc.rocks/AI_FINDINGS.md).
- 🙈 Added `log/` to [`.gitignore`](file:///usr/local/google/home/ricc/git/ricc.rocks/.gitignore).
- 🔧 Repointed local `~/.local/bin/hugo` symlink to `hugo-extended` (`v0.169.0+extended`) and documented findings in [`AI_FINDINGS.md`](file:///usr/local/google/home/ricc/git/ricc.rocks/AI_FINDINGS.md).

## [0.5.6] - 2026-11-03

### 🐧 Added (by Riccardo & Gemini/Antigravity)
- 🎬 **New Blog Post & Native 1080p60 MP4 Video (`2026-11-03-fourier-epicycles-italian-puffin`)**:
  - Published *"🐧🚴‍♂️🇮🇹 Drawing an Italian Puffin in a Google-Colored Tri-Suit with 2,049 Fourier Epicycles & Lyria 3.5"* at [`zzo.ricc.rocks/content/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/index.md`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/content/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/index.md).
  - Embedded native HTML5 `<video>` (`italian_puffin_fourier_epicycles.mp4`, `-tune animation -movflags +faststart`, 1080p60 + stereo AAC 192 kbps) right at the top of the article.
  - Added interactive HTML5 Canvas Fourier Studio at [`zzo.ricc.rocks/static/demos/fourier-italian-puffin/index.html`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/static/demos/fourier-italian-puffin/index.html) and cross-linked with the companion public GitHub repository [`palladius/public-demos-fourier-epicycle-italian-puffin`](https://github.com/palladius/public-demos-fourier-epicycle-italian-puffin).

## [0.5.5] - 2026-10-27

### ⚡ Optimized & Fixed (by Riccardo & Gemini/Antigravity)
- 🪶 **Optimized `antigravity.svg` (PR #9, fixes #6)**:
  - Reduced `zzo.ricc.rocks/layouts/partials/svgs/social/antigravity.svg` size from ~896 KB to 10 KB (>98% reduction), eliminating massive HTML bloat when wikimoji links are rendered inline.
  - Added support for dynamic `width="{{ .width | default 120 }}"` and `height="{{ .height | default 120 }}"` attributes.
- 🧪 **Test Suite Locale Hardening**:
  - Added explicit UTF-8 external/internal encoding defaults in `tests/homepage_links_test.rb` and `tests/compliance_test.rb` to prevent US-ASCII encoding crashes under non-UTF8 shell locales.
- 🧹 **Subproject `just clean` (`justfile` & `zzo.ricc.rocks/justfile`)**:
  - Extended `just clean` across `*/public` and `*/resources/_gen` (`zzo.ricc.rocks`, `ananke.ricc.rocks`, `hugo-bootstrap.ricc.rocks`, `tranquilpeak.ricc.rocks`) and added `just clean` in `zzo.ricc.rocks/justfile`.

## [0.5.4] - 2026-10-27

### 🧹 Added (by Gemini/Antigravity)
- 🧹 **`just clean` target (`justfile`)**:
  - Added `clean` recipe to [`justfile`](file:///usr/local/google/home/ricc/git/ricc.rocks/justfile) to remove generated Hugo artifacts (`zzo.ricc.rocks/public`, `zzo.ricc.rocks/resources/_gen`, `.venv`).

## [0.5.3] - 2026-10-19

### 🔍 Added & Fixed (by Gemini/Antigravity)
- 📊 **GA4 404 Error Tracking (`layouts/404.html`)**:
  - Created layout override [`zzo.ricc.rocks/layouts/404.html`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/layouts/404.html) dispatching a `page_not_found` custom event to Google Analytics 4 whenever a missing page is requested. Captures `invalid_url` and `referrer`.
- 🔀 **301 Redirects for Renamed & Broken URLs (`static/_redirects`)**:
  - Added specific 301 redirects for broken URLs surfaced in Google Search Console:
    - `/en/posts/technology/2026-06-16-crescendo-of-agents-part-2/` ➔ `/en/posts/technology/2026-07-03-crescendo-of-agents-part-2/`
    - `/en/posts/technology/2026-08-13-antigravity-ruby-sdk-nanobanana/` ➔ `/en/posts/technology/2026-08-13-antigravity-ruby-sdk-article/`
    - `/it/posts/gemini/original-work/travel/202211-raja-ampat/` ➔ `/en/posts/medium/2022-10-01-raja-ampat/`
    - `/it/gallery/202302-madeira/riccardocarlesso` ➔ `/en/gallery/202302-madeira/`
    - `/en/showcase/test-wavedrom/riccardocarlesso` ➔ `/en/`

## [0.5.2] - 2026-10-15

### 🏰🚽 Added (by Riccardo & Gemini/Antigravity)
- 🇬🇧 **Unlisted (`under_review`) English Post (`content/en/posts/technology/2026-10-15-carchess3d-family-chess/`)**:
  - Added *"🏰🚽 Carlesso al Cesso: How an Autonomous Agent Swarm Built a 3D Battle Chess Game While I Celebrated My 10th Wedding Anniversary in Colmar"* with `build: { list: never, render: always }` so the full permalink renders for review while remaining completely invisible on the homepage, `/posts/`, `/archive/`, RSS feeds, and search index.
  - Includes the Naples *bufalina* lunch origin story at Fabio Biondi's Gemini Day with Niccolò, the `niccolo-game-design` skill, the Colmar 10th anniversary photo with Kate, SRE telemetry across `pupurabbux` + `derek`, and the daily autonomous Antigravity UAT review loop (`label:gemini-uat`).

## [0.5.1] - 2026-10-14

### ✨ Added (by Riccardo & Gemini/Antigravity)
- 🦄 Added Barney Stinson quote and bot takeover link under homepage typewriter header:
  - Added tagline in `zzo.ricc.rocks/content/en/_index.md`: "Wait, are you an actual *human*?!? What a [refreshing change of pace](https://youtu.be/0MC55lU_L2E?t=47s)! ([why?](https://www.cnet.com/tech/tech-industry/bots-now-outnumber-humans-online-heres-why-it-matters/) 🤖)".
  - Created layout override in `zzo.ricc.rocks/layouts/partials/header/header-typewriter.html` to support subtitles or page Markdown content below typewriter animation.
  - Added responsive styles in `zzo.ricc.rocks/assets/sass/custom.scss` with theme gold links.
- 🇮🇹 **New Italian Blog Post (`content/it/posts/2026-10-07-vite-vere-gemini-flash/`)**:
  - Published *"Oltre l'Hype: Come l'App 'Vite Vere' usa Gemini Flash per Regalare Autonomia"* (DevFest Modena story on Flutter + Gemini Flash for cognitive accessibility).
- 🎈 **New English Article Draft (`content/en/posts/technology/2026-10-09-integrating-jev-with-antigravity-ruby-sdk/`)**:
  - Added *"Integrating Jev with my Ruby SDK for Antigravity"* (System One / System Two routing & shell guardrails with JEV + Gemini, `rujev` demo assets).
- 📊 **GA4 CLI Analytics Script (`bin/get_analytics.py` & `just stats` / `just analytics`)**:
  - Added `uv`-powered Python script to query Google Analytics 4 Realtime and 7-day reports for `ricc.rocks` and `goliardia`.
- 🧪 **Expanded Compliance Test Coverage (`tests/compliance_test.rb`)**:
  - Updated `compliance_test.rb` to validate both `content/en/posts/` and `content/it/posts/` (35 total tracked posts).

## [0.5.0] - 2026-10-08


### 🧪 Added & Fixed (by Gemini/Antigravity)
- 🧪 **Homepage & Essential Links Test Suite (`tests/homepage_links_test.rb`)**:
  - Added comprehensive automated assertions wired into `just test`, `just test-links`, and `just test-homepage` verifying:
    1. **Apps Portfolio Links (`💼 Portfolio`)**: Verified presence in Desktop Navbar (`navbar__menu-item--portfolio`), Mobile Navbar (`navbarm__menu--item--portfolio`), Footer (`footer__link`), and EN/IT About pages.
    2. **Curriculum Vitae (CV) Links (EN & IT + Extended HTML)**: Verified that both EN and IT homepages link to `/cv/ricc-onepager.pdf` (EN), `/cv/ricc-onepager-it.pdf` (IT), `/cv/ricc-cv.pdf` (EN Full), `/cv/ricc-cv-it.pdf` (IT Full), and `/cv/` (Extended HTML CV), and verified all static files exist on disk in `public/cv/` with non-trivial byte sizes.
    3. **Social & Author Identity Links**: Verified GitHub, LinkedIn, YouTube, Medium, StackOverflow, Twitter/X, Instagram, Email, and Bio Avatar (`/images/ricc-logo.png`) on EN & IT homepages.
    4. **EN/IT Parity, WebMCP, `llms.txt` & Zero Broken Local Links**: Verified Archive/Gallery pages, WebMCP `search_ricc_posts`, `/llms.txt`, and all 160+ local `<a href>` and `<img src>` references across EN/IT homepages and About pages resolve to real files in `public/` with zero raw Hugo shortcodes.
- 🐛 **Fixed Navbar Static `/cv/` Links & Expanded CV Dropdowns**:
  - Added CV dropdown items (EN 1-Page, IT 1-Page, EN Full, IT Full, Extended HTML) to `menus.en.yaml`, `menus.it.yaml`, and `languages.yaml` (`footerLinks`).
  - Added `/en/cv/*` and `/it/cv/*` 301 redirect rules to `static/_redirects`.
  - Populated `linkedin`, `medium`, and `instagram` in `params.yaml` `socialOptions`.
- 🐛 **Fixed Hugo v0.166+ `.Site.IsServer` Deprecation Crash**:
  - Replaced removed `.Site.IsServer` with `hugo.IsServer` across `layouts/partials/body/custom-body.html`, `layouts/partials/service/cloudflare-analytics.html`, and `themes/zzo2/layouts/partials/service/*.html`.

## [0.4.11] - 2026-10-06

### 📈 Configured
- **Google Analytics 4 (GA4) Measurement ID Activated**:
  - Configured `googleAnalytics: 'G-VWD1Q8QN2X'` and `services.googleAnalytics.id` in `config/_default/config.yaml`.
  - Both Cloudflare and Google Analytics 4 are now fully configured and active.

## [0.4.10] - 2026-10-06

### 📈 Configured
- **Cloudflare Web Analytics Token Activated**:
  - Configured `cloudflareAnalyticsToken` (`e1555d61535f4e47960cca85c859c05b`) in `params.yaml`.
  - Updated beacon tag in `cloudflare-analytics.html` with `type='module' defer`.

## [0.4.9] - 2026-09-23

### 📄 Updated
- **CV Artifacts Synchronized from `ricc-cv`**:
  - Updated HSLU university lecturing section to explicitly highlight both continuing education programs: [CAS Cloud Architecture](https://www.hslu.ch/de-ch/informatik/weiterbildung/technologies-and-methods/cas-cloud-architecture/) and [CAS Cloud and Platform Manager (CAS CPM)](https://www.hslu.ch/de-ch/informatik/weiterbildung/technologies-and-methods/cas-cloud/) across 7 consecutive cohorts (CAS CPM 7–13).
  - Synchronized updated `ricc-cv.pdf`, `ricc-cv-it.pdf`, `ricc-onepager.pdf`, `ricc-onepager-it.pdf`, `ricc-onepager.html`, `ricc-onepager-it.html`, `ricc-long-cv.md`, and `index.html`.

## [0.4.8] - 2026-09-23

### ✨ Added
- 📸 **Cloud Run Tracking Pixel Service (`services/pixel-tracker/`)**:
  - Implemented lightweight Ruby Sinatra / Puma service serving a 1x1 transparent GIF with cache-busting headers.
  - Generates structured JSON log records for Cloud Logging (capturing page, referrer, user agent, IP, and geo headers).
  - Includes `Dockerfile`, `Gemfile`, `config.ru`, `README.md`, and `justfile` for 1-command deployment (`just deploy`).
  - Added layout override [`layouts/partials/body/custom-body.html`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/layouts/partials/body/custom-body.html) and `pixelAnalyticsUrl` in `params.yaml` for zero-JS tracking in Hugo.

## [0.4.7] - 2026-09-23

### ✨ Added
- 📊 **Web Analytics Integration (Cloudflare & Google Analytics)**:
  - Created layout override [`layouts/partials/head/services.html`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/layouts/partials/head/services.html) restoring `google-analytics` in `zzo2` and adding Cloudflare Web Analytics support.
  - Added [`layouts/partials/service/cloudflare-analytics.html`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/layouts/partials/service/cloudflare-analytics.html) beacon snippet (conditionally enabled in production when token is set).
  - Added `cloudflareAnalyticsToken` parameter to [`params.yaml`](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/config/_default/params.yaml).
  - Created GitHub Issue [#7](https://github.com/palladius/ricc.rocks/issues/7).

## [0.4.6] - 2026-09-14

### ✨ Added & Updated
- 🇮🇹 **Italian Executive CV Published (`ricc-onepager-it.pdf`)**:
  - Deployed Italian 1-page Executive CV (`/cv/ricc-onepager-it.pdf`, `/cv/ricc-cv-it.pdf`, `/cv/ricc-onepager-it.html`).
  - Linked Italian CV in Italian top navigation (`menus.it.yaml`), Italian footer (`languages.yaml`), and Italian/English About pages (`content/it/about/index.md`, `content/en/about/index.md`).
- 🛡️ **Privacy Update**: Removed corporate email address (`ricc@google.com`) from all English and Italian CV PDFs and HTMLs.

## [0.4.5] - 2026-09-14

### ✨ Updated
- 📄 **Curriculum Vitae (EN PDF & HTML)**:
  - Linked `antigravity-ruby-sdk` (`https://github.com/palladius/antigravity-ruby-sdk`) and `sre-extension` (`https://github.com/gemini-cli-extensions/sre`) directly to their GitHub repositories.

## [0.4.4] - 2026-09-14

### ✨ Updated
- 📄 **Curriculum Vitae (EN PDF & HTML)**:
  - Verified HSLU start date (`May 2023 – Present`) and 7 consecutive cohorts taught (*CAS Cloud and Platform Manager CPM 7 through CPM 13* + *CAS Cloud Architecture*) at HSLU Informatik (Rotkreuz campus).

## [0.4.3] - 2026-09-14

### ✨ Updated
- 📄 **Curriculum Vitae (PDF & HTML)**:
  - Added University Lecturer role at **Hochschule Luzern (HSLU)** teaching GCP in CAS Cloud and Platform Manager (CAS CPM) & CAS Cloud Architecture.
  - Expanded Generative & Agentic AI competencies (open-source harnesses, `antigravity-ruby-sdk`, `sre-extension`, MCP, ADK, Gemini multimodal).
  - Embedded direct YouTube video links (`🎥`) and speaker pages for Google Cloud Next, George UX Conf, DevSecOps Day Bologna, RubyDay Verona, Rubycon Italy 2026, GDG Budapest, and Cloud Deploy Canary.

## [0.4.2] - 2026-09-11

### ✨ Added
- 📄 **Curriculum Vitae (PDF - English Executive Edition)**:
  - Added One-Pager executive CV (`ricc-onepager.pdf` and `ricc-cv.pdf`) to `static/cv/`.
  - Added CV link to footer (`footerLinks`) in English configuration.
  - Added CV link to main navigation menu (`menus.en.yaml`).
  - Linked CV PDF download in English "About Me" page (`content/en/about/`).

## [0.4.2] - 2026-10-14

### ✨ Added (by Gemini/Antigravity)
- 🦄 Added Barney Stinson quote and bot takeover link under homepage typewriter header:
  - Added tagline in `zzo.ricc.rocks/content/en/_index.md`: "Wait, are you an actual *human*?!? What a [refreshing change of pace](https://youtu.be/0MC55lU_L2E?t=47s)! ([why?](https://www.cnet.com/tech/tech-industry/bots-now-outnumber-humans-online-heres-why-it-matters/) 🤖)".
  - Created layout override in `zzo.ricc.rocks/layouts/partials/header/header-typewriter.html` to support subtitles or page Markdown content below typewriter animation.
  - Added responsive styles in `zzo.ricc.rocks/assets/sass/custom.scss` with theme gold links.

## [0.4.1] - 2026-07-05


### Fixed (by Gemini/Antigravity)
- 🐛 Fixed Google Search indexing 404 bugs:
  - Added Netlify redirect rules in `zzo.ricc.rocks/static/_redirects` to redirect old Redux posts, missing `index.json`, and deleted multilingual pages / tag queries.
  - Corrected relative social links for `youtube` and `google-plus` in `params.yaml` to avoid relative link generation.
  - Cleaned up broken relative markdown links in blog posts (`GEMINI.md` and `import-yaml.ts`).

## [0.4.0] - 2026-07-03

### ✨ Added (by Gemini/Antigravity)
- 🪨 Introduced "wikimoji" link icons framework:
  - Created [wikimoji.yaml](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/data/wikimoji.yaml) to centrally map URL domains to emojis and SVG icons.
  - Implemented [render-link.html](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/layouts/_default/_markup/render-link.html) Markdown render hook.
  - Added CSS styles in [custom.scss](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/assets/sass/custom.scss) for icon alignment.
- 💼 Configured custom emojis/icons for GitHub (SVG icon), LinkedIn (💼), Medium (SVG icon), YouTube (🎥), Twitter/X (🐦), Google Cloud (☁️), and internal links (🪨).
- 🧹 Removed manually added rock emojis from article markdown files to rely completely on the new automated framework.

## [0.3.1] - 2026-06-17

### 🔧 Fixed (by Gemini/Antigravity)
- 🔧 Replaced `medium-site` with `canonicalURL` in the frontmatter of `2022-11-09-mac-battery-on-gcp.md`.
- 🐛 Fixed trailing parenthesis in canonical URL and body footer link for the same post.

## [0.3.0] - 2026-06-17

### 🧪 Refined (by Gemini/Antigravity)
- 🧪 Made Medium article compliance validation (Rule 2) trigger conditionally only if the post is tagged with `#medium` or `medium`.
- 🗑️ Removed the requirement for `canonicalURL: absent` frontmatter on non-Medium posts, avoiding frontmatter metadata clutter.

## [0.2.9] - 2026-06-17

### 🔧 Added (by Gemini/Antigravity)
- 🔧 Added `just test-page <path>` target to both root and `zzo.ricc.rocks/` justfiles.
- 🧪 Updated `compliance_test.rb` to support testing individual specified files passed via command line arguments, resolving paths dynamically.

## [0.2.8] - 2026-06-17

### 🧪 Refined (by Gemini/Antigravity)
- 🧪 Swapped `medium-site` frontmatter key check with the standard Hugo `canonicalURL` key for Medium article compliance checks.
- ⏪ Reverted all post modifications to keep original files unmodified (relying on failing tests directly on their current state).

## [0.2.7] - 2026-06-17

### 🔧 Fixed (by Gemini/Antigravity)
- 🔧 Aligned existing post frontmatter and content to conform with [TESTING.md](file:///usr/local/google/home/ricc/git/ricc.rocks/zzo.ricc.rocks/TESTING.md) rules (added `medium-site`, footer links, and `summary` metadata where needed).
- 🚨 Intentionally left exactly 3 posts failing to demonstrate compliance test execution.

## [0.2.6] - 2026-06-17

### 🧪 Refined (by Gemini/Antigravity)
- 🧪 Refined snippet-extracting logic in compliance tests to mirror Hugo's actual logic (`summary` frontmatter, `<!--more-->`, and 70-word fallback).
- 🚨 Added snippet word count similarity validation (10 to 120 words).
- 🔗 Correlated Medium links detection by parsing both frontmatter (`canonicalURL`/`medium-site`) and post content to check that the end of page points to the Medium article.

## [0.2.5] - 2026-06-17

### 🚨 Added (by Gemini/Antigravity)
- 🚨 Added failing compliance tests executed via `just test` (`cd zzo.ricc.rocks && just test`).
- 🧪 Implemented checks for ZZO post compliance rules defined in `TESTING.md` (no images in initial snippets, presence of valid `medium-site` frontmatter key).

## [0.2.4] - 2026-06-17

### 🔀 Merged (by Gemini/Antigravity)
- 🔀 Merged branch `origin/main` into local `main`. Resolved conflict in deleted file `content/en/posts/technology/2026-06-05-worktree-multiagent-dev-flow/index.md` by accepting the remote deletion since the article has been split and published as "Crescendo of Agents (Part 1 & Part 2)".

### ⚡ Fixed (by Gemini/Antigravity)
- ⚡ Fixed local development fallback commands in both `zzo.ricc.rocks/justfile` (`just dev`) and `zzo.ricc.rocks/Makefile` (`make run`/`make test`/`make build`) to use `npx -y hugo-extended` instead of standard `hugo-bin`. This ensures the SCSS/TOCSS templates compile successfully when a local global Hugo is not present.
- 🚀 Installed global `hugo` extended edition via Homebrew to support fast local dev builds.


## [0.2.3] - 2026-06-15


### 🔧 Added (by Gemini/Antigravity)
- 🔧 Added fallback support for `npx -y hugo-bin server` in `zzo.ricc.rocks/justfile` to make `just dev` work out of the box when `hugo` is not installed on the system.

### 🐛 Fixed (by Gemini/Antigravity)
- 🐛 Fixed YAML tags syntax error in `2026-06-05-worktree-multiagent-dev-flow/index.md` which was causing RSS generation to fail during site builds.

## [0.2.2] - 2026-06-15


### ✨ Added (by Gemini/Antigravity)
- 💼 Added a flashy "Portfolio" button to the top navigation bar pointing to the user's about page.
- 🔧 Added fallback support for `npx -y hugo-bin` in `zzo.ricc.rocks/Makefile` when `hugo` command is not locally installed.

### 🐛 Fixed (by Gemini/Antigravity)
- 🐛 Fixed several pre-existing Hugo compilation errors:
  - Resolved duplicate `description` keys in Madeira, Photo, Family, and Sport gallery pages.
  - Resolved duplicate `author`/`draft` keys in `math-typesetting.md` and `about-me/index.md`.
  - Fixed YAML tags syntax error in `2026-06-05-worktree-multiagent-dev-flow/index.md` which was causing RSS generation to fail.

## [0.2.1] - 2026-02-04

### Added
- New "Redux" Medium article: "How I coded a Rails 8 CFP app in 30m with Antigravity" (Simplified version of the previous tech post).

## [0.2.0] - 2026-01-25

### Added
- Minor version bump for Netlify migration (Build Image update & Prerendering removal).
- New Blog Article: "How I coded a Rails 8 CFP app in 30m with Antigravity".

## [0.1.0] - 2026-01-14

### ✨ Added (by Gemini/Antigravity)
- 📝 New blog article: "AI-Powered SRE: How Gemini CLI Saved My Netlify Build"
  - Location: `zzo.ricc.rocks/content/en/posts/medium/2026-01-14-troubleshooting-cloud-build-with-gemini-cli/`
  - Documents real-world use case of using Gemini CLI for SRE troubleshooting
  - Covers Netlify build failure resolution and sponsor management workflow
- 📋 Updated `AI_FINDINGS.md` with article creation details
- 🔧 Updated `blueprint.yaml` with prod_url reference

### 🐛 Fixed (by Gemini/Antigravity)
- 🔧 Fixed Hugo build error in zzo2 theme by removing deprecated `google_analytics_async.html` template reference
  - This template was removed in Hugo v0.128+ but zzo2 theme was still referencing it
  - Site now builds successfully with Hugo v0.150.1

### 🎯 Changed (by Gemini/Antigravity)
- 📚 Enhanced `GEMINI.md` with commit guidelines (gitmoji, VERSION, CHANGELOG)
