---
title: "🐧🚴‍♂️🇮🇹 Drawing an Italian Puffin in a Google-Colored Tri-Suit with 2,049 Fourier Epicycles & Lyria 3.5"
date: 2026-11-03T10:30:00+01:00
lastmod: 2026-12-21T18:40:00+01:00
version: "1.1"
description: "How I used Gemini to combine a 2,049-harmonic Discrete Fourier Transform (DFT), a custom 120 BPM Google Lyria 3.5 track, and a Google 4-color laser reveal to draw an Italian Puffin on a racing bike."
summary: "Inspired by François Beaufort's Fourier epicycle demo, I tried my own Italian twist: a 2,049-circle Discrete Fourier Transform tracing an Italian Puffin on a racing bicycle, synced at 60fps to a 3-act Google Lyria 3.5 track, finishing with a Google four-color tri-suit reveal."
draft: false
enableToc: true
tocLevels: ["h2", "h3"]
libraries:
  - katex
image: "/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/images/stage4_google_trisuit_color_reveal.png"
categories:
  - AI
  - Technology
tags:
  - Google
  - Gemini
  - Lyria
  - Fourier
  - Mathematics
  - Python
  - Animation
---

<figure style="text-align: center; margin: 0.5rem auto 2rem auto;">
  <video controls preload="metadata" playsinline poster="/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/images/stage4_google_trisuit_color_reveal.png" style="max-width: 100%; height: auto; border-radius: 10px; box-shadow: 0 10px 35px rgba(0,0,0,0.65); border: 1px solid rgba(56, 189, 248, 0.35);">
    <source src="/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/images/italian_puffin_fourier_epicycles.mp4" type="video/mp4">
    Your browser does not support the HTML5 video tag.
  </video>
  <figcaption style="text-align: center; margin-top: 0.75rem; font-size: 0.95rem; opacity: 0.9;">
    🎬 Full 1080p 60fps video (turn sound ON 🔊!): <code>2,049</code> spinning Fourier circles go from one sad ellipse (<code>M = 2</code>, <code>60.20%</code> error) to sub-pixel precision (<code>M = 2,049</code>, <code>0.12%</code> error), synced to a 120 BPM Google Lyria 3.5 track before the 4 Google colors and Italian flag 🇮🇹 light up the tri-suit.
    <br/>
    👉 <a href="/demos/fourier-italian-puffin/" target="_blank" rel="noopener">Launch the Interactive HTML5 Canvas Studio (scrub M = 2..2,049 live in your browser) ↗</a>
    &nbsp;|&nbsp;
    💻 <a href="https://github.com/palladius/public-demos-fourier-epicycle-italian-puffin" target="_blank" rel="noopener">Source code &amp; assets on GitHub (<code>palladius/public-demos-fourier-epicycle-italian-puffin</code>) ↗</a>
  </figcaption>
</figure>

---

## 🎯 The two prompts behind this demo (typos and all!)

