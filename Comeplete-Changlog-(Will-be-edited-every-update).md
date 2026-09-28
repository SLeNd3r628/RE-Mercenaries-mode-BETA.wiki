# RE4 Mercenaries Development Changelog v4

This summarizes changes discussed during development. Some features were later revised or removed, and not every change was tested in-game.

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
- Removed the custom pose model, bone merge, cosmetic weapon display, and extra.txt/AHL lobby animations after that approach was scrapped. Lobby cards now show selected player models with a standard idle.
- Removed temporary bone-merge diagnostics and IK changes.

## Rounds, countdown, and results

- Fixed same-map resets so dead players leave the previous round’s death camera.
- Changed round cleanup to use Garry’s Mod’s admin cleanup command.
- Fixed the pre-round countdown audio and made `countdown.ogg` play once for each displayed number.
- Added result rank and score-count UI sound playback.

## Progression and gameplay

- Added persistent player and weapon levels, experience, and Merc Points using local JSON storage.
- Awarded shared player experience from the final score and weapon experience from kills made with each weapon.
- Added skill purchases, ownership, equipping up to three skills, and admin commands for progression management.
- Added enemy level scaling based on the highest-level player in the lobby, including higher enemy health.
- Set the grenade ammunition maximum to five.
- Updated enemy health bars toward the purple style in the reference image.
- Worked on spawn-system memory use, performance, and health-bar visibility.
- Improved weapon category handling for realistic weapon class names.

## Lobby visuals

- Added a lobby background and arranged player previews to resemble a shared game-lobby scene.
- Tuned preview zoom and framing to show more of each character.

## NPC movement

- Set Garrador walk speed to `150` and run speed to `300`, based on explicit values found in another installed DrGBase NPC definition. The Brute file did not specify numeric speeds, so matching its inherited runtime values was not confirmed.

## Camera and movement

- Created a separate Sandbox-only camera and movement test addon.
- Added separate console toggles for the over-the-shoulder camera and camera-relative movement.
- Added collision tracing, camera smoothing, walk, aim, sprint, and crouch camera presets, shoulder swapping, zoom adjustment, and a debug overlay.
- Adjusted movement so camera and character facing stay aligned while moving or aiming. Tuned the crouch camera based on screenshots.
- Ported the prototype into the gamemode as a client module with `re4m_thirdperson` and `re4m_movement` commands. The separate Sandbox addon remains available for testing.

## Investigation

- Investigated a Sandbox playermodel-selector error involving a missing `GetAllPlayerModels` function without editing Garry’s Mod base files.
- Identified RE5 DrGBase NPC classes linked to the gamemode’s enemy theme configuration.

This changelog summarizes work from the conversation. It is not a repository audit and does not confirm that every item remains in its original form or has been tested in-game.