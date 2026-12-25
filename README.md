# PopMash Kernal Snake v1.6.0

**v1.6.0:** 🥇🥈🥉 **Leaderboard medals** (Gregory Dec 25, 2026) — 1st 🥇 + 👑 crown beside the name, 2nd 🥈, 3rd 🥉, everyone else 🏆.
**v1.5.9:** ▶ **Top Play button fixed** — the dead ▶ Play tab at the top (already selected, tapping did nothing) is replaced with a duplicate ▶ Play Kernal Snake button that starts the game, same as the lower one. 🎨 Customize Snake tab unchanged; exiting returns to the play panel. ❤️ Big heart count now also sits right under the board (above the size/controls) so it stays in view while playing, synced with the top pill incl. hurt pop. 🏆 After a win it now asks “Save your score to the leaderboard?” — Yes asks for a username (prefilled if saved), opts in and publishes the win; No thanks publishes nothing. Play again / Exit still work either way.
**v1.5.8:** 📧 Support & Suggest forms also send a backup copy to the PopMash backup folder.
**v1.5.7:** 🔊 **Narrator learns How to Play + Rules** — tapping Narrate on the welcome now speaks How to Play, Rules and Good to Know in full (not just the slide on screen); flipping slides no longer stops it, a stuck/silent utterance is skipped after ~8s so narration keeps going, and poor network voices fall back to the device default voice.

**v1.5.6:** 🩹 **Freeze fix** — the 🔊 Sound toggle repainted its label on every page change, which retriggered itself forever and could freeze the game blank on open. It now only touches the page when the label actually changes.

**v1.5.5:** 🔊 **Sound: ON/OFF master toggle** on the home screen — controls music + sound effects together (overrides the separate 🎵 Music / 🔊 Effects toggles, which keep their own settings), saved on this device, default ON at a comfortable volume (music/effects turned down — was loud). 🗣️ **Narrate fixed for Android phones** — tapping 🔊 Narrate in How to play / Welcome now speaks reliably (no cancel-before-speak, on-device voice preferred, shorter chunks, tap again to stop); Narrate speaks on tap even when master Sound is OFF.

**v1.5.4:** 🚀 Launch build — **removed the Extreme test unlock** (the 5-tap on the locked 🔥 EXTREME button and the `?test=extreme` / `?unlock=extreme` URL unlock from v1.4.7) for clean public launch; Extreme now unlocks only by beating Easy + Medium + Hard, as intended. Version bumped everywhere (footer/APP_VERSION/support/manifest/service-worker cache) and local-test wording removed. Launch URL: https://kernalsnake.pages.dev/ (GoatCounter /kernalsnake/). Launch assets are text SVG wrappers with embedded optimized images (logo.svg / icon.svg / og-card.svg, like Battleship) so the text-only GitHub snapshot push carries them; binary logo.webp/icon PNGs/og-card.png stay local only, and index/manifest/service worker reference the .svg files.

