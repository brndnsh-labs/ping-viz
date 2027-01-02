# Round Trip (ping-viz)

- Gate: `npm run check` (typecheck, biome, vitest, build); CI and `bin/deploy` both run it.
- Headless WebGPU: `npm run verify` runs `check` plus `npm run smoke`, which uses `/usr/bin/google-chrome` (override with `CHROME`). Both CI and `bin/deploy` skip `smoke` because software WebGPU (SwiftShader) failed under Chrome 159 with timeouts and lost-device errors.
- No GPU on the dev box: `npm run shot -- <chapter>:<p>` renders via SwiftShader to `tmp/shots/`; real performance must be tested on hardware.
- WebGPU baseline only: raw WebGPU + WGSL (no engine, no optional features). Must run in Safari 26 (iPhone 17, M1 Pro / M5 Pro MacBook Pros) and Chrome.
- Storyboard contract: chapter ids, scenes, and card counts must match across `src/story/chapters.ts`, `content/*.html`, and `docs/storyboard.md` (`tests/story.test.ts` enforces this). Scenes key animation to card beats, so changing a chapter's card count requires updating its scene.
- Accuracy & data: every prose fact and scene label must be checkable (`docs/fact-check.md`); Anthropic infrastructure uses public facts only (visuals are illustrations). Packet bytes must come from `src/net/packet.ts`, never typed by hand.
- Prose follows `~/blog/voice.md` (plain, concrete, no hype, few em dashes, no triads); Brandon edits it before it ships.
- Deploy: `bin/deploy` ships to production (`https://ping-viz.brndn.zip`) and refuses a dirty tree. Run it only when asked; it expects the `brndn-zip` nginx server block and `homelab-maintenance` Caddy matcher in place.
