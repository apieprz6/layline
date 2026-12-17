# ADR 0048: Race Times Are Stored in UTC, and Each Recording Brings Its Own Zone

## Status

Accepted. Resolves LAY-210, on the map *iOS companion app* (LAY-196).

- **Amends ADR 0010.** The Race Window is no longer stored as naive wall-clock time.
- **Amends ADR 0045 §4.** The one Race Window is stored in UTC and *shown* in the Race's zone. It is
  no longer "stored in the sailor's local wall-clock time".
- **Amends ADR 0044 §3** only in wording. A window over a phone recording is still in phone receive
  time, because that time is UTC.

Every other ruling of those three stands.

## Context

ADR 0045 gave a Race one Race Window, compared against each Recording through a **Clock Relation**,
and left that relation undefined for anything but a qtVlm export. The two recorders keep time
differently:

- **A phone recording's timeline is UTC receive time** (ADR 0044 §3). The monotonic count beside it
  catches clock jumps. Each GPS fix and each router RAW line also carries its own timestamp.
- **A qtVlm export's `Date` column is naive local time from the laptop's own clock.** This is seen in
  the archive, not just inferred. All 13 files stamp local Chicago time: Wednesday races start
  recording at 17:45–18:20 against 19:00 starts. In `09-02-2026-beer-can.csv` the instrument feed is
  dead for 73 minutes and `Date` keeps advancing 30 s a row, so the stamp is not GPS time. The zone
  is a qtVlm user setting (manual p. 43), UTC being one choice. So the zone belongs to the laptop,
  not the file format, and nothing in the file says which zone was set. No archive file has a
  backwards step or a time jump. qtVlm's export has no GPS time column, so a qtVlm Recording cannot
  check its own clock.

ADR 0010 kept the window naive because "any conversion at storage time could silently move a
boundary". That still holds, for a conversion made with a *guessed* zone.

## Decision

**The Race Window is stored as UTC instants. Each Recording brings the rule that puts its own
timeline in UTC, and a Race carries the zone it is shown in.**

### 1. The window is stored in UTC

The sailor places each end of the window on a chart of a Recording, so what they pick is a moment
in that Recording. Storing it as a UTC instant records the moment they picked. Overnight passages,
races that cross zones (the Chicago–Mackinac ends in Eastern time) and DST changes are then
questions of display, not of storage. Every **Annotation**'s timestamp follows the same rule, for
the same reason: it is placed on the same chart and resolved onto the same rows.

### 2. Each Recording's Clock Relation puts its timeline in UTC

- **A phone Recording: the identity.** Its timeline is already UTC.
- **A qtVlm Recording: its Recording Zone.** The naive `Date` plus the zone gives UTC. The zone is
  applied only when read, and the export is never rewritten. It defaults to a lookup from the
  Recording's own GPS track at upload. If the laptop was set to another zone, the sailor fixes it by
  **Amendment**.

### 3. Each end of the window remembers what it was set against

Each end stores the Recording and the zone it was placed against. If a Recording Zone is later
amended, the track moves by the difference while the stored instant does not. The Amendment then
offers to move the window with the track, so the two never drift apart silently.

### 4. A Race has one Race Zone, used for display

A Race Zone is Testimony, changeable by Amendment. It is one zone for the whole race, because a
fleet keeps race time in the start's zone and two clocks on one race page would make a split
ambiguous. Its default comes from a lookup at the start position once a Recording with GPS is
attached. Every time Layline shows carries its zone label ("18:58 CDT"). The label also settles
DST: the hour repeated when clocks fall back appears as two choices (CDT and CST), and the hour
skipped when they spring forward cannot be picked.

### 5. With nothing to look up, the entering device's zone

A planned Race with no Recording, or a Recording with no GPS fix, defaults to the zone of the device
the admin is entering from. It is shown in the picker and changeable there. A later track lookup
replaces it only if nobody has set the zone by hand. **There is no home zone on the Boat.** It would
be one more setting to keep up, and a quiet rule, for a default the track gives better.

### 6. The phone's clock is measured, never corrected

The phone writes clock event lines into its Streams: a wall-clock jump against the monotonic count,
and a change of device zone. At decode time a **Clock Offset** Fact per phone Recording compares
receive time with each fix's GPS time, and with the router's RAW time. The RAW time has no date, so
it is unwrapped against the phone's date only for the comparison. The Clock Offset gives a median,
a spread and any steps. It is shown in the Recording's provenance, and nothing is ever re-timed by
it.

### 7. Between Recordings, only a coarse check

When a Race holds two Recordings with GPS, Layline converts both to UTC and compares where the boat
is in each at matching minutes. A gross mismatch, typically about an hour, is shown as a likely zone
error with the Amendment offered. Fine alignment, a cross-correlation of the two tracks, is **not**
part of this decision. qtVlm's 30 s rows cannot give better than a few seconds anyway, and frozen
feeds fake a match. If combining Recordings needs fine alignment, that is decided with LAY-211.

### 8. Nothing measured is ever applied

No Clock Offset, and no mismatch between Recordings, moves a window, re-times a row or overrides a
stated zone. A measured clock therefore never competes with a stated one: a disagreement is shown,
and the sailor resolves it by Amendment.

### 9. The archive is migrated once

Every qtVlm Recording already stored gets a Recording Zone from a lookup on its own track. All of
them sail Chicago waters, which matches the evidence above. Every window and Annotation timestamp
is converted to UTC with that zone, each end marked as set against its Recording, and every Race
gets the same zone as its Race Zone. None of the archive's races fall in the repeated hour, so no
conversion is ambiguous. The migration changes how times are stored, not what they say. A test
asserts that every race page shows the same times before and after.

This is a schema migration over Races the owner already entered by hand. It is not seeding (see
`CONTEXT.md`).

## Considered options

- **Keep the window naive and convert at compare time.** This is ADR 0010 extended, and it was the
  first recommendation. It keeps a typed "18:30" literally. It was rejected because the window is
  picked on a chart, not typed from memory, and naive storage leaves overnight passages that cross
  zones, and the DST hours, as permanent edge cases in every comparison.
- **Store both the naive window and a cached UTC copy.** Two stored truths that an Amendment must
  keep in step.
- **A home zone on the Boat as the default.** One more setting to keep up. It also gives the wrong
  answer for exactly the boat that travels.
- **The Race Zone looked up at every moment along the track.** Two clocks on one race page.
- **The viewer's device zone for display.** A crew member travelling sees different numbers from
  the rest of the crew.
- **Measuring the offset between Recordings by aligning their tracks, as a Fact.** Rejected for
  now. Its precision on 30 s rows is a few seconds, and its edge cases (straight legs, frozen feeds)
  are real work. The failure that actually happens, a wrong zone, is an hour and needs no alignment.

## Consequences

- The deliberately naive time arithmetic in `services/recordings/wall-clock.ts`,
  `services/recordings/qtvlm.ts`, `services/analysis/track-heatmap.ts`,
  `services/analysis/calibration-eras.ts` and `services/analysis/instrument-tuning-text.ts` moves
  to UTC through the Recording's Clock Relation. Its comments ("no timezone, because the recording
  never made one") become "the zone is the Recording's, stated and amendable".
- `races.window_start` / `window_finish` and every Annotation's `at` become `TIMESTAMPTZ`. Recordings
  gain a Recording Zone, Races a Race Zone, and each window end the Recording it was set against.
- Uploading a qtVlm export needs a coordinates-to-zone lookup on the server. It only suggests a
  zone, so a coarse dataset is acceptable near a zone border on the water.
- LAY-211 is unblocked. It inherits "fine alignment only if combining Recordings needs it".
