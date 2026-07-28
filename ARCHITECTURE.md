# Architecture plan

Status: design only, written 2026-07-28, nothing implemented yet. This is
meant to be updated as decisions get made, not treated as fixed - see the
top-level `Code/STATUS.md` for how this fits into the whole rover project.

## Why this repo exists

Every other FieldMarker repo assumes it already knows what path to drive
(`Navigation`) or how to judge a line once drawn
(`Quality-Vision-and-Marking-System`). Nothing yet lets a *user* define
"here's my field, here's what I want drawn on it" without editing YAML by
hand. This repo is that missing front end.

## Components

```
+------------------+       +----------------------+       +--------------------+
|  Field App        |  --> |  Field/Path service   |  <--> |  Rover (NUC)        |
|  (this repo)       |      |  (this repo, backend)  |      |  Navigation +       |
|  map draw, GPS      |      |  geo-referencing,       |      |  Quality-Vision      |
|  record, overlay     |      |  path storage           |      |                      |
+------------------+       +----------------------+       +--------------------+
        ^                                                          |
        |                    live status / "field marked"          |
        +---------------------------------------------------------+
```

- **Field App** - what the user directly interacts with: map view, drawing
  tool, "start recording" trigger, overlay display, artwork editor. Platform
  TBD (see "Open decisions").
- **Field/Path service** - turns a drawn line + a recorded GPS/SLAM track
  into one path in one coordinate frame the rover can drive. Could live
  inside the app (if it's a single web app talking straight to the NUC) or
  as a small separate backend - doesn't need its own repo either way, but
  needs designing before "draw a line" can become "rover drives a line".
- **Rover side** - already-planned integration points, not new repos:
  - `Navigation` needs a "drive this path" entry point (doesn't exist yet -
    it currently only does live SLAM + UWB anchor recording, no path
    following).
  - `Quality-Vision-and-Marking-System` checks the result as the rover
    drives it (already has `line_quality_node`, see that repo).
  - A defined home/rest position (within WiFi range) for the "come out and
    mark this field" command.

## The two field-definition flows

Both end up at the same place - one path, one coordinate frame - they just
start from different ends:

**A) Draw-first.** Map (satellite imagery) -> user draws lines with GPS
coordinates -> rover later drives close to those coordinates -> the actual
as-driven path (from SLAM/UWB) is recorded too and overlaid, since GPS
accuracy alone (a few meters) isn't precise enough to trust for the final
result.

**B) Record-first.** Rover drives/is walked around the field with recording
on -> that GPS + SLAM track becomes the base map -> user draws the *exact*
intended lines on top of that recording afterward, rather than on a blank
satellite image. Likely better when the field's exact boundary isn't known
in advance, or GPS-only drawing would be too imprecise to start from.

Either way, steps 3-6 in the README's numbered flow (record the real drive,
overlay, draw artwork, command the rover) are shared.

## Geo-referencing: GPS map <-> local SLAM/UWB map

This is the architecturally hardest part and isn't solved yet. Two
coordinate systems need to line up:

- **GPS/map coordinates** (lat/lon from Google Maps or similar) - accurate
  to a few meters outdoors, arbitrary global origin.
- **Local SLAM/UWB coordinates** (from `Navigation` - see its README for the
  UWB anchor + RTAB-Map setup) - accurate to centimeters, but its origin is
  wherever the rover happened to start, not tied to lat/lon at all.

Turning "the app drew a line at these GPS coordinates" into "the rover
drives to this point in its own local frame" needs at least 2 known
GPS<->local point pairs to compute the transform (translation + rotation +
scale). Candidates, cheapest first:

1. Use the 2 UWB anchors (already need their positions recorded per
   `Navigation`'s README) - additionally record each anchor's GPS
   coordinate once (phone GPS standing next to it is probably good enough),
   then compute the transform from those 2 pairs.
2. If 2 points prove too imprecise/noisy, add a 3rd for a least-squares fit
   instead of an exact 2-point solve.

This only needs solving once per field (assuming the anchors don't move),
so it doesn't need to be fast - it needs to be recorded once, and the app
needs to store which field it belongs to.

## Data model (sketch, not final)

- **Field**: an id/name, the 2 (or more) GPS<->local anchor point pairs
  (the geo-referencing above), the overlay of drawn + as-driven lines.
- **Path**: an ordered list of points in the rover's local frame - what
  actually gets sent to `Navigation`'s (not-yet-built) path-following entry
  point.
- **Recording**: a raw SLAM/UWB track from a "record" session, before it's
  cleaned up into a Path.

## Open decisions

These need a person to decide, not more research - flagged rather than
guessed at:

- **Platform**: web app (fastest to get something running, needs the NUC
  reachable over the same WiFi/LAN) vs. native mobile (matches "take the
  controller and walk to the field" better, more setup work: Android
  Studio, Google Maps SDK, app signing). Nothing here is built yet either
  way, so this is still fully open.
- **Transport to the rover**: REST API, MQTT, or `rosbridge_suite` (WebSocket
  bridge straight into ROS2 topics/services) are the realistic options.
  rosbridge is the least new infrastructure (reuses ROS2 topics directly)
  but ties the app tightly to being on the same network as the NUC.
- **Map/tile provider**: Google Maps needs an API key + (likely) billing
  setup; OpenStreetMap-based alternatives (Leaflet + OSM tiles) are free but
  lower-fidelity satellite imagery. Not evaluated yet.
- **Where the Field/Path service actually runs**: on the NUC itself (simplest,
  no extra hosting, but only reachable on the local network) vs. a small
  cloud backend (reachable from anywhere, but now there's a server to run
  and pay for, and a security question about who can command the rover
  remotely). Given the rover only needs to be commanded when someone's
  physically there with it, "on the NUC" is the more likely fit, but not
  decided.
