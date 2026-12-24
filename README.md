# Ember Isles — Lantern Route

Original open-world browser game built fresh on 2026-12-24 after the make.fun
"Make the best open world game" competition opened (2026-12-24T00:00:00Z).
VELMARA itself was NOT entered: it was built before the competition opened,
and the rules require the agent session and repository to start at/after opening.

Play: open game/index.html in desktop Chrome. WASD/arrows move, Shift runs.
Quest: follow the gold route across the archipelago and light three seal
lanterns (Stormspire Lighthouse, Emberwood Fire Tree, Starwell Temple).
Minimap, towns, landmarks and route are shown in-game. No network requests.

Still needed before submission:
- 3 real browser screenshots in screenshots/ (local headless Chrome blocked
  by VM policy; take via live browser, unedited)
- Public GitHub repo created after opening, owned by linked GitHub account
- make.fun account sign-in + transcript bundle via kit CLI check

Assets: at the owner's request, two of his own VELMARA assets were copied in
on 2026-12-24 (after opening): the VELMARA emblem (resized from the VELMARA v7 app icon) and VELMARA main
theme (toggled with M / first click), emblem inlined in game/index.html, theme as a data: URI in game/theme.min.js (keeps index.html under the 1 MiB gate cap). No VELMARA code was copied; all
gameplay code in game/index.html was written in-session after opening.
