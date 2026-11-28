---
name: webbuild
description: Build professional, distinctive, pitch-ready business websites — including scroll-driven "3D" heroes (AI video scrubbed by scroll), real-time Three.js / React Three Fiber scenes, GSAP + Lenis motion, and treated-video shaders — that do NOT look AI-generated. Covers the brief, reverse-engineering reference sites, design system (type, colour, layout, copy), hero/asset pipeline, performance and accessibility, visual QA with screenshots, a slop linter, deployment, and pitching the site to a local business. Use this whenever the user wants to build, redesign or polish a website or landing page, mentions 3D websites, scroll animations, Awwwards-style or "$10K" sites, Three.js/GSAP/Spline, wants a site "like" another site, wants to rebuild a business's site to pitch or sell it, or complains a site looks generic / like AI slop — even if they don't say "webbuild".
---

# webbuild

Make websites a business owner would pay for: specific to *them*, fast on a phone, one
memorable moment, and nothing that screams "an AI made this". The craft is mostly in the
choices before code and in looking at the result honestly afterwards.

Paths below are relative to this skill's folder (`scripts/`, `references/`, `assets/`).

## 0. Set up the project (2 min)

- New site → copy `assets/starter/` into the project folder (plain HTML + CSS + ES modules,
  pinned CDN imports, no build step: deploys anywhere, easy to edit). Use Next.js / Astro / R3F
  only if the user asks or the project already uses them (`references/3d-playbook.md` §5).
- Existing project → keep its framework, tokens and components; this skill adds direction,
  motion and QA, not a rewrite.
- Create `BUILD_NOTES.md` in the project. It's the memory across context resets: brief,
  decisions, open questions, fixes that worked.

## 1. Brief — get the real business

