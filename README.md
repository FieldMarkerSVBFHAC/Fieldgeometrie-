# Geometrie-Control-Software

(Formerly `Fieldgeometrie-` - renamed 2026-07-28, old URL still redirects.)

The user-facing app: define a field on a map, have the rover physically
drive/mark it, draw whatever's wanted on it. This repo is the app; the
rover-side execution of what it produces is `Navigation` (driving the path)
and `Quality-Vision-and-Marking-System` (checking the marked line).

**Status: architecture/plan only as of 2026-07-28 - no code yet.** See
[ARCHITECTURE.md](ARCHITECTURE.md) for the full design. Deliberately not
started as code this session - the platform choice (web vs. native mobile)
needs deciding first (see ARCHITECTURE.md "Open decisions").

## Final vision - the user flow

1. **Define the field.** Two ways to get there (see ARCHITECTURE.md for
   which one runs first):
   - *Draw-first:* open a Google-Maps-style view, pick the real-world
     location ("this is my field"), draw the intended lines on top of the
     satellite image.
   - *Record-first:* skip drawing on the map - start a GPS recording
     directly, drive/walk the rough outline once, then draw the *exact*
     lines on top of that recorded track afterward instead of on a blank
     map.
2. **Disconnect and walk to the field.** The phone/laptop's job here is
   done; the user carries the controller to the rover.
3. **Record the real drive.** Press a button on the Xbox controller to start
   recording, then physically drive the rover along the intended lines. This
   builds a second, locally-scanned map (SLAM + UWB, from `Navigation`) -
   independent of and more precise than the GPS/satellite-map guess from
   step 1.
4. **Overlay.** The app lays the GPS-drawn field and the locally-scanned
   drive on top of each other (see ARCHITECTURE.md "Geo-referencing" for how
   the two coordinate systems get aligned). This combined map is what the
   app shows every time it's opened afterward.
5. **Draw anything.** With the overlay in place, the user can draw arbitrary
   artwork/patterns on the field, not just the original lines.
6. **Command the rover.** E.g. "leave your rest area and mark this field" -
   the rover drives out from its home position (kept within WiFi range) and
   executes the drawing autonomously.

## TODO

- [ ] Decide platform (web app vs. native mobile) - see ARCHITECTURE.md.
- [ ] Decide the geo-referencing approach (how GPS-map coordinates and the
      local SLAM/UWB map get aligned to one frame) - this is the
      architecturally riskiest part, see ARCHITECTURE.md "Open decisions".
- [ ] Rover-side: a "come out and mark this field" command needs a defined
      home/rest position and a way to receive a path from this app -
      doesn't exist in `Navigation` yet.
- [ ] Nothing here talks to the rover yet - needs a transport (REST? MQTT?
      rosbridge over WebSocket?) once the platform is chosen.
- [ ] Map/satellite tile provider account + API key (Google Maps or an
      alternative) not yet set up.