A few days ago my colleague François Beaufort (`@fofrAI`) shared a super cool Fourier epicycle demo ([x.com/fofrAI/status/2110045963951956250](https://x.com/fofrAI/status/2110045963951956250)) built with Gemini. It mixed Python math (not Ruby, I know!), HTML5 rendering, and generated music from one short prompt. Pretty wild stuff!

You've probably seen Simon Willison's classic "Pelican on a Bicycle" benchmark around, right? Well, I wanted to give it my own Italian twist: a puffin on a road bike wearing a Google-colored tri-suit 🐧🚴‍♂️🇮🇹 (yes, my wife called me "Puffin", mystery solved! And very subtle, I know!). Also, the YouTube video I made yesterday came out super grainy, so I put the crisp 1080p MP4 right at the top here. Turn your sound on 🔊!

I promised I'd paste the exact prompts I typed into the agent, typos and all :) I split them in two parts: first to actually build the thing, then to wrap it into this blog post and a public GitHub repo.

### Part 1: The prompt to get the job done (math, video, and Lyria 3.5 audio)

```text
Make a slow-reveal Fourier epicycle video of an Italian Puffin in a tri-suit riding a bycicle, make the video in the style of the attached reference image, add a cinematic soundtrack using Lyria 3.5 and sync the music. The colors of the trisuit should appear after the epicycles are done, and remind of the four Google colors.

You can use https://x.com/fofrAI/status/2110045963951956250 for inspiration. Create a folder and add artifacts to that folder togethe rwith what you do and all -> I'll use this for a demo / article to show how powerful Gemini is.
```

### Part 2: The prompt to write this post and build the public repo

*(Note: this was [originally pasted in Italian](https://github.com/palladius/public-demos-fourier-epicycle-italian-puffin/blob/main/README.md#L32-L43), translated to English here.)*

```text
Put the article in ricc.rocks with the final video at the top :)
Does ricc.rocks support mp4 or only gif? Help me out. The YT video I made yesterday is super grainy, low q.

Can you create a public demo GH repo like: public-demos-fourier-epicycle-italian-puffin/ where you pour the code in/out (but not the article) plus a README pointing to the article?

The prompt I gave you needs to go in all its glory in the README and the article, in two parts:
1. needed to get the job done
2. needed to write this article and generate this GH repo
```

If you just want to jump straight into the code, DFT coefficients, and assets, grab the repo here: [github.com/palladius/public-demos-fourier-epicycle-italian-puffin](https://github.com/palladius/public-demos-fourier-epicycle-italian-puffin) 📦

---

## 🐧🚴‍♂️🇮🇹 What the agent actually built from Part 1

Honestly, I was pretty surprised how cleanly all the pieces came together from that first prompt:

- An aerodynamic Italian puffin (*Pulcinella di mare*, if you want the proper Italian name!) riding a road racing bike, rocking an `"ITALIA"` 🇮🇹 aero helmet and a geometric triathlon tri-suit.
- A real 2,049-harmonic Discrete Fourier Transform (DFT) over $k \in [-1024, +1024]$ tracing the entire closed curve tip-to-tail. The L2 error starts at a goofy `60.20%` (`M = 2` circles) and drops all the way down to `0.12%` (`M = 2,049`), with a handy 4.5x microscope loupe zoomed right onto the drawing tip.
- Strict monochrome blueprint while the circles are spinning (`t = 0.0s` to `19.6s`). No color spoilers! Once it finishes (`t = 20.0s` to `30.77s`), four laser sweeps light up the tri-suit in Google's four colors (`#4285F4` Blue, `#EA4335` Red, `#FBBC05` Yellow, `#34A853` Green) plus the Italian tricolore 🇮🇹.
- A custom 3-act, 120 BPM instrumental track from Google Lyria 3.5 🎶. The renderer slices the audio at 60 Hz into RMS loudness, sub-bass (`< 260 Hz`), and high-frequency onsets so the visual pulse actually rides the beat.

![Reference Blueprint Illustration of the Italian Puffin in a Google-Colored Tri-Suit](/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/images/reference_italian_puffin_trisuit.png)

---

## 🧮 How the math works (2,049 spinning circles!)

Don't worry, the math here is actually pretty clean (and super satisfying if you like complex numbers :) ). Take any closed 2D outline and sample it at $N = 2049$ evenly spaced points around its arc length. Center it on its geometric centroid so the $k = 0$ DC offset vanishes, and you've got a discrete complex signal:

<div class="math-block">
$$
z_n = x_n + i\,y_n, \quad n \in \{0, 1, \dots, N - 1\}
$$
</div>

Now run a Discrete Fourier Transform across symmetric frequencies $k \in [-1024, +1024]$ to get each complex harmonic $X_k$:

<div class="math-block">
$$
X_k = \frac{1}{N} \sum_{n=0}^{N-1} z_n \, e^{-i \frac{2\pi}{N} k n} = A_k \, e^{i \varphi_k}
$$
</div>

That's literally your whole circle recipe: $A_k = |X_k|$ is the circle's radius, $\varphi_k = \arg(X_k)$ is its starting angle, and $k$ is how fast it spins per cycle (counterclockwise if $k > 0$, clockwise if $k < 0$).

Sort all 2,049 harmonics from biggest radius to smallest ($A_{k_1} \ge A_{k_2} \ge \dots \ge A_{k_{2049}}$). Now you can draw a partial approximation $z_M(t)$ using just the top $M$ circles:

<div class="math-block">
$$
z_M(t) = \sum_{m=1}^{M} X_{k_m} \, e^{i \, 2\pi k_m t}, \quad t \in [0, 1)
$$
</div>

And here's my favorite bit (shoutout to Parseval's Theorem!): the relative $L_2$ error when you stop at $M$ circles is just the leftover energy sitting in the tail harmonics $m > M$ that you haven't drawn yet:

<div class="math-block">
$$
\text{Error}(M) = \sqrt{\frac{\sum_{m=M+1}^{2049} |X_{k_m}|^2}{\sum_{m=1}^{2049} |X_{k_m}|^2}} \times 100\%
$$
</div>

### How fast does it converge?

| Harmonic Tier (`M` Circles) | Video Timestamp (`t`) | Relative L2 Error | Visual Milestone |
| ---: | :---: | ---: | :--- |
| `2` circles | `0.0s` | `60.20%` | Single elliptical orbit |
| `5` circles | `2.8s` | `46.29%` | Cosmic figure-eight loop |
| `16` circles | `6.0s` | `31.12%` | Front & rear wheel lobes separate from torso |
| `50` circles | `9.5s` | `14.16%` | Bicycle frame & hunched puffin silhouette emerge |
| `165` circles | `13.0s` | `2.35%` | Helmet, beak, handlebars & spokes lock in |
| `580` circles | `16.0s` | `0.33%` | Tri-suit panel seams & crankset sharpen |
| `2,049` circles | `19.6s` | `0.12%` | Sub-pixel convergence across all 2,049 harmonics |

---

## 🖼️ The 4 stages of the reveal

### Stage 1: Coarse harmonics (`M = 5` circles, `46.29%` error)

At `t = 2.8s`, you're only looking at the 5 biggest circles tracing a wobbly figure-eight. Check the top-right corner though: that 4.5x microscope zooms straight into the tip so you can watch the tiny vector chain spinning.

![Stage 1: Act I Coarse Epicycles (M = 5 Circles)](/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/images/stage1_coarse_circles.png)

### Stage 2: Mid-harmonic speedup (`M = 43` circles, `16.57%` error)

By `t = 8.5s`, the 120 BPM Juno-60 arpeggio kicks in and `43` circles are already enough to spot both wheels, the frame triangle, and our puffin tucked into aero mode 🚴‍♂️.

![Stage 2: Act II Mid-Harmonic Convergence (M = 43 Circles)](/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/images/stage2_mid_circles.png)

### Stage 3: All 2,049 circles locked in (`0.12%` error)

At `t = 19.6s`, all `2,049` harmonics lock in at `0.12%` error. The whole puffin and racing bike are crisp and done. Still 100% black and white! No color cheating yet :)

![Stage 3: Full 2,049 Harmonics & Monochrome Blueprint Lock](/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/images/stage3_full_2049_epicycles_mono.png)

### Stage 4: The Google 4-color tri-suit & `"ITALIA"` 🇮🇹 payoff

Now the fun part! Right after the circles finish (`t > 20.0s`), the brass hits and four laser waves sweep across the suit: Google Blue (`#4285F4`), Red (`#EA4335`), Yellow (`#FBBC05`), and Green (`#34A853`), finishing with the `"ITALIA"` 🇮🇹 helmet flag and that striped puffin beak.

![Stage 4: Post-Epicycle Google 4-Color Tri-Suit & ITALIA Reveal](/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/images/stage4_google_trisuit_color_reveal.png)

---

## 🎵 Syncing 3 acts of music with Google Lyria 3.5

I asked Google Lyria 3.5 for a 120 BPM instrumental track split into three acts so the music actually follows what's happening on screen (give it a quick listen below 🎧):

<figure style="text-align: center; margin: 1.2rem auto;">
  <audio controls preload="metadata" style="width: 100%; max-width: 640px;">
    <source src="/en/posts/technology/2026-11-03-fourier-epicycles-italian-puffin/images/soundtrack_lyria35.mp3" type="audio/mpeg">
    Your browser does not support the audio element.
  </audio>
  <figcaption style="font-size: 0.9rem; opacity: 0.85; margin-top: 0.4rem;">
    🎧 Standalone 30.77s Google Lyria 3.5 instrumental track (120 BPM, 3 acts)
  </figcaption>
</figure>

Here's how the three acts line up with the video:

- Act I (`0.0s` to `8.0s`, RMS `0.11` to `0.16`): kalimba and harp plucks keeping it gentle while the big slow circles (`M = 2` to `36`) get going.
- Act II (`8.0s` to `19.6s`, RMS `0.25` to `0.71`): 16th-note Juno-60 arpeggios and rising strings as we ramp from `M = 50` up to `M = 2,049`. Loudness peaks right at `t = 19.5s` (`RMS = 0.709`), just as the last circle closes the monochrome wireframe!
- Act III (`19.6s` to `30.77s`, RMS `0.40` to `0.69`): brass fanfare and synthwave leads while the color sweeps paint the suit one panel at a time:
  1. 🔵 `t = 20.0s`: Google Blue (`#4285F4`) hits the shoulder and aero sleeve.
  2. 🔴 `t = 21.1s`: Google Red (`#EA4335`) fills the torso and upper thigh.
  3. 🟡 `t = 22.2s`: Google Yellow (`#FBBC05`) lights up the diagonal chest wedge and trim.
  4. 🟢 `t = 23.3s`: Google Green (`#34A853`) covers the rear hip and compression shorts.
  5. 🇮🇹 `t = 24.4s`: the `"ITALIA"` helmet flag, striped beak, and cycling shoes pop into full color!

Go play with the [interactive HTML5 Canvas Fourier Studio](/demos/fourier-italian-puffin/) right in your browser (you can scrub `M` from `2` all the way to `2,049` circles yourself!), or clone [palladius/public-demos-fourier-epicycle-italian-puffin](https://github.com/palladius/public-demos-fourier-epicycle-italian-puffin) on GitHub and draw your own weird bird on a bike! :)
