---
Title: "Banana Split: Turning Nano Banana 3 Layers and Depth Maps into 2.5D Cinema"
Description: "Hands-on with Gemini Nano Banana 3 GA on Google Cloud: native RGBA stickers, 4-layer splits, metric depth maps, a 6.6x megapixel token discount, and a Hitchcock Vertigo zoom in Python."
Summary: "Gemini Nano Banana 3 ships native RGBA alpha, registered layers, and metric depth maps. Here's how I paired those files with 100 lines of local Python to build tilting slide stickers, a rail-hugging Zurich tram, and a Hitchcock Vertigo zoom."
Date: "2026-12-21T18:30:00+01:00"
PublishDate: "2026-12-22"
Draft: false
Status: done
Authorship: "ai-gen"
Priority: P2
GunningFog: "12.47"
SlopScore: "10.78"
User: ricc
Author: "Riccardo Carlesso"
Host: "derek"
Harness: "jetski"
Model: "gemini"
Generator: "article-creator-v2"
Version: "0.2.0"
Bug: "b/596234586"
CTA: "https://docs.cloud.google.com/gemini/platform/models/gemini/nano-banana-3?utm_campaign=CDR_0x89ad3e41_awareness_b596234586&utm_medium=external&utm_source=blog"
Platform: "ricc.rocks and Medium"
Image: "/en/posts/technology/2026-12-21-nano-banana-3-ga/images/hero_image.jpg"
enableToc: true
tocLevels: ["h2", "h3"]
Categories:
  - AI
  - Technology
Tags:
  - GoogleCloud
  - Gemini
  - NanoBanana3
  - AgenticAI
  - Python
---

Most AI image models hand you a solid brick where background and subject arrive glued into one opaque rectangle, so dropping that PNG onto a dark conference slide leaves an ugly white box (we have all been there).

<!--more-->

