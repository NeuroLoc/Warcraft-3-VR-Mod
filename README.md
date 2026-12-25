# Warcraft 3 VR Mod

An unofficial project to bring native PC VR to the classic Warcraft III real-time strategy game. The project aims to make the complete single-player Reign of Chaos and The Frozen Throne campaigns playable in VR. The initial research target is Warcraft III Legacy TFT 1.29.2.

Current stage: technical research. Desktop tests verified that the original game renderer can produce independent eye views at resolutions up to 2782×2981 per eye, preserve normal game speed above the original frame-rate limit, and show a cropped 1600×900 mirror with the original HUD.

The launcher has VR and ordinary desktop modes. In current headset testing, the game renders the 3D backgrounds of both main menus and all campaign menus separately for each eye. The tester completed a pass through these screens without seeing the earlier flicker. Full campaign playthroughs are still being verified. [Changelog](CHANGELOG.md)

Wide-angle desktop tests produced both views of a scene with placed decorations and visual effects and verified that the preview received each pair with its rendering pose. Both eyes followed the test enemy’s fog-of-war visibility.

Earlier headset tests used a separate prototype. The player reported stereo depth, a world that stayed in place during head turns, and smaller dark edges after improvements to frame delivery. The experimental OpenXR viewer now receives full-resolution native stereo pairs on the graphics card in desktop tests. The first Quest 3 session confirmed native stereo delivery through Virtual Desktop. A follow-up desktop build passed wide-angle movement tests with level-ground alignment. In the follow-up Quest 3 session, every requested OpenXR cycle received a game layer. The tester reported a clear image, level ground, and no loss of the scene during head turns. Longer play and visibility across larger maps still need testing. Broader OpenXR compatibility and installation remain under evaluation. There is no downloadable build yet.

The first Human campaign mission can already be started in a headset from the menu to the map: cinematics on a wide panel with a "Skip" button, a loading screen where a trigger pull is enough, and then the stereoscopic map right away. Map graphics, the fog of war and map controls are still being improved.

In the menu, the player points at buttons with detailed VR controller models and a pointer ray. The game's Options screen has a "VR Options" section for the primary hand, the mod's language (English or Russian), the pointer colours and the look of the controllers: standard or styled after one of the four races.

IceCrown is a recurring desktop benchmark for long-distance visibility and performance. Desktop tests delivered complete native stereo pairs from the southern edge and central diagonal at the standard view distance, with a complete pair in every tested head pose. Long-distance coverage, sustained frame pacing and headset validation on IceCrown are still under evaluation.

A benchmark with two armies of 80 units delivered native stereo during active combat, covering every tested head pose. The battle has been tested on Quest 3: objects are visible across the whole field of view, floating numbers stay above the units, and the image no longer disappears when looking down. The frame rate in this scene is still too low for smooth motion, and fast head turns briefly show a black area at the edge.

Project maintainer: NeuroLoc.