**v1.5.2:** 🐍 New green Kernal Snake logo installed (Gregory's pick) — home logo, app icons (192/512) and OG card, optimized WebP.
**v1.5.1:** 📐 Screen size slider now goes bigger than 100% — 55–150% (was 55–100%). Board stays centred and CSS caps its width at the viewport (100vw − 8px) so the edges never clip off-screen; on a phone that means it grows to edge-to-edge, on larger screens it reaches the full 150%. Same slider is also in the 🎨 Customize Snake tab, synced with the in-game one. Size + lock still saved; double-tap to unlock.
**v1.5.0:** ⚡ Efficiency pass — logo.png (412KB) → logo.webp (51KB, same look), canvas animation capped ~30fps (half the redraw/battery work, pulses still smooth).
**v1.4.9:** ❤️ Donate button at the bottom — popmashgames@gmail.com, with a thank-you message: it helps keep these games free and supports local families in the developer's area.
**v1.4.8:** 📐 Screen size slider under the board (55–100%, live resize, saved) with a 🔓 Lock size button — locked slider is disabled so it can't be bumped mid-game; double-tap to unlock (same as screen lock). Size + lock saved in prefs. Slider still works while screen lock is on.

**v1.4.7:** 🧪 Test Extreme — tap the locked 🔥 EXTREME button 5 times (or open with ?test=extreme) to unlock Extreme for that session only, so Gregory can test it without beating Easy+Medium+Hard first. No fake wins are saved; reloading locks it again unless E+M+H are really beaten. Removed in v1.5.4 for public launch (see top).

**v1.4.6:** 💬 Support & Feedback + 💡 Suggest a Game popups fixed — real buttons (not mail links), direct tap handling, centred form that always shows; Send auto-emails popmashgames@gmail.com with thank-you.

**v1.4.4:** 🔒 Double-tap to unlock screen lock — a single tap while locked only prompts “🔒 Tap again to unlock” (button + status), so it can't be unlocked by accident mid-game; second tap within 500ms unlocks. Locking is still one tap (and Start/Keep going still auto-lock). Welcome slide says so.

**v1.4.3:** ❓ How to Play trimmed — removed info already in the welcome slides, added “👋 Go over the welcome message again” button, and simplified the rest to short “More details” bullets.

**v1.4.2:** How to Play simplified — “🔒 Lock screen button for stable gameplay.” (welcome slide too).
**v1.4.1:** 🔓 Screen can move by default when resuming back to the game screen (Play/Resume/New game/Play again, and after pausing/game over/exit) so it can be scrolled into place; tapping ▶ Start (or ▶ Keep going) locks the screen automatically for play. Screen lock is no longer restored from saved prefs; manual 🔓/🔒 toggle still works any time.

**v1.4.0:** 👋 Welcome slides — Welcome, How to Play and Rules, with Skip.

**v1.3.9:** 🐍 BODY STYLE picker in the 🎨 Customize Snake tab — ✨ Sleek (smooth tapered all-one-piece body with a glossy highlight, new default), 🫧 Bubbles (alternating glossy translucent bubbles), 🐍 Classic segmented circles, 🐲 Scales, 🎀 Ribbon and 🧊 Blocks. Style combines with every body colour/pattern, live preview changes shape, choice saved in prefs; wrap jumps never streak the one-piece body across the board.

**v1.3.8:** 🌟 Star and 🍿 popcorn bag made much brighter in game — big white-gold halos, shining rays/twinkling sparkles, strong glow, larger and double-drawn so they pop on the dark board.

**v1.3.7:** 💬 Support & Feedback + 💡 Suggest a Game popups with fill-out fields; Send automatically emails popmashgames@gmail.com and shows a thank-you message (email/copy fallback if auto-send fails).

Raw corn wording (v1.3.7): hazards are full raw corn — wording updated in intro, help, status/game-over messages, logo alt text, README and social drafts.

Guide wording (v1.3.5): “Guide the snake” — the snake is not made of popcorn, so “popcorn snake” wording removed from intro/meta/manifest/social drafts (it still eats popcorn to win).

Simple win wording (v1.3.4): win copy kept simple — “🏆 Win by eating enough popcorn” in the intro/help, difficulty aria-labels, ready/GO status and win overlay (🏆 30/60/120 goals unchanged).

Screen lock toggle (v1.3.3): 🔓/🔒 Screen lock button in the game control bar (saved in prefs). ON = page can't move/pull-refresh from the game screen while swiping (touch-action/overscroll lock, no long-press selection), swipe anywhere on the game screen steers (buttons/joystick/arrows still work), and a Wake Lock keeps the screen awake where the browser allows (released on unlock/exit, re-requested when the tab returns). OFF = swipe on the board only, as before.

Popcorn ring + bag pop (v1.3.2): extra popped kernals from a star now look exactly like the regular popped kernal — green ring removed (star's green ring too, soft gold halo instead, +2 inside unchanged). Popcorn bag pops up nicely: smooth spring pop-in with expanding gold rings, sparkles, soft halo and shadow, gentle pulse after, drawn on a requestAnimationFrame loop while the game screen is up (off with reduced motion); bag also prefers spawning inside the board edge, a few cells from the head and not touching raw corn.

Customization tab (v1.3.1): body colour/pattern picker moved into its own labeled 🎨 Customize Snake tab beside ▶ Play, with BODY COLOUR / BODY PATTERN labels and Play with this snake. Customizable body + cartoon head (v1.3.0): picker — 8 body colours (green/gold/pink/cyan/violet/orange/red/blue) × 5 patterns (solid/stripes/rainbow/spots/gradient) with live preview, saved in prefs; cartoon head turns with direction (big eyes, pupils look ahead, blink, cheeks, smile, forked tongue flick, tuft).


Legend wording (v1.2.9): popcorn-bag legend now reads “unbreakable 10sec — eat raw corn” (no “then”) in both legends; aria-labels updated to match.

Unbreakable wording (v1.2.8): popcorn-bag power-up now says “unbreakable” instead of “indestructible” in intro, both legends (incl. aria-labels), help, HUD timer aria-label and status messages. Effect unchanged (10s, eat raw corn for 0/remove, walls wrap, pass through yourself).

Indestructible wording (v1.2.7): popcorn-bag power-up now says “indestructible” instead of “invincible” in intro, both legends (incl. aria-labels), help, HUD timer aria-label and status messages. Effect unchanged (10s, eat raw corn for 0/remove, walls wrap, pass through yourself).

Star is points, not a power-up (v1.2.6): 🌟 +2 · 2 extra sits with the points items (+1 popped kernal, −1 raw corn) in both legends; ⚡ Power-ups now only lists the 🍿 popcorn bag.

Back button in game (v1.2.6): prominent ⬅️ Back at top of game screen (plus Back to Main Screen below controls) returns to main screen, saving/pausing run for Resume.

Hearts middle, trophy underneath (v1.2.6): difficulty buttons stack name on top, hearts in the middle, then 🏆 30 / 🏆 60 / 🏆 120 underneath (trophy left of the winning number).

No grid in Medium/Hard (v1.2.2): checkerboard grid background shows on Easy only; Medium/Hard play on a plain board to make judging position harder. Help updated.
Snake for PopMash Games: snake eats popped kernals (+1, grow 1, speeds up; custom popped-kernal icon, no popcorn bag), 🌟 golden star bonus every 5 popcorns (only +2 points, grow 2, timed, always spawns 2 extra popped kernals). Difficulty 😌 Easy (❤️×5, slower, starts 3 raw corn) / 🐍 Medium (❤️×3, classic, starts 4) / 🚀 Hard (❤️×1, fast, starts 5); raw corn scales gradually with snake length (+1 every 6 length, never more than 7, new ones don't pop up in the snake's face, status announces each new one); eating 🌽 raw corn is −1 point and loses 1 heart (animated 💔 flash/shake/heart-pop, hazard pulses with red warning ring), last heart ends run; walls 🧱 Solid or 🌀 Wrap. Controls all at once: 🕹️ virtual joystick (drag popcorn knob, dead zone, haptic tick) ⇄ ✚ arrow pad toggle under the board (saved, joystick default), 👆 screen swipe on the board (fires mid-swipe, chains without lifting), ⌨️ WASD + arrow keys (ignored while typing); space/P/⏸️ pause, pause-on-tab-hide, exit-to-main-menu saves the run for Resume, best score on device. Music 🎵 Music: ON/OFF master switch + ⏭️ Switch track (🎵 Popcorn Pop / 🕹️ Arcade Groove / 🐍 Midnight Slither, wraps, never turns music off), sounds, install/share/support/suggest, GoatCounter /kernalsnake/ + ?src=, home-first, PopMash Home top+bottom (in-flow, not floating).
🏆 Community Leaderboard: username only, opt-in; winning the run (or scoring 100+) counts as a win, points = score.
Launch URL: https://kernalsnake.pages.dev/

Name updated Dec 24, 2026 at Gregory's direction: **PopMash Kernal Snake** (logo reads POPMASH / KERNAL SNAKE; Gregory's Kernal spelling). Speeds slowed Dec 24: Easy tick 230→115 ms, Medium 170→85 ms (Hard unchanged 98→48 ms). Logo: logo.png / icon.svg / og-card. Planned URL kernalsnake.pages.dev matches the name (og/share/analytics placeholders already use it).
📧 Support/suggest email updated to popmashgames@gmail.com (v1.0.6). 🕹️ Joystick/arrows toggle + chained swipe + WASD (v1.0.7).
🧾 Icon legend (v1.0.8): always-visible EAT 🍿 popcorn +10 / BONUS 🌟 star +2 points / HURT 🌽 raw corn −1 point · −1 ❤️ strip on home and in-game above the board, colour-coded green/gold/red with the red ring matching the hazard on the board.
▶️ Start button + 3-second countdown (v1.0.9): Play/Resume/New game/Play again land on the game screen (board + controls visible, snake still) with a big ▶ Start button; tapping it runs 3·2·1 (beeps, steer during the count to set first turn) before the snake moves. ⏸️/tab-hide during the count returns to Start; pause-resume in play is immediate.
🌟 Star extra popcorn (v1.1.0): eating the golden star semi-rarely (25%, about 1 in 4) spawns 2 extra 🍿 popcorn (green ring, +10/grow 1 each, no replacement, max 6 on board); legend/help/status say so.
🌟 +2 star + scaling hazards (v1.1.1): semi-rare +2 stars now show '+2' written inside the star (green ring) when they pop up, so the player knows before grabbing it; eating one spawns exactly 2 extra 🍿 (burst/status say +2). Bad 🌽 kernels start 3/4/5 by difficulty, +1 every 6 snake length, hard cap 7.
🏆 Win lengths (v1.1.2): reach goal length to win — 😌 Easy 30 · 🐍 Medium 60 · 🚀 Hard 120. Difficulty buttons/help/ready/GO copy state the goal, 🐍 HUD pill shows progress (length/goal), win overlay 🏆 You win! with score/length/hearts/best, leaderboard records the win.
🌟 Star points clarified (v1.1.3): the golden star is only +2 points (grow 2 unchanged); legend/help/status now say “star +2 points · +2 inside = 2 extra 🍿” so the +2 inside the star clearly means 2 extra popcorn, not extra star points.
🌽 Corn points (v1.1.4): eating 🌽 raw corn now subtracts 1 point as well as 1 heart; home/in-game legend, intro, help, burst and status all say −1 point · −1 ❤️.
🎚️ Difficulty buttons simplified (v1.1.6): Easy/Medium/Hard now show only the hearts and 🏆 with the win total beside it (❤️❤️❤️❤️❤️ · 🏆 30 / ❤️❤️❤️ · 🏆 60 / ❤️ · 🏆 120).
🌽 Popped-kernal scoring/icon (v1.1.7): popped kernals are +1 point (main and star extras; star stays +2, corn stays −1), legend/help/status/board-head/joystick use a custom popped-kernal icon with no popcorn bag anywhere on the page, leaderboard alternate-win threshold rescaled 100+ → 10+, and old saved-run/best scores are divided by 10 once.
🍿 Popcorn bag invincibility (v1.1.8): a popcorn bag pops up every 10 popped kernals; eating it makes the snake invincible for 10 seconds (HUD timer pill), during which raw 🌽 corn can be eaten for 0 points and removed with no heart loss and no respawn/refill until the timer ends (then hazards refill gradually, 1 per step); walls wrap and self-collision is passed through while invincible.

Legend (v1.1.9): ⚡ Power-ups label with symbol pills and a few words — 🌟 +2 sometimes 2 extra · 🍿 10s invincible — eat raw corn. Eat/hurt stay icon + score only.
⚡ Power-up wording (v1.2.0): the popcorn bag now leads with “eat to power up” in both legends, the intro, help and status messages — the invincible explanation comes after (“then invincible 10s — eat raw corn”).
🌟 Star always 2 extra (v1.2.1): every golden star is a +2 star and always spawns exactly 2 extra popped kernals; legend now reads “🌟 +2 · 2 extra” (no “sometimes”), help/status updated, old saved stars upgraded. Bag wording cleaned up in legends/intro/help/status (invincible wording kept; visual effect unchanged).


## v1.4.6 — Extreme + heads & crowns
- 🔥 **Extreme** difficulty unlocks only after beating Easy, Medium **and** Hard (wins saved on device; progress shown under Difficulty, win screen announces the unlock). Locked Extreme can't be selected or resumed.
- Extreme: ❤️ 1 heart, faster than Hard (82→38ms), 🏆 150 to win, no grid, stars pop up less often (every 10 popcorn, shorter time) and **no power-ups** (no popcorn bag / unbreakable; power-up legend hidden in Extreme).
- 🌽 Raw corn in Extreme starts at **5** and grows gradually (+1 every 10 length) to **14 max** (other modes stay max 7).
- 🎨 Customize Snake adds **SNAKE HEAD** (🐍 Classic / 🐲 Dragon / 🤖 Robot / 👽 Alien / 🐱 Cat / 🏴‍☠️ Pirate, drawn on canvas with direction-turning faces) and **CROWN** (none / 👑 Gold / 👑 Silver / 💎 Jeweled / 🍿 Popcorn / 🌸 Flower), saved in prefs with live preview.

**v1.5.3:** 🔊 Narrate button in How to Play / Rules (and the welcome slides) — tap to hear the rules read aloud, tap again to stop.