{{< img src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/hero_image.jpg" caption="Riccardo on the Lake Zurich promenade holding an espresso while slicing a Swiss panorama into floating transparent RGBA layers, a waving banana sticker, and a rainbow depth prism" alt="Riccardo on the Lake Zurich promenade holding an espresso while slicing a Swiss panorama into floating transparent RGBA layers, a waving banana sticker, and a rainbow depth prism" position="center" >}}

On December 8, 2026, Google Cloud shipped [Gemini Nano Banana 3 (`gemini-nano-banana-3`) in General Availability](https://docs.cloud.google.com/release-notes?utm_campaign=CDR_0x89ad3e41_awareness_b596234586&utm_medium=external&utm_source=blog#December_08_2026). Two days later, I grabbed an espresso ☕️ in Zurich and tested the `v1beta` Interactions API on real workloads.

Nano Banana 3 gives you composable files: native RGBA alpha, registered depth layers, metric depth maps in meters, clean background plates, and editable layered SVGs. I fed those outputs into ~100 lines of local Python/SciPy, and Wham! 🍌 Static Lake Zurich pictures turned into tilting slide stickers plus a Hitchcock *Vertigo* dolly zoom, and I didn't even touch a video model!

Below you'll see the 30-second Golden Path, my December demos with all the bugs I hit, plus the 6.6x megapixel token discount and an `IF/USE` lookup table for AI agents 🤖.

---

## 🚀 The 30-Second Golden Path

Call `client.interactions.create` on `v1beta` with a paid-tier Gemini API key (or Google Cloud's Gemini platform) and a `600_000` ms timeout. Latency varies wildly (`26s` around lunch, `97s` earlier that morning for identical `1K` stickers). Skip `temperature`, `topP`, `topK`, and `seed`: per the [Nano Banana 3 docs](https://docs.cloud.google.com/gemini/platform/models/gemini/nano-banana-3?utm_campaign=CDR_0x89ad3e41_awareness_b596234586&utm_medium=external&utm_source=blog), any sampling parameter returns `HTTP 400 INVALID_ARGUMENT`.

```python
# /// script
# requires-python = ">=3.10"
# dependencies = ["google-genai>=3.2.0", "pillow>=10.0.0"]
# ///
import base64, os
from io import BytesIO
from google import genai
from PIL import Image

client = genai.Client(
    api_key=os.environ["GEMINI_API_KEY"],
    http_options={"api_version": "v1beta", "timeout": 600_000},
)

res = client.interactions.create(
    model="gemini-nano-banana-3",
    input=[{
        "type": "text",
        "text": (
            "Cute cartoon yellow banana mascot in a chef hat and red "
            "Swiss-cross sunglasses, Pixar 3D, crisp edges, no drop "
            "shadow, no outer glow, no white outline"
        ),
    }],
    response_format={
        "type": "image",
        "mime_type": "image/png",
        "image_size": "2K",
        "aspect_ratio": "1:1",
        "background": "transparent",
    },
)

for step in res.steps or []:
    for blk in getattr(step, "content", None) or []:
        if getattr(blk, "type", None) == "image" and blk.data:
            raw = base64.b64decode(blk.data)
            Image.open(BytesIO(raw)).convert("RGBA").save("sticker.png")
```

{{< img src="/en/posts/technology/2026-12-21-nano-banana-3-ga/rendered/mermaid_fe8ccec818.png" caption="Architecture Diagram" alt="Architecture Diagram" position="center" >}}

All CLI wrappers and offline renderers live in my public [`nano-banana-ricc` skill on GitHub](https://github.com/palladius/gemini-cli-palladius-public-goodies/tree/main/skills/nano-banana-ricc) 📦.

---

## 🎨 Native RGBA Stickers for Dark Slides

Pass `"background": "transparent"` and you get a real RGBA PNG right back. Watch your prompt wording, though. Avoid typing `"white background"` or `"checkerboard"`, because the model takes you literally and paints fake gray squares onto solid pixels!

{{< img src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-transparent-sticker-demo.jpg" caption="Native RGBA banana mascot generated by Nano Banana 3 composited over a transparency checkerboard on the left and a deep purple gradient on the right" alt="Native RGBA banana mascot generated by Nano Banana 3 composited over a transparency checkerboard on the left and a deep purple gradient on the right" position="center" >}}

Existing logos keep their lettering intact too. I fed our [SRE Extension](https://github.com/gemini-cli-extensions/sre) dragon logo with `--background transparent` (`2048x2048`, `42%` empty pixels, `26s`), then requested an undocumented grayscale height map (`white = raised`, `black = empty`). My offline `animate_25d.py sticker` script computes surface normals to sweep a specular highlight across the glossy tubes and write an animated sticker with smooth alpha.

> **Did you know?** The [SRE Extension](https://github.com/gemini-cli-extensions/sre) has now graduated into the official [SRE Plugin](https://github.com/GoogleCloudPlatform/sre-plugin)! 🐉 Below, watch our tilting SRExt sticker get stamped live into **SRE Plugin** (rendered as a pure looping GIF from two Nano Banana 3 transparent stickers!).

{{< img src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-srext-to-plugin.gif" caption="Animated GIF starting from the tilting SRExt dragon sticker as the golden yellow Plugin badge stamps in from the top right with a sparkle burst to graduate it into the SRE Plugin" alt="Animated GIF starting from the tilting SRExt dragon sticker as the golden yellow Plugin badge stamps in from the top right with a sparkle burst to graduate it into the SRE Plugin" position="center" >}}

{{< img src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-sreplugin-overlay-check.png" caption="Tilting SRE Plugin die-cut sticker rendered with real alpha over dark navy, teal gradient, and cream slide backgrounds" alt="Tilting SRE Plugin die-cut sticker rendered with real alpha over dark navy, teal gradient, and cream slide backgrounds" position="center" >}}

Use animated WebP for browser decks (Marp/Reveal.js) since GIF's 1-bit alpha leaves jagged fringes; use static RGBA PNG or background-matched MP4 in Google Slides.

---

## 🚃 Four Registered Layers (and the Vanishing Tree)

Asking for `3` to `6` layers returns pixel-registered PNGs: an opaque inpainted background (`layer_0`) plus transparent foreground planes (`1..N-1`). Leave `background` on `auto` so the sky stays solid!

```bash
uv run scripts/generate_image_nb3.py -f zurich.png -i scene.png \
  --layers 4 -r 2K \
  --layer-desc "far background: sky, Alps, hills, fully inpainted" \
  --layer-desc "lake + paddle steamer" \
  --layer-desc "railings, flower boxes, tree branches" \
  --layer-desc "tram, bench with cat, foreground flowers"
```

{{< img src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-layers-contact-sheet.jpg" caption="Contact sheet showing original Lake Zurich illustration, four decomposed Nano Banana 3 layers, and restacked composite where an unnamed left tree vanished" alt="Contact sheet showing original Lake Zurich illustration, four decomposed Nano Banana 3 layers, and restacked composite where an unnamed left tree vanished" position="center" >}}

Notice two field quirks right away on that contact sheet. Continuous surfaces like lake water naturally merge into `layer_0` (which actually helps, because the paddle steamer glides across the water without dragging a square blue patch behind it), while anything you forget to list in `--layer-desc` disappears from every single output PNG (look at the far-left margin behind the red tram, where that whole green tree vanished). Always name every object you want to keep.

{{< img src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-sprite-tram-boat-keys.jpg" caption="Four key frames showing the Swiss paddle steamer drifting across Lake Zurich while the red Zurich tram rides the perspective rails toward the camera" alt="Four key frames showing the Swiss paddle steamer drifting across Lake Zurich while the red Zurich tram rides the perspective rails toward the camera" position="center" >}}

<figure style="text-align: center; margin: 1.5rem auto;"><video controls autoplay loop muted style="max-width: 100%; height: auto; border-radius: 5px;"><source src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-sprite-tram-boat.mp4" type="video/mp4">Your browser does not support the video tag.</video><figcaption style="text-align: center; margin-top: 0.5rem;"><strong>Animated Zurich tram and Lake Zurich paddle steamer driven by offline sprite physics over Nano Banana 3 layers</strong></figcaption></figure>

My first two builds made the Zurich tram levitate over the cobblestones! Fixing it took pure geometry: I detected the real tracks in `layer_2` with RANSAC (slope `~0.25`), glued the wheels to that line, and matched the ground plane's camera drift plus a contact shadow as the tram scaled down from the horizon. Boom! 🚃

---

## 🎥 Metric Depth Maps, Occlusion, and a 9-Try *Vertigo* Zoom

Nano Banana 3 returns both grayscale relative depth and official rainbow metric depth maps (`0 m` black through `50 m` pale pink to white infinity).

{{< img src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-depth-maps.jpg" caption="Left to right: grayscale relative depth map, official rainbow metric depth map of Riccardo on Lake Zurich, and sticker height map" alt="Left to right: grayscale relative depth map, official rainbow metric depth map of Riccardo on Lake Zurich, and sticker height map" position="center" >}}

My KD-tree decoder (`decode_metric_depth.py`) interpolates in inverse depth (`1/m`) and recovered eerily plausible distances from my Lake Zurich espresso scene: cup `0.46 m`, face `0.67 m`, laptop `1.0 m`, railing `1.4 m`, lake `5.5 m`, steamer `~22 m`, Alps saturating near `246 m`.

{{< img src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-metric-depth-decoded.jpg" caption="Decoded inverse-depth grayscale preview with percentile meter stats across Riccardo's Lake Zurich scene" alt="Decoded inverse-depth grayscale preview with percentile meter stats across Riccardo's Lake Zurich scene" position="center" >}}

With real depth in meters, you can even run depth-occluded sprites — like this Swiss paddle steamer sailing *behind* my head on Lake Zurich while the camera orbits:

{{< img src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-ricc-boat-25d-keys.jpg" caption="Four key frames showing a Lake Zurich paddle steamer crossing cleanly behind Riccardo via per-pixel depth occlusion" alt="Four key frames showing a Lake Zurich paddle steamer crossing cleanly behind Riccardo via per-pixel depth occlusion" position="center" >}}

<figure style="text-align: center; margin: 1.5rem auto;"><video controls autoplay loop muted style="max-width: 100%; height: auto; border-radius: 5px;"><source src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-ricc-boat-25d.mp4" type="video/mp4">Your browser does not support the video tag.</video><figcaption style="text-align: center; margin-top: 0.5rem;"><strong>2.5D camera orbit with a Lake Zurich paddle steamer passing behind Riccardo using per-pixel metric depth occlusion</strong></figcaption></figure>

My favorite December demo is the Hitchcock *Vertigo* dolly zoom (camera pulls back by `t`, lens zooms in so `Z = d_s` stays fixed at `M = 1.0` while infinity looms `1.45x`):

```text
M(Z) = ((d_s - t) / d_s) * (Z / (Z - t))
```

{{< img src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-ricc-vertigo-keys.jpg" caption="Start versus peak frame of the Hitchcock Vertigo dolly zoom: Riccardo and his espresso stay fixed while the paddle steamer and Swiss Alps loom 1.45x larger" alt="Start versus peak frame of the Hitchcock Vertigo dolly zoom: Riccardo and his espresso stay fixed while the paddle steamer and Swiss Alps loom 1.45x larger" position="center" >}}

<figure style="text-align: center; margin: 1.5rem auto;"><video controls autoplay loop muted style="max-width: 100%; height: auto; border-radius: 5px;"><source src="/en/posts/technology/2026-12-21-nano-banana-3-ga/images/nb3-ricc-vertigo.mp4" type="video/mp4">Your browser does not support the video tag.</video><figcaption style="text-align: center; margin-top: 0.5rem;"><strong>Hitchcock Vertigo dolly zoom built offline from a Nano Banana 3 metric depth map, clean plate, and transparent subject cut-out</strong></figcaption></figure>

Getting this clip clean took **nine tries** and plenty of espresso ☕️. Single-layer warps tore ugly ghost halos along the depth cliff where my shoulder (`0.67 m`) meets the Alps (`infinity`), depth thresholds grabbed iron railing bars, and plate subtraction left Swiss-cheese pinholes even though Nano Banana 3's clean plate shifted untouched pixels by only `0.75/255`. The winning trick came from Nano Banana 3 itself: I extracted my transparent subject cut-out matte and locked it as a rigid foreground card (`M = 1.0`), dropping shoulder/cup wobble to `0.00/255` (down from `21.9/255`). That fixed it completely!

---

## 💰 The 6.6x Megapixel Discount

Check the [official Nano Banana 3 token table](https://docs.cloud.google.com/gemini/platform/models/gemini/nano-banana-3?utm_campaign=CDR_0x89ad3e41_awareness_b596234586&utm_medium=external&utm_source=blog): picking `2K` over `1K` gives you **4x the pixels for 1.5x the tokens**!

| Output Tier | Approx. Area | Output Image Tokens | Tokens / MP | Relative Cost / MP |
| :--- | :--- | :--- | :--- | :--- |
| **1K (default)** | ~1 MP | `1,120` | `~1,120` | `1.0x` |
| **2K** | ~4 MP | `1,680` | `~420` | **2.67x cheaper** |
| **4K** | ~16 MP | `3,780` | `~236` | **4.7x cheaper** |
| **8K** | ~67 MP | `11,340` | `~169` | **6.6x cheaper** |

Also keep a few billing details in mind: layers bill individually (`4 x 2K = 6,720` tokens), editable layered SVGs (`task = "SVG_LAYERING"`) include the flattened PNG preview for `0` image tokens, and direct upsampling (`task = "UPSCALE"`) uses `0` thinking tokens.

---

## 🤖 Agent Experience (AX): Gotchas & `IF / USE` Matrix

When I wired Nano Banana 3 into autonomous coding agents, a handful of operational traps bit me right away:

- Keep `timeout=600_000` ms (a 4-layer `high`-thinking call took `227s`).
- Always pass `ffmpeg -nostdin` or background subagents hang forever reading `stdin` 😅.
- Keep your legacy `generateContent` script untouched for free-tier keys; ship a sibling NB3 script.
- Launch limits: `locations/global` only (no data residency / CMEK yet), binary masks cap at `2K`.
- Count `alpha < 16` as empty when computing sprite bounding boxes.

| Observable Condition (`IF`) | Canonical Choice (`USE`) | Exact Flag / Mode |
| :--- | :--- | :--- |
| Transparent icon, sticker, or slide cut-out | `gemini-nano-banana-3` | `background="transparent"`, `image_size="2K"` |
| Parallax scene or multi-part asset | `gemini-nano-banana-3` | `3-6` layers (`background` unset / `auto`, `thinking="high"`) |
| Slide graphic with live editable text | `gemini-nano-banana-3` | `task="SVG_LAYERING"` (`image/svg+xml`) |
| High-res upscale of an existing image | `gemini-nano-banana-3` | `task="UPSCALE"` (`0` thinking tokens) |
| Free-tier API key / quick 1K-2K edit | `gemini-nano-banana-2.1` | Standard `generateContent` endpoint |
| Real physics video + audio (3-15s) | `gemini-omni-1.2-flash` | Interactions API video (replaces Veo in Gemini API) |

Verify every generated RGBA PNG automatically before committing (`verify_rgba.py`):

```python
import json
from PIL import Image

im = Image.open("sticker.png")
assert im.mode == "RGBA", f"Expected RGBA, got {im.mode}"

hist = im.getchannel("A").histogram()
clear = sum(hist[:16]) / sum(hist)
assert clear >= 0.10, f"Too opaque ({clear:.1%}); check background flag"

print(json.dumps({
    "status": "ok",
    "size": f"{im.width}x{im.height}",
    "transparent_ratio": round(clear, 3),
}))
```

You don't have to settle for flat opaque bricks anymore! Grab the [Gemini Nano Banana 3 docs](https://docs.cloud.google.com/gemini/platform/models/gemini/nano-banana-3?utm_campaign=CDR_0x89ad3e41_awareness_b596234586&utm_medium=external&utm_source=blog) (plus the [Gemini API image guide](https://ai.google.dev/gemini-api/docs/image-generation?utm_campaign=CDR_0x89ad3e41_awareness_b596234586&utm_medium=external&utm_source=blog)) and clone my [`nano-banana-ricc` scripts](https://github.com/palladius/gemini-cli-palladius-public-goodies/tree/main/skills/nano-banana-ricc) to slice your first espresso photo into 2.5D cinema! 🍌☕️

*📝 This article will also be published on Medium — link coming soon.*
