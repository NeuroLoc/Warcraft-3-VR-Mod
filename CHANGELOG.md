# Changelog

## Unreleased

<!-- change-id: WC3VR-BASE-001 -->
- Identified Warcraft III Legacy TFT 1.29.2 as the initial target and began assessing the client for native VR. The project is at the research stage.

<!-- change-id: WC3VR-BASE-002 -->
- Prepared repeatable checks for the classic game's renderer and OpenXR availability. The OpenXR probe initialized the local runtime in both 32-bit and 64-bit modes. In-game rendering and headset output are still being verified.

<!-- change-id: WC3VR-BASE-003 -->
- Confirmed that the installed Warcraft III Legacy TFT 1.29.2 client presents frames through Direct3D 9 on the tested configuration. Camera changes and headset output are still pending validation.

<!-- change-id: WC3VR-BASE-004 -->
- Verified on Warcraft III Legacy TFT 1.29.2 that the original game camera responds to scripted changes and restores its starting view. A separate diagnostic also opened and closed a headset session. Warcraft III gameplay in the headset is still pending.

<!-- change-id: WC3VR-BASE-005 -->
- Verified on a test map that the world view can be shifted briefly on demand and return to its initial view. This is a desktop research milestone.

<!-- change-id: WC3VR-BASE-006 -->
- Displayed a running Warcraft III test map in both eyes in the first headset test. The view covers a limited field, and motion tracking and depth perception remain under evaluation.

<!-- change-id: WC3VR-BASE-007 -->
- In a follow-up headset test, the player reported visible stereo depth and a world that appeared stable while turning their head. The test also revealed intermittent black flashes, limited clarity, and a steep default VR camera angle. Translational head tracking, comfort, and fixes for the reported issues still need headset validation.

<!-- change-id: WC3VR-BASE-008 -->
- In the next headset test, the player preferred a level-ground view. The map looked horizontal relative to the room and stayed in place during free head turns. The regular black flicker did not return in that test. Brief flashes during fast turns, low image clarity, and the rate of fresh game frames are still being investigated.

<!-- change-id: WC3VR-BASE-009 -->
- In a longer headset test on the same map, the diagnostic build delivered more fresh stereo pairs and shortened the gaps between scene updates. The player reported smaller dark edges during motion. The edges can still appear, and overall VR performance remains under investigation.
