# new-game-devlog
Public development updates for an upcoming game.

Follow this devlog for prototype milestones, playtest news, and patch notes.

## Dev Update #1: Street to Rooftop

The first prototype is built: one city block and one Starter Suit. Its power is a deployable launch pad that lets you jump from the street to a rooftop.

The launch, landing, and reset passed automated tests. Next up is a hands-on playtest to see how the movement and landing feel before we add more suits or expand the map.

## Dev Update #2: Meet Kavro and Suit Riot (v0.5)

Our game has a name: **Kavro**. The prototype now opens with the new logo and a mode picker.

**Suit Riot** is an offline, first-to-three duel against a bot in a power suit. Both sides use shields and launch pads, and there’s no shrinking zone. **Solo Showdown** is still separate, with two possible final zones so the rooftop isn’t always the safest spot.

Automated tests passed for scoring, rematches, bot launch-pad use, and switching modes. Online multiplayer isn’t in this build yet.

## Dev Update #3: Two Players, One Match (v0.6)

Kavro has a cleaner mode menu and a logo that uses the green K as the first letter. Solo Showdown and Suit Riot still work offline.

In our first private multiplayer test, two game clients joined the same duel. Both saw the same movement, launch pad, score, and rematch. The server decides hits and results so both players are playing the same match.

This was an automated private test, not a public multiplayer launch.

## Dev Update #4: A New Look for Relay District (v0.7)

Relay District now has lit storefronts, a marked rooftop route, and an elevated rail line. The Starter Suit has a shaped visor and layered armour, and Solo Showdown now tells you the goal up front: defeat the drone and stay inside the shrinking zone.

Offline gameplay checks and the private two-client regression passed. We also rendered the new build inside a Chromium iframe as a first step toward a browser release. This is a prototype milestone, not a public launch; browser multiplayer is still in development.

## Dev Update #5: Core Run (v0.8)

Core Run is a new solo time trial. Pick up a power core at the lower depot and get it to the rooftop receiver in 30 seconds. Take the stairs or use the Starter Suit’s launch pad to get there.

Automated tests passed for both routes, timeouts, retries, and launching Solo Showdown and Suit Riot. The build is in private testing; there’s no public release yet.

## Dev Update #6: Human-first matchmaking (v0.9)

Suit Riot and Core Run now have separate queues in the private prototype. They look for another player first, then start against a labeled bot if nobody joins. The bot adjusts between rounds or rematches, and a late arrival never replaces it mid-match. Solo Showdown stays solo.

Two automated game clients on the same machine verified a Suit Riot result, a Core Run delivery, and rematches. Queue isolation and bot fallback also passed. Human playtesting and browser matchmaking are still ahead; this is not a public online release.

## Dev Update #7: Two Free Suits (v0.10)

Suit Riot now gives you two suits from the start. **Starter** uses a launch pad to reach rooftops. **Dash** trades that vertical boost for a sideways burst to get behind cover. Both have the same health and damage, with visible ability cooldowns.

A short practice round teaches movement, aiming, firing, and each suit’s power. Hits and shield breaks now get their own visual and sound cues.

Automated checks passed for both practice routes and a private two-client match with one of each suit, including a rematch. This is a private prototype, not a public release.

## Dev Update #8: Tougher Riot Bots (v0.11)

Suit Riot’s practice-match opponent and private queue bot now track faster and reposition more often. In an automated test against the same stationary, exposed player, the offline bot finished in about 6 seconds instead of 13. Solid cover still blocked shots.

The controls now tell you what to do in plain language, like “Left-click to shoot.” Quick training still lets you learn either free suit without having to land every shot. Both training paths and a mixed-suit two-client match and rematch passed automated tests. This is a private build, not a public release.

## Dev Update #9: Longer Suit Riot Fights (v0.12)

Suit Riot fights now give players more time to react, dash, or get behind cover. In automated tests, landing every shot against an opponent with full shields and health took about 10.6 seconds from the first hit to elimination. Players and bots use the same damage and firing rate in Riot. Injured opponents still go down faster.

The mixed-suit private test went all five rounds, and both clients agreed on the 3–2 result and rematch. Solo Showdown and Core Run are unchanged. This is a private playtest build, not a public release.

## Dev Update #10: Teams and Free-for-All (v0.13)

Suit Riot now has two new ways to play in the private prototype. **Teams** is 5v5 with no friendly fire and one life per round. Win three rounds to take the match. **Free-for-All** is eight players with no teams and a shrinking arena. Be the last one standing. The original 1v1 Duel stays available.

The private queues look for players first, then fill empty seats with bots. Automated tests filled both rosters with connected clients, and both modes also worked with one connected client and bots. Human playtesting is still ahead. This is not a public multiplayer launch.

## Dev Update #11: Power Suits and the Hourly Shop (v0.14)

Starter and Dash stay free. In offline Suit Riot, completing matches now earns Suit Credits. The hourly shop has five visible offers: four Common suits and a featured slot that can roll any of six rarities. There’s no real-money purchase or paid refresh.

Higher tiers get stronger abilities, from longer sprints to stronger guards and a protected sideways shift. Automated checks covered all rarity boundaries, the five-offer rotation, earned powers and saving purchases after a restart. Progression is local to this private build; private online queues still use the two free suits.

## Dev Update #12: Unique Suit Powers and a Guaranteed Rare (v0.15)

Kavro’s earnable suits now have different abilities and armor shapes. Glacier has a crystal mantle and slows opponents; Echo has receiver dishes and deploys a decoy; Bastion’s tower armor retaliates after taking a hit.

