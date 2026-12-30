# Aurora House Curling · 极光冰壶

[![make.fun bounty](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/wangfeilong481-prog/aurora-house-curling/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/wangfeilong481-prog/aurora-house-curling/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125)

An original, offline, single-file curling game: you (cyan) vs an AI opponent
(coral) under an aurora sky. Built for the make.fun free-entry bounty
[“Make the best curling game”](https://make.fun/bounty/best-curling-game-20261228-2125).

## Run it / 运行

Open `game/index.html` in any modern desktop browser. No build step, no
server, no network requests, no external fonts or assets — everything
(CSS, JavaScript, artwork, sound) is generated inside the one file.

For screenshot/demo states, append a query parameter:

- `game/index.html?demo=1` — mid-end scene: both colours in and around the
  house, visible brush trails, sweepers, End 3, hammer and score shown.
- `game/index.html?demo=2` — aiming view with guards, curl and draw-weight
  power.
- `game/index.html?demo=3` — end settlement: “YOU SCORE 3” with numbered
  gold-ringed scoring stones and the closest stone labelled.
- `game/index.html?demo=4` — house close-up settlement view.

Demo states are rendered by the game itself; they are not images.

## How to play / 玩法

- A match is **4 ends**. Each end has **8 stones** (4 per side), thrown
  alternately. The **hammer** (last stone) starts with you, then passes to
  the team that did *not* score; a blank end keeps the hammer.
- After all stones, the team with the stone closest to the button scores
  one point for each of its stones closer than the opponent's best stone.
  Stones touching the house count. The shot rock is ringed in gold.
- Stones that stop before the hog line, cross the back line, or leave the
  sides are removed. Stone-on-stone collisions are elastic, so takeouts
  and raises work.

## Controls / 操作

| Action | Mouse / touch | Keyboard |
| --- | --- | --- |
| Aim 瞄准 | Move mouse | `↑` / `↓` |
| Curl 旋壶 | Curl buttons | `←` / `→` |
| Throw 投壶 | Hold, then release | Hold, then release `Space` |
| Sweep 刷冰 | Fast mouse moves, or hold mouse | Hold `Space` while sliding |
| Pause / Help / Mute / Restart | Buttons | `P` / `H` / `M` / `R` |

The dotted line previews the curling path; the gold ring marks where the
stone should stop at the current power. Charging starts from low power each throw;
the boxed zone on the power bar is draw weight to the button
(release at roughly 40–46% power). Sweeping while a stone slides reduces
friction and straightens its curl, and leaves a visible brush trail.

The AI draws to the button, plays guards when it is sitting shot, and
attempts takeouts when you hold the shot rock.

## Originality / 原创说明

All code, artwork, names and sounds in this entry are original and were
written for this bounty. The aurora, ice, stones and sweepers are drawn
procedurally on a canvas; sound effects are synthesised with WebAudio.
No third-party assets, libraries, fonts or network resources are used.

## Layout

- `game/index.html` — the complete game (single self-contained file).
- `main.ts` — the official make.fun starter entry point: copies `game/`
  and `screenshots/` to the output directory and writes `dossier.json`
  with `buildDossier` from `vendor/makefun-game.ts`.
- `LICENSE` — MIT.

## Known limitations

- `vendor/makefun-game.ts` is copied verbatim from the official
  make.fun kit for this bounty (sha256
  `dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129`).
- `screenshots/01-aim.png, 02-sweep.png, 03-score.png, 04-house-closeup.png` are renders of the game's own
  canvas draw calls (recorded headlessly and rasterised locally) for
  review; final submission screenshots should still be captured from a
  real desktop browser, and AI session transcripts bundled, at
  submission time.

## Playtest tuning (2026-12-29)

Automated headless playtests (scripted players vs the built-in AI, full
4-end matches): a strategic player (draw/guard/takeout choices, curl
compensation, selective sweeping) won 26, drew 11 and lost 23 of 60
matches (avg score 2.72–2.50); a novice player (larger aim/power error,
indiscriminate sweeping) won 6, drew 5 and lost 19 of 30 (avg score
2.30–3.43), so the AI is beatable with strategy but favoured against
beginners. No match stalled; a simulated match takes about two minutes
plus aiming time. Tuning from these tests: sweeping friction softened
(80 → 102) so holding sweep no longer sends most novice stones out,
charging starts from low power, the draw-weight zone was recalibrated
to the button, stones touching the house count, AI aim/end banners were
shortened, restart now clears pause/help overlays, and the top banner no
longer covers the score panel.

## Revision pass (2026-12-29 night, external screenshot review)

Two external AIs reviewed screenshots only (no source shared) and scored
the game about 7/10: rules information was complete, but presentation
needed work. This pass addresses their consensus without changing rules
or difficulty balance:

- One current-end label only (`END 3 / 4 · YOU TO THROW` / `SCORED ✓`);
  banners no longer repeat the end number.
- Remaining stones are labelled `YOU x/4` / `AI x/4` with pips, and the
  current thrower's row is highlighted with a gold outline and `▶`.
- Settlement now gold-rings and numbers (1, 2, 3…) every scoring stone,
  dims non-scoring stones, and labels the closest stone
  `★ CLOSEST TO BUTTON` (in play: `SHOT ROCK`).
- Stones gained a side wall/thickness, team-coloured rim light, stronger
  shadow and handle end-caps for small-size readability.
- The house has deeper ring colours, a gold outer ring, a halo and a
  labelled pill, so it stays the focal point on pale ice.
- Sweep trails are layered: polished sheen, bright swept lane, scratch
  lines and ice sparkle.
- Aim preview has a dark underlay for contrast and still disappears once
  the stone is thrown; the power gauge is segmented with a green
  `▼ DRAW` zone and a percentage, and curl shows `↩/↪` plus
  "curls left/right".

Demo states: `?demo=1` last-shot panorama with sweepers and trails,
`?demo=2` aiming/draw view, `?demo=3` settlement with numbered scoring
stones, `?demo=4` house close-up settlement. Screenshots under
`screenshots/` are 1280×720 renders of the game's own canvas draw calls
(rasterised locally; fonts/gradients/dashes differ from a browser).
Final submission screenshots must still be captured in a real desktop
browser.