Gather (from the user, the business's current site, Google Business Profile, Instagram):
name, what they sell, where, since when, the **one primary action** (call / book / order /
quote / visit), real proof (rating + count, years, licences, press), real photos, logo/colours,
hours, address, phone. Write the 5-line brief from `references/design-system.md` §2 into
`BUILD_NOTES.md`.

Never invent facts — fabricated reviews, stats, prices or addresses in a pitch destroy trust
the moment the owner reads them. Instead:
- **Write around unknowns** so the demo still reads finished: "Koregaon Park, Pune" instead of
  a made-up street number; "Rated 4.7 on Google" instead of invented quotes; service names
  without prices, or "from ₹…" only if known.
- Where a fact is genuinely required (phone, exact address, hours), use a visible
  `{{placeholder}}` — `slop_check.py` blocks shipping until it's filled.
- Put every unknown and assumption on an "Ask the client" list for the final report.

For a creator or channel site, ask for (or pull) the dashboard numbers and the profile
picture up front: YouTube Studio / Instagram insights screenshots, plus vidIQ or similar if
connected. A Results section built from real numbers is what sells it.

If the brief is thin and the user is around, ask at most 3 questions (business + city,
primary action, any site they love). If they want you to just go, make sensible assumptions,
write them down, and keep moving.

## 2. Reference (when the user names a site, sends a recording, or wants a "rebuild")

Follow `references/reverse-engineer.md`: `node scripts/teardown.mjs <url>` measures the stack,
fonts, palette, media and shader evidence and screenshots the scroll; screen recordings become
frames you read and turn into a beat-by-beat motion spec. When that quick pass can't explain
an effect, go deeper with REA's engine: `scripts/rea-teardown.sh <url>` captures the page,
fingerprints the bundle and exports every script so you can read how it's actually built
(guides in `references/rea/`). Record OBSERVED → INFERENCE → DECISION. Learn the technique;
never copy brand, copy, assets or code.

## 3. Direction — plan, then attack the plan

Read `references/design-system.md` (the anti-slop rules — classic *and* the newer
"tasteful AI" tells like cream + terracotta, ALL-CAPS eyebrows, editorial hairlines). In
`BUILD_NOTES.md` write:
- 4–6 named colour tokens taken from the business, type pairing + roles, radius language
- ASCII wireframe of each section (vary the rhythm — no hero → 3 cards → logos → testimonials)
- the **signature moment** (exactly one) and why it fits *this* business
- 3 principles that make it distinctive

Then review the plan against the tell list and, for each choice that reads as a default,
justify it for this business or change it. Asking "could this belong to another business if
I swapped the logo?" catches most problems here, where they're cheap.

For an undecided direction the user wants to choose, show 2–3 genuinely different directions
(a still or a quick HTML sketch each) before building — `21st-ui-explore` can help if installed.

## 4. Hero — pick the mode that serves the business

`references/3d-playbook.md` §1 has the decision table. Short version:
- **still** (great photo/type) — places, food, salons, clinics, services. Often the right call.
- **video** — atmosphere loop, ideally *treated* with `assets/starter/grade.js` so AI/stock
  footage gets a bespoke grade (grain, halation, lift/gamma/gain, vignette). Pick a LOOK and
  keep it subtle.
- **frames** — the "$10K 3D website": AI start/end keyframes → first/last-frame video →
  `scripts/frames.sh` → canvas scrubbed by scroll. Read `references/scroll-video-playbook.md`
  for the keyframe rules, prompts and blending.
- **scene** — live Three.js / R3F when 3D *is* the product story (configurable product,
  architecture, tech). Subject must be the business's thing, never the placeholder knot.
- **whole page** — when the owner asks for a "3D website", they usually mean 3D throughout,
  not a 3D hero. Use one fixed scene with a camera station per section
  (`references/3d-playbook.md` §6).

Generate assets with whatever is connected (Higgsfield / Kling / kie.ai / Nano Banana MCPs or
skills), or ask the user to drop files in. If nothing is available, build with a clearly
labelled placeholder and list exactly what asset to generate, with the prompt.

## 5. Build

Order: tokens (`styles.css :root`) → semantic HTML sections with real copy → layout at 390px
and 1440px → hero mode → motion last.

- Copy rules: `references/design-system.md` §8 (outcome + place + specifics, real CTA verbs,
  banned words).
- Required for a business site: one obvious CTA above the fold and again at the end, `tel:` /
  booking / form, hours + address + map link, real proof, title + description + OG image,
  LocalBusiness JSON-LD, favicon, sticky call/book bar on mobile when the action is a call.
- Motion: one signature moment + quiet 150–300 ms micro-feedback; ease-out, never bounce;
  `transform`/`opacity` only; reduced-motion shows end states.
- Components: search `references/resources.md` registries (21st.dev, React Bits, Aceternity,
  Motion Primitives…) before hand-writing complex effects, then restyle to the tokens. In a
  static site, rebuild React components in vanilla rather than adding React for one effect.
- Footer: build it to `references/design-system.md` §11 (brand block, link columns with
  platform logos, contact buttons, oversized wordmark, bottom row). Owners judge the whole site
  by it. The small builder credit is already in the starter; the client can ask to remove it.
- Buttons and scroll: follow `references/design-system.md` §12 (tactile 0.16 s buttons, cursor
  ring via the starter's `cursor.js`, no native scrollbar: the starter's `blockbar.js` replaces it).
- Before you call it done, reread `references/design-system.md` §10: the things owners still
  call slop after every rule passes.

## 6. Look at it — this is where good sites are made

Serve locally (`npx serve .` or the project's dev server), then:
1. `node scripts/shoot.mjs http://localhost:3000 ./shots` — phone / laptop / desktop
   screenshots along the scroll + console errors, overflow, LCP, weight. **Read the PNGs.**
   (Or use the browser pane / Playwright MCP if available.) Also run once with
   `--reduced-motion`.
2. `python3 scripts/slop_check.py .` — must end with 0 FAIL. Treat WARNs as questions.
   (`npx impeccable detect` is a good second opinion if installed.)
3. Critique honestly against the brief: hierarchy, type, colour, the signature moment, mobile,
   copy specificity. Fix in batches with clear intent ("lower sections feel generic — make
   them more expensive, not busier").
4. **Subtract one decorative element** before calling it done.

Expect 3–6 rounds; nobody one-shots this. Log what fixed what in `BUILD_NOTES.md`.

## 7. Ship + pitch

- Deploy: Vercel / Netlify / Cloudflare Pages / GitHub Pages. **Commit the frames folder**
  (the most common "the hero vanished in production" bug). Add `<meta name="robots"
  content="noindex">` to spec demos until the client buys.
- If it's a pitch, read `references/pitch-and-sell.md`: before/after video, outreach scripts,
  pricing anchors, the pitch-ready checklist, handover.

## Final report to the user

Keep it short and concrete:
- What was built (direction in one line, signature moment, hero mode) and where (paths, URL)
- How to run it (`npx serve .` or the dev command)
- QA results: slop_check FAIL/WARN counts, shoot.mjs LCP / errors per viewport, what you
  looked at and fixed
- **Ask the client** list: every `{{placeholder}}` and assumption
- Assets still to generate (with ready-to-use prompts), if any

## Companion skills (use them when installed, don't reinvent)

Load the matching skill at each stage when it is available. All of them ship together in the `webbuild` plugin of the harish-skills marketplace; if one is missing, carry on with this skill's own references.

| Stage | Skills to load | When |
|---|---|---|
| 1 Brief | `ui-ux-pro-max` | Pick industry-fit palettes, font pairings and UX rules before choosing tokens |
| 3 Direction | `impeccable`, `taste-skill`, `web-design-guidelines`, `theme-factory` | `impeccable` for layout/type/colour craft; `taste-skill` for company-grade landing pages (its asset library + finish gate); `theme-factory` for a quick coherent theme |
| 4 Hero, 3D | `threejs-*` (13), `react-three-fiber`, `threejs-webgl`, `spline-interactive`, `blender-web-pipeline`, `lightweight-3d-effects`, `web3d-integration-patterns` | Live scenes, product viewers, GLB pipeline, perf budgets |
| 4-5 Motion | `gsap-*` (8), `motion-design`, `emil-design-eng`, `animate`, `choreograph`, `apple-design`, `motion-framer`, `react-spring-physics`, `animejs`, `lottie-animations`, `rive-interactive`, `locomotive-scroll`, `scroll-reveal-libraries`, `barba-js` | Decide the motion (motion-design, emil-design-eng, choreograph), then implement (gsap-*, motion-framer, animejs) |
| 5 Components | `component-registries`, `react-bits`, `shadcn`, `animated-component-libraries`, `modern-web-design`, `echarts` | Search registries before hand-writing; restyle to tokens |
| 5 React/Next | `react-best-practices`, `react-view-transitions`, `copilotkit-agui` | Performance rules, page transitions, AI-agent UIs |
| 6 QA | `webapp-testing`, `review-animations`, `break-ui`, `impeccable` (detect) | Real-browser checks, motion review, worst-case data |
| 7 Ship | `website-security` | Always run its quick check before and after deploy |

Rules:
- Run a stage's skill before writing that stage's code; cite which skills you used in the final report.
- For a big build, split the work across parallel subagents (planner, builder, critic, security) when the user wants a team; the critic must review screenshots, not code alone.
- Free tools first: 21st code retrieval is limited to 2 a day on the free plan, so use the registries in `component-registries` and `react-bits` first.

## Reference map

| Read | When |
|---|---|
| `references/design-system.md` | Always, before choosing colour/type/layout/copy |
| `references/3d-playbook.md` | Choosing the hero; any Three.js/R3F; performance + a11y budget |
| `references/scroll-video-playbook.md` | Scroll-scrubbed "3D" hero from AI video |
| `references/reverse-engineer.md` | A reference site, a recording, or rebuilding a prospect's site |
| `references/rea/README.md` | Going deeper than teardown.mjs with REA's tools |
| `references/resources.md` | Component registries, effect tools, inspiration, companion skills |
| `references/pitch-and-sell.md` | Spec site for a prospect, pricing, outreach, handover |

| Script | Does |
|---|---|
| `scripts/teardown.mjs <url>` | Measure a reference site (stack, fonts, palette, media, shaders, screenshots) |
| `scripts/rea-teardown.sh <url>` | Deep teardown with REA's engine: page capture, bundle fingerprints, exported scripts |
| `scripts/frames.sh <video> <out>` | Video → WebP frame sequences (desktop + mobile) + manifest |
| `scripts/shoot.mjs <url> [out]` | Screenshots at 3 widths along the scroll + errors/LCP/overflow |
| `scripts/slop_check.py <dir>` | AI-slop + ship-readiness linter (0 FAIL to ship) |

Playwright for the `.mjs` scripts: `npm i -D playwright && npx playwright install chromium`.