The hourly shop shows three Common suits, one guaranteed Rare, and one Featured suit. The Featured odds are unchanged. Automated tests checked all twelve earnable powers, five distinct offers per rotation, and loading a v0.14 save. Earned suits are playable in offline Suit Riot in this private build.

## Dev Update #13: Browser Accounts and Suit Riot Duel (v0.17)

The private browser build now lets players create an account, sign in, and join Suit Riot Duel. In an automated Chromium test, two signed-in clients joined the same match and saw the same launch-pad action. Signed-out clients couldn't join.

Only the owner can turn on maintenance. The private test confirmed that it blocked new player joins while on and let players join again when off. The test dropped some game updates; a full browser match and itch.io compatibility haven't been verified yet. This isn't a public release.

## Dev Update #14: Five Modes in the Private Web Playtest (v0.18)

The private browser playtest is running on our server. Players now log in or sign up before entering any mode or using the hourly shop. Suit Credits and purchases are saved to your account, and the owner has a separate panel for grants and maintenance.

All five modes opened in automated browser tests, and two signed-in clients completed a Suit Riot Duel. Starter and Dash are still the playable suits; purchased suits are collection-only in this build.

The first hands-on playtest surfaced slow loading and rough performance. We’re working on both and giving the shop cards a cleaner layout. The game isn’t public yet, and we haven’t verified it in the itch.io embed.

## Dev Update #15: Faster Loading and a New Suit Shop (v0.19)

All five shop slots now roll for rarity every hour. There are no guaranteed slots or duplicate suits, and everyone sees the same lineup. In 100,000 simulated rotations, each hour had at least one Legendary 36.7% of the time and at least one Mythic 10.4% of the time. The shop also has clearer cards for each suit’s power and price.

In a small cloud Chromium benchmark, the first engine download dropped from 32 MB to 9.6 MB. The cold-start timing dropped from about 22 seconds to 11 seconds in that setup. Those numbers aren’t a Safari or itch.io benchmark.

v0.19 is running on the private playtest server, and its sign-in page opened over HTTPS in Safari. In-match lag is not fixed, and the itch.io embed and its server connection are still unverified.

## Dev Update #16: Chapter 1 Season 1 and Private Browser Beta

KAVRO's private itch.io beta is connected to our game server. We can now roll out server-hosted updates without replacing the itch.io upload. The game also checks for future updates and refreshes at the menu when it is safe to do so.

Chapter 1 Season 1 introduces a redesigned Play menu, a separate Suit Shop and a Locker Room with all 14 suit previews, rarity, powers, season of introduction and named saved sets. Starter and Dash remain free; the other suits are collection-only for now.

A full Suit Riot Duel against a bot was completed inside itch.io in Chrome. The rematch reset successfully and the account received the match reward. We're still testing multiplayer with real players and working on smoother controls, in-match performance and visual quality. The beta remains private.

## Dev Update #17: All Suit Riot Powers Are Playable

All 14 suits now have distinct playable powers and appearances in Suit Riot Duel, Teams and Free-for-All. Starter and Dash remain free; the other suits can be earned through the hourly shop. Solo Showdown and Core Run still use Starter.

The Locker Room now has a direct Equip button and developer-named collections alongside Chapter 1 Season 1. Your equipped suit is saved to your account and used when joining a Riot match. Changes to your Locker do not interrupt a match or reset its active cooldowns.

Controlled tests verified all 14 abilities and their cooldowns. Two test browser clients also saw the same equipped suits and overlapping powers. The update is deployed to the existing private beta; public testing has not started.

We've added input fixes, adjustable aim sensitivity and independent 3D graphics settings. Performance and visual polish are still in progress; we haven't established a sustained 40–60 FPS on hardware yet.

## Dev Update #18: Foundry Graphics Pass

The private beta now has more detailed illuminated building façades, rooftop murals, industrial cover, painted road reflections and refined suit finishes. Season labels now read Chapter 1, Season 1.

In matched software-rendered Chromium tests at the same render scale, draw calls fell from 178 to 128 and median frame time improved from 183 ms to 167 ms. However, the slowest frames took longer, so we are testing the new visuals on real hardware before claiming smoother gameplay.

All 14 Suit Riot powers passed controlled checks again, and browser tests covered login, equipping, aiming, shooting, jumping and navigation. The Foundry update is running in the existing private beta. The game is not yet available publicly.

## Dev Update #19: Visual Clarity and Graphics Settings

KAVRO now starts with an optimized graphics profile. Graphics quality, mouse sensitivity and optional FPS display are available in Settings instead of extra labels and graphics shortcuts during matches.

Aegis has refined armor, and building façades, cover and neon edges have received another visual pass. In repeated software-rendered Chromium tests, median frame time improved from 160.3 ms to 151.8 ms, and the 95th-percentile frame time improved from 234.5 ms to 195.4 ms. Individual runs varied; these aren't proof of sustained 40–60 FPS on players' hardware.

Browser tests covered Settings, saved preferences, pointer capture, Suit Riot Duel and Solo Showdown. All 14 Suit Riot powers passed automated regression checks. This update is deployed to the existing private beta, with real-device playtesting still ahead.

## Dev Update #20: Adaptive Graphics

Optimized graphics now adjust automatically to each device using actual rendered-frame timing. Five quality levels let the game gradually increase visual clarity when frame pacing is stable, and reduce detail when performance slows down for a sustained period. Stable settings are remembered on the device for up to seven days. Manual graphics choices remain available in Settings.

Automated fast and slow timing tests verified the quality changes and recovery behavior. A browser Duel also verified automatic quality reduction and saved Settings. Real-device testing is still needed to establish sustained frame rates and how quickly the game reaches its highest detail level.

The Adaptive update is deployed to the existing private browser beta. No gameplay or account changes were made. This is not a public release.
