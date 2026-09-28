# RE4 Mercenaries Development Changelog v4

This summarizes changes discussed during development. Some features were later revised or removed, and no changes was tested inside multiplayer in-game.

## Loadout and lobby

- Fixed player model thumbnails and preview rendering, including errors from calling a missing `PaintModel` method.
- Fixed the Ready button and lobby countdown. Players can start a local game without readying. The start button requires enough ready players and waits through a 10-second lobby countdown.
- Kept readied players on the Lobby tab during the countdown, moved the Lobby tab to the first position, and made the mode start when the countdown expires.
- Added a lobby player list showing player levels, weapon levels, equipped skills, and Merc Points.
- Added Skill Shop and Equipped Skills tabs, purchase and equip handling, and HUD displays for levels and equipped skills.
- Added ready-up and match-start UI sounds.
- Adjusted lobby player model preview zoom, camera height, and position.

## Player models and TFA-VOX

- Added player model customization and fixed selection issues involving models, skins, bodygroups, colors, and hands.
- Added TFA-VOX pack selection for player models.
- Fixed VOX assignment to use TFA-VOX’s `TFAVOX_Models` table, a gamemode network message, and local JSON storage for assignments across map sessions.
- Fixed selected models not applying immediately when the player was dead or in the lobby.

## Rounds, countdown, and results

- Fixed same-map resets so dead players leave the previous round’s death camera.
- Changed round cleanup to use Garry’s Mod’s admin cleanup command.
- Fixed the pre-round countdown audio and made `countdown.ogg` play once for each displayed number.
- Added result rank and score-count UI sound playback.

## New Progression and gameplay

- Added RE4/9 style parry system, Must be bound with `bind G re4m_parry` via console.
- Added persistent player and weapon levels, experience, and Merc Points using local JSON storage.
- Awarded shared player experience from the final score and weapon experience from kills made with each weapon.
- Added skill purchases, ownership, equipping up to three skills, and admin commands for progression management.
- Added enemy level scaling based on the highest-level player in the lobby, including higher enemy health.
- Set the grenade ammunition maximum to five.
- Updated enemy health bars to look and feel like the ones featured in RE Revelations 2's Raid mode.
- Worked on spawn-system memory use, performance, and health-bar visibility.
- Improved weapon category handling for realistic weapon class names.

## Lobby visuals

- Added a new lobby system and lobby background and arranged player previews to resemble a shared game-lobby scene. Has not been tested in multiplayer yet.

## Camera and movement

- Created a new thirdperson camera and movement system based on a mix of RE6 and RE REV2.
- Added separate console toggles for the over-the-shoulder camera and camera-relative movement.
- Added collision tracing, camera smoothing, walk, aim, sprint, and crouch camera presets, shoulder swapping and zoom adjustment.
- Ported the prototype into the gamemode as a client module with `re4m_thirdperson` and `re4m_movement` commands.

This summary of changes does not confirm that every item remains in its original form but has been added and changed throughout the pre-update release.