# Power Clash

A 2.5D platform fighter for up to four players, playable in the browser. The new version has 21 fighters, 17 arenas, a tournament mode and a training room.

## Play

- **New version, in a computer browser:** https://dbenaro-hash.github.io/power-clash/play/ (about 80 MB the first time; needs a keyboard or gamepad)
- **New version, for Windows:** [download the latest release](https://github.com/dbenaro-hash/power-clash/releases/latest)
- **Touch version, for phones:** https://dbenaro-hash.github.io/power-clash/

The new browser and Windows versions can join each other's online rooms with a 6-character code. They can't join rooms from the touch version. The sections below describe the touch version.

## Online play

Tap **Play online** on the title screen. One player hosts a room and shares the 5-letter code (or the invite link); friends join with it, up to 4 players. The host's browser runs the match. Connecting uses the free public PeerJS server, then the browsers talk directly over WebRTC. Some school or work networks block that.

## Controls

Keyboard, touch and game controllers all work. Open **Moves & controls** on the title screen for the full list of moves.

## Credits

### Music in the new version

The title, arena, winning and losing music was made with AI. It uses instrument sounds from [Sonatina Symphonic Orchestra](https://github.com/peastman/sso) by Mattias Westlund, continued by Peter Eastman, under the [Creative Commons Sampling Plus 1.0](https://creativecommons.org/licenses/sampling+/1.0/) licence.

The other four tracks are CC0 (public domain), from OpenGameArt:

- Life Turns to History by The Oracle (Kai's transformation)
- Devoted Guard by vitalezzz (Ren's transformation)
- Epic Endgame Cinematic by cynicmusic (Vex's transformation)
- JRPG Epic Rock Battle Theme #1 by HydroGene (final two players)

### Music in the touch version

All CC0 (public domain), from OpenGameArt:

- It Takes A Hero by Zane Little Music
- The Arplands by LordZintick
- Space City and Heavy Battle 2 by MintoDog
- 8-bit Epic Space Shooter Music and JRPG Epic Rock Battle Theme #1 by HydroGene
- Beyond the Frozen Veil by Synth-thetic
- Lasso Lady by congusbongus
- Frenzied Swimming by Some Weirdo
- Victory Fanfare Short and Epic Endgame Cinematic by cynicmusic
- Life Turns to History by The Oracle
- Devoted Guard and Curse of the Moon by vitalezzz
- Ending Scene by nene

### Everything else

The announcer in the new version was made with [ElevenLabs](https://elevenlabs.io), using an AI voice called Atlas. The announcer lines in the touch version come from Kenney's "Voiceover Pack: Fighter" (CC0). The arena background sounds and footsteps in the new version were made for this game.

The new version is made with Unity and uses the fonts Anton and Roboto. Their licences are in `play/TemplateData`.

In the touch version, 3D rendering is done with [three.js](https://threejs.org) (MIT license).
