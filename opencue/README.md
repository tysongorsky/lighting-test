# Neighbourhood Church - OpenCue Sunday Service Show

This folder contains a native OpenCue showfile starter for the Neighbourhood Church Sunday service.

## File

- `Neighbourhood_Sunday_Service.json` - OpenCue showfile with a manually triggered "Sunday Service" cuelist and ten named cues.

## Install

1. Close OpenCue.
2. Copy `Neighbourhood_Sunday_Service.json` into:
   `%LOCALAPPDATA%\OpenCue\showfiles\`
3. Start OpenCue and open the show from its showfile/file manager.
4. Save a working copy under a new name before programming.

## Important: fixture patch is intentionally empty

The showfile has the cue list and fade times, but it does not contain fixture definitions or programmed DMX values. That is deliberate: the exact ADJ UB9H 18-channel personality and the Tomshine moving-head channel map have not been verified. Guessing those mappings could send incorrect values to real fixtures.

Before using this for a service:
- Install the correct GDTF fixture profiles in OpenCue, or create verified fixture definitions.
- Patch the fixtures using the rig's confirmed DMX addresses.
- Program and store the actual looks in each cue.
- Test output with the fixtures safely positioned and with an operator present.

## Cue order

1. Pre-Service House
2. Welcome / Countdown
3. Worship 1 - Warm Build
4. Worship 2 - Full Worship
5. Worship 3 - Cool Atmosphere
6. Prayer / Ministry
7. Message - Speaker Wash
8. Response / Reflection
9. Closing / Announcements
10. Post-Service House

All cues use the manual `Go` trigger. Fade times are starting points and can be changed in OpenCue.

This is a valid OpenCue JSON showfile structure based on the project's bundled demo show format. It is a programming starter, not a finished, tested lighting show.
