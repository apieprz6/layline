# Layline Weather Data Context

Layline fetches real-time weather data from multiple sources to give sailors actionable wind information for racing on Lake Michigan — any race, any day. It presents current conditions by default; a **Target Time** is optional.

## Language

### Data Sources

**Buoy**:
A physical weather monitoring station on Lake Michigan that provides real-time wind, wave, and environmental measurements.
_Avoid_: Weather station, sensor, source (too generic)

**Data Source**:
Any provider of weather information (buoys, weather models). Encompasses both real-time observations (buoys) and forecast predictions (weather models).
_Avoid_: API, service, endpoint

**CHII2 (Harrison Dever Crib)**:
Primary buoy located at Harrison Dever water crib, 85 feet above water surface. Always operational, measures wind at elevation (readings typically 20-30% higher than surface wind).

**Purdue Buoy (45198)**:
Secondary buoy with surface-level measurements. Seasonal (May-October). Best on-water wind speed when operational.

**Station Capability**:
Whether a station's sensors can report a quantity at all, independent of whether this moment has a reading. CHII2 measures gust but structurally never measures waves — it is a water-intake crib, not a wave buoy — while Purdue Buoy measures both. Lets the UI tell "doesn't measure this" (no card at all) from "measures this, no current reading" (card shown, footnote only). Held per station, not per reading.
_Avoid_: Sensor support, feature flag (this is a fact about the station, not a toggle)

**Wave Reading**:
A buoy's own measured wave height, period, and direction — nullable per reading like any other instrument figure, never fabricated when absent. Distinct from **Sea State**, which is a sailor's hand-typed Testimony about the boat's own conditions: the two are different domains (buoy measurement vs. boat-side human annotation) and must never be joined as if they were the same vocabulary.
_Avoid_: Sea State, wave state (reserved for the Race Archive's sailor-reported annotation)

### Weather Models

**Weather Model**:
A numerical weather prediction (NWP) system that generates forecasts by simulating atmospheric physics. Layline integrates GFS (NOAA's global model), HRRR (NOAA's high-resolution regional), and ECMWF (European global model). Future: NAM (NOAA North American), HRDPS (Canadian high-resolution).
_Avoid_: Forecast model, prediction model (use Weather Model)

**GFS (Global Forecast System)**:
NOAA's global weather model with 384-hour (16-day) forecast horizon. Updates every 6 hours (00z, 06z, 12z, 18z UTC). Good for overall synoptic patterns and long-range planning.
_Context_: "GFS shows light air building to 12 knots by Saturday evening"

**HRRR (High-Resolution Rapid Refresh)**:
NOAA's regional model covering North America with 48-hour forecast horizon. Updates hourly. Best for short-term Lake Michigan forecasts due to high temporal and spatial resolution.
_Context_: "HRRR predicts a shift from SW to W around sunset"

**ECMWF (European Centre for Medium-Range Weather Forecasts)**:
European global model with 240-hour (10-day) forecast horizon. Updates every 12 hours (00z, 12z UTC). Generally considered most accurate global model for medium-range forecasts.
_Context_: "ECMWF agrees with GFS on the approaching front Thursday"

**Forecast Horizon**:
The maximum time period ahead that a weather model predicts. Measured in hours (e.g., HRRR: 48h, GFS: 384h, ECMWF: 240h). Forecast accuracy typically decreases with distance from model run time.
_Avoid_: Prediction range, forecast length

**Forecast Location**:
Geographic coordinates (latitude, longitude) for which weather forecasts are requested. Layline's primary location is COLYC Race Circle (41.8528333°N, -87.55683333°W), approximately 2.5 nautical miles offshore from Navy Pier.
_Avoid_: Forecast point (that's a specific timestamp), location (too generic)

**Forecast Point**:
A single timestamped prediction from a weather model containing wind speed, direction, gusts, and optionally temperature/pressure. Weather models generate arrays of forecast points (e.g., hourly predictions for next 48 hours).
_Avoid_: Data point, prediction point

**Weather Model Result**:
The complete response from fetching a weather model forecast: model ID, location, array of forecast points, model run time, fetch time, data source status. Parallel to BuoyDataResult but for forecasts instead of observations.

**Model Run Time**:
The UTC time when a weather model execution began (e.g., "00z run" means model started at midnight UTC). Different models have different run schedules: HRRR runs hourly, GFS runs every 6 hours (00z/06z/12z/18z), ECMWF runs every 12 hours (00z/12z).
_Avoid_: Generation time, model time

### Time & Occasion

**Target Time**:
An optional future moment a sailor anchors the forecast to — a start time, a scheduled race, or any time of interest. When no Target Time is set, Layline presents current conditions. A Target Time is chosen by the sailor; Layline does not assume one.
_Avoid_: Race time (implies a fixed recurring schedule), forecast time (that's any Forecast Point's timestamp), start time (too narrow — a Target Time need not be a race start)

**Current Conditions**:
The present state of the wind as reported by Buoys, with no Target Time applied. The default view. Distinct from a forecast, which is always a prediction for some other moment.
_Avoid_: Live conditions (reserved for the Live Fetch concept), real-time

### Data Status

**Online**:
Data source successfully fetched within the last 15 minutes (aligned with NDBC's 10-minute update frequency). Trustworthy for racing decisions.

**Recent**:
Data source fetch failed, but cached data is 15-30 minutes old. Still usable for racing decisions with caution.

**Stale**:
Cached data is 30-120 minutes old. Questionable reliability, use with caution.

**Offline**:
Cached data is >120 minutes old, or data source never successfully fetched. Not actionable.

**Error**:
Fetch failed with no cached data available. Data source unavailable.

### Data Fetching

**Live Fetch**:
Fresh API call bypassing cache. Used on dedicated live data pages with auto-refresh.
_Avoid_: Real-time, uncached

**Cached Fetch**:
Returns cached data if within TTL (10 minutes for history data, aligned with NDBC's update frequency). Used on dashboard for performance.
_Avoid_: Standard fetch, normal fetch

**Cache Adapter**:
Abstraction layer for weather model caching strategies. Implementations include InMemoryWeatherCache (default), with support for future Redis/Vercel KV backends. Allows cache strategy swapping without changing fetch logic.
_Context_: "The cache adapter can be swapped to Redis for multi-instance deployments"

**Staleness**:
Time elapsed since data was successfully fetched. Used to determine data source status and display freshness to users.

### Wind Analysis

**Veering**:
Wind direction shifting clockwise (e.g., SW → W → NW). Indicated by positive direction delta over time.
_Avoid_: Clocking

**Backing**:
Wind direction shifting counter-clockwise (e.g., W → SW → S). Indicated by negative direction delta over time.
_Avoid_: Anti-clocking

**Oscillation Range**:
The spread of wind direction changes over a time period (e.g., ±5° last hour). Indicates direction stability.
_Avoid_: Direction variance, shifting range

**Gust Factor**:
Percentage difference between gust and average wind speed ((gust - avg) / avg × 100). Indicates puffiness.
- >30%: Puffy conditions
- 15-30%: Moderate
- <15%: Smooth

**Speed Trend**:
Rate of wind speed change over time (e.g., "building +2 kts/h" or "easing"). Calculated by comparing recent average (last 20 min) to longer average (last 2 hours).
_Avoid_: Acceleration, wind change

**Variability (σ)**:
Standard deviation of wind speed over a time period. Measures consistency.
_Avoid_: Stability, consistency

### Boat Setup

**Boat Setup**:
The versioned record of how the boat is configured, in five artifacts: its **Polar**, **Crossover Chart**, **Rig Tune**, **Instrument Calibration**, and **Device Inventory**. Each is versioned independently; a **Race** is measured against the versions that were current when it was sailed.
_Avoid_: Versioned artifact, config, boat config, settings (a Boat Setup artifact is a measured or measured-out record, not a preference)

**Version**:
An immutable snapshot of one **Boat Setup** artifact. A new Version is minted whenever the artifact changes — by upload (Polar, Crossover Chart) or by entry (Rig Tune, Instrument Calibration). Earlier Versions are never overwritten, because Races already point at them. Two exceptions, both for a recording mistake rather than a change to the boat: an **Instrument Calibration** Version's numbers may be corrected in place, because they are transcribed off a display and a mistyped figure would otherwise stand forever as what the boat ran; and a **Rig Tune** Version may be corrected in place — a band left out, a figure mistyped, the wrong date — because every Race sailed under it would otherwise keep reporting against a table that was never the boat's (ADR 0031). A rig that actually changed is still a new Version.
_Avoid_: Revision, edit, update

**Polar**:
The table of the boat's target boat speed by true wind angle and true wind speed. The boat's own performance reference, measured or certificate-derived — nothing to do with wind observations.
_Avoid_: Polar chart (that's the **Wind Rose**; the picture of the boat's sailing against its Polar is the **Polar Plot**), speed chart, VMG table (a Polar holds boat speed, not VMG)

**Target Speed**:
The boat speed the **Polar** says is achievable at a given true wind angle and true wind speed. Always computed by Layline from the stored **Polar** — never read from a **Recording**, even though recordings carry a target-speed column of their own — by bilinearly interpolating between the Polar's own axis values rather than snapping to the nearest one. Interpolation brackets the query with the four grid cells around it; trust is per-cell, not per-row (`polarSyntheticRows.ts`), and if any one of those four corners is filler the result is **Filler-Anchored** rather than withheld. A query past either axis's defined range still has no Target Speed, reported missing rather than extrapolated. So does a query whose bracket touches a cell the file left *empty* (`no-data`): filler is a weak comparison point and is shown with a flag, while a zero is no comparison point at all, and a line drawn through one invents a target far below anything the boat was measured at. This boat's certificate has no such cell; a qtVlm library polar's untabulated columns are full of them. See ADR 0028 and ADR 0036.
_Avoid_: Polar speed, POL (that's a column in a Recording, not this concept), hull speed, Target Time (an unrelated weather concept), a nearest-column or extrapolated figure (the Polar is a continuous reference with a bounded domain, not a step function with infinite reach), treating a Filler-Anchored result as missing (it is computed and shown, just flagged), treating a bracket through an empty cell as merely Filler-Anchored (it is missing)

**Filler-Anchored**:
What a **Target Speed** or **Target VMG** is when at least one grid cell its interpolation or search touched is the Polar's own manufactured filler rather than a measurement. Travels as a flag on the computed figure, never as a reason to withhold it — a sailed row is real regardless of how weak its comparison point is. One fabricated corner flags the whole bracket; a mostly-real bracket is not a safer unflagged one. See ADR 0036.
_Avoid_: Suppressed, unscoreable, no data (the figure exists and is shown — only its reliability is in question), untrustworthy (states a conclusion the flag leaves to the reader)

**Polar Efficiency**:
Actual boat speed — **SOG**, not **STW** — as a fraction of **Target Speed** at the angle the boat is actually sailing. Answers "is the boat going as fast as it can at this angle" — and nothing else: a Polar Efficiency of 100% says nothing about whether the angle was the right one to steer. Distinct from **VMG Efficiency**, which judges the angle too.
_Avoid_: Percent of polar, percent of target, polar percent, boat speed percentage, `STW` as the numerator (see ADR 0027)

**VMG (Velocity Made Good)**:
The component of boat speed in the direction that matters — upwind, the speed made directly to windward: **SOG** × cos(true wind angle), for the same reason **Polar Efficiency** reads **SOG** rather than **STW** (ADR 0027). Always derived, never measured by an instrument.
_Avoid_: Speed to mark, progress, effective speed

**Target VMG**:
An *estimate* of the best **VMG** the **Polar** can produce at a given true wind speed — the max of boatspeed × cos(TWA) over the Polar's own real (non-filler) cells at that wind speed. Where a leg has no real cell at all at that wind speed — a qtVlm library polar ramping from TWA 0 — the figure is computed off the filler and flagged **Filler-Anchored** rather than withheld, because compute-never-suppress outranks the restricted search; on this boat's certificate, measured from TWA 52 up in every column, the restricted search always answers. A property of the Polar, the wind speed, and which leg the boat is on — upwind and downwind are separate searches, split on the same 90° beam line a tack is told from a gybe by — never of the exact angle currently being sailed — but never the certificate's own stated optimum, and the gap is not confined to cases where the search visibly runs out of real cells: this boat's own ORC Speed Guide figures show the true downwind optimum sitting close enough to a neighboring angle, at several wind speeds, that a search over any grid — including one seeded with the certificate's own exact figures — can land on the neighbor instead. Every **VMG Efficiency** built on it carries that caveat standing, not conditionally. Layline states no point beat or gybe angle, from any Polar, under any construction (ADR 0036).
_Avoid_: Target speed (that's boat speed at a specific angle — a different number), best VMG, optimum, beat angle or gybe angle as a number Layline states (it only ever appears on the source certificate, never derived here), a precise or exact figure

**VMG Efficiency**:
Actual **VMG** as a fraction of **Target VMG**. Judges boat speed and steering angle together, so it is the harsher and more tactically honest number: sailing fast at a bad angle scores well on **Polar Efficiency** and badly here. Meaningful upwind and downwind only — on a reach, VMG is measured toward a mark, and Layline holds no course or mark data.
_Avoid_: Polar efficiency (a different number), percent of target VMG, VMG percentage

**Crossover Chart**:
The grid of true wind angle against true wind speed naming which **Sail Configuration** to carry. A recommendation the boat may or may not have followed — comparing it against what was actually flown is the point of keeping it. Its TWS columns are crossover thresholds, not samples: reading it means a floor lookup — the largest column at or below the row's own TWS — never an interpolation, and never resampled onto the **Polar**'s axis, because a sail id is categorical and a boat at 24.6 kt belongs on the 24 kt recommendation, not an early jump to the next column. A row below the chart's lowest column has no floor and gets no recommendation, the same missing state as a Target Speed outside the Polar's range. The angle axis is read the same way as the wind-speed axis — floored, missing below its lowest row (ADR 0030). *Above* the highest column the floor stands, because a threshold table's last column is a threshold and not a ceiling: this boat's 30 kt entry is "everything has collapsed to Reef + Jib 3", and that is still the answer at 35. This is where the chart and the **Polar** part company — the Polar interpolates, so above its last column it has no bracket and genuinely runs out of domain. Irregular steps between columns — this boat's chart has one at 25 kt, between 24 and 30 — are a normal, deliberate feature of the format, not a data-entry artifact; see Flagged ambiguities and ADR 0028.
_Avoid_: Sail selection chart, sail chart, matrix, nearest-neighbor lookup, an interpolated sail (there is no such thing)

**Sail Definition**:
One numbered entry in the sail list carried *inside* a **Crossover Chart**, and the **only** name a sail has in Layline. The number is the chart's own identifier, not Layline's idea of a sail, and it means nothing outside the **Version** that carries it — which is why the two are one artifact and are versioned together. A Definition may exist without any cell calling for it, and is retired by being absent from the next Version rather than by being marked. Its label is the chart's own words (`Main + Jib 1`, `Main reefed + Jib 3`), reefing included where the chart says so.
_Avoid_: Sail number, sail id, sail type, sail inventory (there is none — a Definition is where sail names live)

**Sail Configuration**:
What was up at a given moment: one **Sail Definition** of the **Crossover Chart Version** the **Race** points at, with an optional note — or a note alone, where the chart has no word for what was flown. What the crew actually did, distinct from what the chart suggested, said in the same vocabulary so the two can be compared. A Race with no chart Version can hold no Sail Configurations; naming one is how a sail gets said at all.
_Avoid_: Sail plan, sail combo, sail selection (that's the chart's recommendation, not what was flown), reef state (the Definition's label carries it), reaching spin (the sail is the `A3`)

**Rig Tune**:
The versioned record of the boat's shroud settings, one row per **Wind Band**. Entered by hand from measurements on the dock, never uploaded from a file — no such file has ever existed for this boat. Holds only standing rigging the crew can actually adjust: the three **Shroud Positions**, port and starboard. Deliberately silent about the headstay, mast rake, pre-bend and mast butt position, none of which are adjustable in practice on Handsome Pete, and about backstay, cunningham and outhaul, which are trim rather than tune.
_Avoid_: Rig setup, tuning guide (that's the external document the numbers come from), rig config, rig file

**Shroud Position**:
One of the three shroud pairs a **Rig Tune** records: `V1` (the cap shroud), `D1` (the lower) and `D2` (the intermediate). Named as the boat's tuning guide names them, so figures transcribe without a mapping step. Each Position is recorded for port and starboard separately, because each has its own turnbuckle and the two genuinely differ.
_Avoid_: Upper / mid / lower (the mockup's names, and `Mid` is `D2` while `Lower` is `D1` — an easy transcription error), shroud, stay, cap

**Turnbuckle Gap**:
The measured distance between the threads inside one turnbuckle, in millimetres, for one **Shroud Position** on one side. Smaller gap means more tension. The figure a caliper produces and the one that restores a **Rig Tune** when something has moved.
_Avoid_: Tension, shroud tension, Loos reading (a dimensionless gauge number, and its meaning depends on the gauge model), gap (bare)

**Turns From Base**:
How far one **Shroud Position** is wound off the **Base Tune**, as signed full turns at half-turn resolution. How the rig is actually re-geared at the dock, with no tools. Stored alongside the **Turnbuckle Gap** rather than derived from it: both are the specification, and no thread pitch is recorded that would let one produce the other.
_Avoid_: Turns (bare), delta, adjustment, offset (that word belongs to **Instrument Calibration**)

**Base Tune**:
The one **Wind Band** in a **Rig Tune** whose **Turnbuckle Gaps** are absolute, and from which every other band's **Turns From Base** is counted. On Handsome Pete it is a heavier band — the tune set for the Race to Mackinac and then left in — so most of the table runs looser than base, and the largest deltas sit at the light end. Marked by an explicit flag, never by a band's position in the list or by its name.
_Avoid_: Base (bare), base setting, default tune, standard tune

**Wind Band**:
One true-wind-speed range in a **Rig Tune**, holding the settings for those conditions. The bands belong to the Version, not to the application: they are entered by hand from whichever tuning guide the numbers came from, they must be contiguous, and the top band is open-ended. Distinct from the dashboard's Light / Medium / Heavy / Storm display classification, which describes conditions on screen and has no business indexing a tune.
_Avoid_: Wind range, condition band, gear (as in "shifting gears" — that's the act, not the row)

**Device Inventory**:
The versioned record of which device is behind each source a Layline phone recording hears — an NMEA 2000 source address, an NMEA 0183 talker, the phone's own GPS — and, for each quantity that source sends, its **Provenance** class and the chain of devices it passed through on the way (for example, true wind *computed by the TL25, converted by the YDNR-02*). Built from a setup screen that listens to the gateway and lists every source it hears, then labelled by hand; a device that announces its own identity on the bus is filled in, one that does not is named by the owner. A phone **Recording** points at the Version it was recorded under, so adding or swapping a box never changes what an old recording says it heard.
_Avoid_: Device list, source map, equipment list, network map

**Instrument Calibration**:
The versioned record of the corrections programmed into the boat's instrument display: one multiplier and one **Programmed Offset** per **Calibration Channel**. Entered by hand off the display's own screens and kept in the display's own encoding — a multiplier reads `1.02`, never `+2%`. A Version snapshots all channels at once, and is dated from when the numbers went into the instrument, not when they were typed into Layline.
_Avoid_: Calibration (bare), calibration file, calibration settings, instrument correction

**Calibration Channel**:
One measurement the instrument display corrects: `AWA`, `AWS`, `STW`, or `HDG`. The correction is `multiplier × reading + Programmed Offset`, and only `AWS` and `STW` have a multiplier — `AWA` and `HDG` carry an offset alone. The same four names identify what a **Calibration Event** was performed on.
_Avoid_: Instrument (the display corrects channels, not devices — one masthead unit feeds both `AWA` and `AWS`), sensor, field

**Programmed Offset**:
The figure a person typed into the instrument display for one **Calibration Channel**, in that channel's own unit — degrees for `AWA` and `HDG`, knots for `AWS` and `STW`. What the boat was told. Distinct from the **Measured Offset**, which is what the data says is still wrong afterwards.
_Avoid_: Offset (bare — ambiguous between this and a **Measured Offset**), calibration offset, correction

**Calibration Event**:
Something a person did to the instruments on a given date, recorded as that date, the **Calibration Channels** it was performed on, and a note in plain words. Its type is either `autocompensation` — the compass rebuilding its own deviation table, which can only be performed on `HDG` — or `other`, covering everything else: a paddlewheel replaced or cleaned, a masthead unit swapped or re-aligned, a smoothing setting changed in the navigation software. Records an action, never a value; numbers live in **Instrument Calibration**.
_Avoid_: Calibration (bare — ambiguous between the action and the number)

**Calibration Log**:
The one timeline of everything done to the instruments, assembled when read from two sources: the **Calibration Events** somebody wrote down, and the **Instrument Calibration** Versions, each shown as what it changed. Nothing is stored in it twice, and it holds no value of its own — "what is the boat set to now" is answered by the current Instrument Calibration Version, never by reading back through the Log.
_Avoid_: Log (bare — overloaded between logbook, Calibration Log, and NMEA log)

**Measured Offset**:
The instrument error still present in a **Race**'s own data, derived by Layline — a compass deviation, a wind-angle offset. Because the display applies its correction before a **Recording** is written, this is what remains *after* the **Programmed Offset** rather than the whole error: a residual. Independently measured, never written back into the **Calibration Log** and never held on the instrument.
_Avoid_: Calibration, correction, error

**Recalibration Verdict**:
The `STW` card's answer to whether the paddlewheel needs recalibrating — *worth recalibrating*, *no recalibration needed*, *clean the paddlewheel first*, *can't tell yet* or *not enough Races yet* — derived by Layline from one **Calibration Era**'s rows. It reads each Race's own gap between `SOG` and `STW` per knot of speed, whether the Races agree, the share of the sailing that is spot on, whether the gap swings with heading (current) or moves through the season (weed), and whether the gap is a straight line in speed, the only shape one multiplier and one **Programmed Offset** can remove. Says *whether*, never *by how much*: no value, slope or percentage. See ADR 0041.
_Avoid_: Calibration recommendation, correction, suggested calibration (each invites reading it as a value to type in)

**Apparent Wind Asymmetry**:
The systematic difference between average signed apparent wind angle on starboard and port tack, at a matched point of sail, derived by Layline from the **Recording**'s `AWA`. A candidate cause is the `AWA` **Calibration Channel**'s **Programmed Offset** residual, but because that column is qtVlm's recomputation from `TWS`, `TWA` and `STW` rather than the masthead's own reading, and `TWA` depends on `CTW`, the Asymmetry may equally reflect `HDG` deviation or an error in qtVlm's leeway/true-wind model — the three are not separable from this column alone. Computed upwind and downwind separately, because a vane rotated on the mast would be consistent across both and this number is not. See LAY-145 and ADR 0032.
_Avoid_: Measured Offset (that term names a residual isolated to one Calibration Channel, which this number cannot claim to be), AWA offset (bare — invites typing it straight into the display's Programmed Offset), wind vane calibration (that is the masthead unit's own dock/at-sea procedure, performed against its true raw reading — which this is not)

**Calibration Era**:
One stretch of an instrument's life over which a **Measured Offset** or an **Apparent Wind Asymmetry** means one thing, bounded by the **Calibration Log** entries for that **Calibration Channel** — its own **Calibration Events** and the Versions that changed its fields. Derived per channel, so the `HDG` eras and the `STW` eras need not line up. Every figure the **Instrument Tuning Screen** reports belongs to exactly one Era, and a figure pooled across a boundary is two instrument configurations averaged together. **Never inferred from a step in the data**: where nobody recorded the action, there is one Era and an unexplained shift, because a boundary Layline invented would be Layline asserting that a person did something to the boat. See ADR 0027 and ADR 0032.
_Avoid_: Calibration period, epoch, generation, era (bare, of anything else — the word is reserved for this)

### Race Archive

**Race**:
One complete race sailed: the sailor-supplied **Race Window** over the **Recordings** made aboard during it — one analysis, however many recorders were running (ADR 0045). The unit sailors talk about and the unit performance is reported for. Everything a Race holds is **Testimony** except its **Transcription**.
_Avoid_: Regatta (that's a multi-race event, which Layline does not model), series, event, session

**Race Window**:
The start and finish a sailor gives for a **Race**: one window per Race, however many **Recordings** it holds. It is stored as UTC instants and shown in the Race's **Race Zone**. Each Recording is compared against it through its **Clock Relation**. Each end remembers the Recording and zone it was set against, so amending a **Recording Zone** can move the window along with the track (ADR 0048). It is a claim about which **Recording Rows** are the race, not a measurement. It is placed from memory, routinely round-numbered, and need not sit inside the recording's own span. A window reaching past the last row means the recording dropped out before the race finished.
_Avoid_: Race time (that's the weather side's **Target Time**), race duration, clip, window (bare — ambiguous with a maneuver window)

**Clock Relation**:
The rule that puts one **Recording**'s timeline in UTC so it can be compared with its **Race**'s **Race Window**. For a Layline phone recording it is the identity, because the timeline is already UTC receive time. For a qtVlm VDR export it is the Recording's **Recording Zone** applied to the export's naive stamps. A Clock Relation is applied only when the two are compared, and is never written into a **Transcription** (ADR 0048). Nothing measured, neither a **Clock Offset** nor a mismatch between Recordings, ever changes it. Only an **Amendment** does.
_Avoid_: Clock offset (that's a measurement, see **Clock Offset**), time shift, sync (each assumes the answer is a constant to add)

**Recording Zone**:
The time zone a qtVlm Recording's naive `Date` stamps were written in. It is a setting on the laptop that recorded it, not a property of the format, and nothing in the file states it. By default it comes from a lookup on the Recording's own GPS track at upload, or the entering device's zone when there is no fix. It is **Testimony**, corrected by **Amendment** when the laptop was set differently (ADR 0048).
_Avoid_: Recording timezone offset (a zone carries DST, an offset does not), source zone

**Race Zone**:
The one time zone a **Race** is shown in: every time on its pages, labelled ("18:58 CDT"). It is **Testimony**, changeable by **Amendment**. It defaults to a lookup at the start position once a Recording with GPS is attached, otherwise to the entering device's zone. A lookup replaces the default only while nobody has set it by hand. It stays one zone for the whole race even when the boat crosses into another (ADR 0048).
_Avoid_: Local time (bare: whose?), display timezone, boat timezone (there is none)

**Clock Offset**:
A measured **Fact** about a phone **Recording**'s clock: how far its receive time sits from each GPS fix's own timestamp, and from the router's RAW timestamp, given as a median, a spread and any steps. It is evidence shown in the Recording's provenance and never used to re-time anything (ADR 0048).
_Avoid_: Clock Relation (that's the rule, this is a measurement), drift correction, sync

**Recording**:
One recorder's account of one stretch of sailing, in one **Recording Format**. Longer than the **Race** it contains — the transit before it and the motoring after are in it too. A qtVlm export *file* may be uploaded more than once — a regatta day holds several races — and each upload is its own Recording with its own **Transcription**. A Recording belongs to exactly one Race; a Race may hold several, made side by side by different recorders aboard the same boat, or none yet (ADR 0045).
_Avoid_: Log, track, GPX, file, capture, bus log

**Recording Format**:
What kind of recorder made a **Recording**, and so what its **Transcription** holds and which **Provenance** its values carry. Two exist: a *qtVlm VDR export* — one table of computed rows written by the navigation software — and a *Layline phone recording* — a set of **Streams** received as they arrived. Terms written about the VDR export's rows (**Recording Row**, **Dropout**, **Row Quality**, **Water-Referenced**, **Gap Seconds**) describe that format, not every Recording.
_Avoid_: Source, type, kind (bare)

**Stream**:
One source's output inside a Layline phone recording, every line in the order it arrived, each stamped with the phone's receive time and nothing about it altered. Named by *protocol*, never by instrument maker, so a Recording from any boat's equipment fits: a **Frame Stream** is NMEA 2000 frames from a gateway, a **Sentence Stream** is NMEA 0183 sentences from a gateway, a **Fix Stream** is the phone's own GPS fixes as iOS delivered them. A Recording holds any number of each, and is incomplete, not broken, when one is missing. A Stream also records what happened to it — connected, disconnected, backgrounded — so a gap is something it states, never something inferred from silence.
_Avoid_: Feed, channel (that's an instrument quantity), log, capture

**Decoded Series**:
A Layline phone recording's **Streams** turned into readable values — boat speed, heading, wind, position, one column per quantity *per source*, two sources never merged — by a stated decoder version, and kept per **Recording** so no screen decodes on view. A product of a program, not a record of the boat: never edited, never authoritative, and rebuilt from the Streams whenever the decoder or a derivation changes; the same Streams and the same decoder version always give the same Series. Holds only what the boat sent — a quantity Layline calculates, such as true wind on a bus that carries only apparent, is computed at read and labelled as Layline's.
_Avoid_: Decoded view, parsed data, rows, the data (bare)

**Recording Row**:
One timestamped line of a **Recording** — every channel the boat logged at that instant. The unit of the archive, and the smallest thing a **Provenance** applies to.
_Avoid_: Sample, datapoint, reading (a reading is one channel, a row is all of them), observation

**Transcription**:
The complete, verbatim copy of a **Recording**: nothing dropped, converted, rounded, or filled in. For a qtVlm VDR export it is every column and every row in the database, and the test is a round trip — re-parsing the stored bytes reproduces the stored rows exactly. For a Layline phone recording it is the **Stream** files themselves, kept byte for byte; what the database holds of one is a decoded view rebuilt from those files, never the Transcription. What a **Recording** *means* is computed from the Transcription; it is never written back into it.
_Avoid_: Import, ingest, parse, clean (cleaning is a separate, later act that produces a view, not a Transcription)

**Provenance**:
Where a value came from, and therefore how much weight it carries. One of four classes:
- **Measured** — a sensor reading. In a qtVlm VDR export only **STW** qualifies among the boat's live wind and speed channels; a Layline phone recording also receives apparent wind and heading as the instruments sent them.
- **Computed** — calculated upstream, by an instrument or the navigation software, from other channels and using settings the recording does not hold. Every true and ground wind value is this — the TL25's true wind as much as qtVlm's.
- **Position-Derived** — from GPS: position, **COG**, **SOG**, whether the chartplotter's or the phone's.
- **Testimony** — a person typed it in from memory. Every **Annotation** is this, and so is everything else a **Race** holds that is not its **Transcription**: the **Race Window**, the recorded **Wind Band**, the frozen **Version** pointers, the title.

Provenance is never a field repeated on each value. For a qtVlm VDR export it is a property of the *column in the format*, held once as reference data. For a Layline phone recording it is a property of the *source and quantity*, held once in the **Device Inventory** together with the chain of devices the value passed through — a class is not enough when the same message might be one instrument's measurement or another's computation.
_Avoid_: Source (that's a weather **Data Source**), origin, lineage, raw vs derived (a two-way split hides Testimony)

**Water-Referenced**:
Whether a **Recording Row** had a working paddlewheel when it was logged — `STW` and `CTW` both present. Rows that are not water-referenced have no honest true wind, because the navigation software had no through-water motion to subtract. The one thing Layline computes and stores on a row, because it is a pure function of that row's own values.
_Avoid_: Valid, clean, good (those are judgements; this is a fact about which instruments were alive)

**Row Quality**:
The computed verdict on how far a **Recording Row** can be trusted, in three states: **Frozen** (the feed was dead and these values are a repeated copy — no claim of any kind holds), **Not Water-Referenced** (the paddlewheel was out, so the wind columns mean something different), and **Low-Speed** (the boat was not meaningfully sailing, gated on `SOG` because GPS speed is verifiable and paddlewheel calibration is not). Recomputed whenever a **Race** is read, never stored on a **Transcription**. Independent of what the boat was *doing* — a row can be Low-Speed and mid-tack at once, and both facts survive.
_Avoid_: Status (the prior art's single `STATUS` column is what this replaces), validity, cleanliness, good/bad rows

**Dropout**:
A span where the boat's data feed died but the navigation software kept writing rows on schedule, repeating the last known fix verbatim — position, `COG` and `SOG` frozen at one value while the instrument channels go blank. There is no gap in the timeline, so a Dropout is invisible to anything that trusts timestamps: the rows look like data and are fabrication. Detected by a run of identical position, and marked, never deleted or nulled.
_Avoid_: Gap (there is no gap — that is the whole problem), outage, stale (that word already means aged *cached weather* in Layline), signal loss

**Maneuver**:
What the boat was doing across a `TWA` sign flip in a **Recording**: a `tack`, a `gybe`, or a **rounding** — a flip whose two sides sit on opposite sides of the beam, a change of point of sail rather than either of the other two. Computed as its own axis, independent of **Row Quality**: a row can be both **Low-Speed** and inside a **Maneuver Window** at once, and both facts survive. See `docs/research/lay-140-maneuver-detection.md`.
_Avoid_: Status (the prior art's single `STATUS` column is what this replaces, same as **Row Quality**), tack/gybe (bare, when a rounding is also possible)

**Maneuver Window**:
The span of **Recording Rows** around a **Maneuver**'s `TWA` sign flip — one row before the flip, three after — during which boat speed is still turning or recovering from the turn. A **Frozen** row may never anchor or fall inside one: there is no real heading there to flip.
_Avoid_: Maneuver (bare — that names the tack/gybe/rounding label; this is the row span it covers)

**Countable**:
Whether a **Recording Row** may be read by a performance metric. A row is Countable unless it is **Frozen**, **Low-Speed**, or inside a **Maneuver Window** — one combined test, the same for **Polar Efficiency**, **VMG Efficiency**, the Sail Selection Chart, and every Instrument Tuning check (ADR 0025). Not Countable is a hard exclusion from the number itself, not a caveat attached to it.
_Avoid_: Valid, clean, usable, in-scope (those are judgements this term makes precise)

**Gap Seconds**:
Elapsed time since the previous non-**Frozen** **Recording Row**. Reads the sampling interval at normal cadence and hours across the seam of a **Dropout**. Anything computing a row-to-row rate of change must read this rather than assume a fixed interval, or a two-hour dropout reads as one ordinary step.
_Avoid_: Interval, delta, sample rate (all of which imply the regular value this exists to contradict)

**Annotation**:
Something a sailor remembers and types in, rather than something an instrument recorded — a **Sail Configuration** or a **Sea State**. **Testimony**, not measurement. Stored as one ordered list per kind on the **Race**, every entry timestamped, and resolved onto **Recording Rows** when read: the entry in force is the latest at or before the row's time, falling back to the earliest. Never copied onto rows. An empty list is normal and means the race is not remembered — never that some default applied.
_Avoid_: Tag, note, event, manual data (all Annotations are manual — the word distinguishes nothing)

**Amendment**:
An **admin** changing a **Race**'s **Testimony** after upload — its **Race Window**, its **Annotations**, its **Wind Band**, its **Version** pointers, its title. Made in the same window-and-annotation flow that logs a race, entered from the race without its file step: the same charts, the same tap-to-place times, no file read and no new **Transcription**. Carries no change reason and no history: nothing points at a Race, so an Amendment changes only its own reading, and that reading is recomputed on every view. Distinct from a new **Version**, which is how a **Boat Setup** artifact changes, and from a re-upload, which makes a second Race.
_Avoid_: Edit, revision, correction (that word belongs to an **Instrument Calibration** or **Rig Tune** Version), update

**Sweeper**:
The admin-run collector for stored bytes nothing points at — an abandoned upload, a **Race** whose commit failed after its file moved, a deletion that failed after the row went. It compares what is in the bucket against the **Recordings** that exist and removes only what no row claims, leaving anything too recent to be sure about, so it is safe to run while an upload is in flight. Run on demand and answers with what it removed, what it left and why (ADR 0013, ADR 0022).
_Avoid_: Garbage collection, cleanup job, cron, reaper (nothing is scheduled, and "cleaning" is already a different act — see **Transcription**)

**Sea State**:
The wave conditions a sailor reports from the boat, as one of `calm` / `slight` / `moderate` / `rough` (roughly 0-1 / 1-2 / 2-3 / 3+ ft). Human-observed and human-entered; never inferred from wind. An **Annotation**.
_Avoid_: Wave state, chop, Douglas number (the formal Douglas scale is numeric 0-9 and is not what these bands are)

**Analysis Filter**:
The shared six-dimension filter — wind speed, point of sail, sail used, wave state (**Sea State**), time of day, and when — that narrows which **Recording Rows** the Polar performance, **Sail Selection Screen** and Instrument Tuning screens read. Matches row by row, never by **Race**: **Sail Configuration** and **Sea State** resolve onto rows individually, and a Race may cross more than one value of either across its duration. A row with no annotation for a filtered dimension matches an explicit **Not recorded** bucket, on by default alongside every real value — never silently included or dropped. Drawn as a rail of one chip per dimension that never hides, over a **Coverage Ledger**; buckets are multi-select and a bucket with no rows shows disabled rather than vanishing. One component across all three screens, each declaring which dimensions it offers: a dimension whose values are the chart's own answer is left out, which is why the **Sail Selection Screen** has no "sail used" — its **Cell Agreement** layer and its cell breakdown carry the sail instead (ADR 0030) — and why the **Instrument Tuning Screen** offers only wind speed and **Sea State**, having dropped "point of sail" as the Apparent Wind Asymmetry chart's own axis and "when" in favour of partitioning on **Calibration Era** (ADR 0032). Five dimensions on Polar performance, where `wind` is owned by the **Polar Plot**'s focus window instead (ADR 0040); five on the Sail Selection Screen; two on Instrument Tuning. Lives in client state and is mirrored into the URL, so narrowing never waits on a navigation and a narrowed view is still a link. Every bucket boundary is fixed or archive-derived, and the two neither ADR settled were decided by LAY-155 and are stated in the UI rather than assumed: **point of sail** is cut off `|TWA|` at 70° and 135° — deliberately not the 90° beam line a **Maneuver** and a **Target VMG** search are told apart on, because those have two answers to give and a sailor filtering by point of sail means three — and **time of day** is a *fixed clock*, 06:00 to 20:00 in the **Recording**'s own frame, never sunrise and sunset, which would need a date, a position and a library none of which this has. **Not recorded** renders in all six dimensions, though on time of day and when it can never fill — every row has a timestamp — so there it renders disabled with a footnote saying why, and the **Coverage Ledger**'s switch leaves those two alone. A bucket id is the value's own word, which for a sail is the **Sail Definition**'s label and never its number: a number means one **Crossover Chart** Version only, and a Race holds the Version it was sailed under. See ADR 0026 and ADR 0029.
_Avoid_: Conditions filter, search filter, query (that names the layer that reads an Analysis Filter, not the filter itself), Unknown bucket (the word is **Not recorded**, everywhere), stating a match as a count of **Recording Rows** on screen (the term is right for the code and wrong for a sailor — the screen says time, ADR 0037)

### Users & Authentication

**Guest**:
An unauthenticated visitor. Guests have full access to the dashboard, weather data, and all read-only features. No account required. **Boat management** and **Boat performance** are the exception: a Guest sees both, as **Locked Entries**, and reads neither.
_Avoid_: Anonymous user, visitor

**Account**:
What a sailor is given by the owner: an email address — their Google one, since that is what signs in — and exactly one **Profile**. Resolved on the server and passed down as a prop; when there is none, the visitor is a **Guest**. The email lives on `auth.users` and everything else on `profiles`, so an Account keeps the two as distinct parts rather than blending them. Client code subscribes to auth changes only to learn *when* to ask the server again, never to learn *who* is signed in. See ADR 0018.
_Avoid_: Session (that is Supabase's tokens and cookies, not who is signed in), Viewer (that is the `admin`/`viewer` **Role**), current user

**Profile**:
A signed-in user's identity. Stored in the `profiles` table. Contains `display_name`, `role`, and `preferences`. Created by a database trigger the moment the account is created, in the same transaction — so a Profile exists for every account, including one made by hand in Supabase. See ADR 0017.

**Display Name**:
Human-readable name shown in the UI (e.g., avatar initials, greeting). Read from `raw_user_meta_data` by the trigger that creates the **Profile**, which since ADR 0020 leaves Google profile metadata as its only source. A Google account that granted no `profile` scope supplies none, and then there is none: a Display Name is never synthesised from an email address. Where the UI would show initials, that case shows the address on the name line with "Google account" beneath it and a silhouette in place of the initials — not a first letter taken from the address (ADR 0021).

**Role**:
Flat permission level on a profile, governing **writes only**. Values: `admin` (can upload **Races** and write **Boat Setup**) or `viewer` (can read both **Boat management** and **Boat performance**, and write neither). Every signed-in account reads the same data, whatever its Role. Never null: every account starts as a `viewer`, and `admin` is granted by hand through Supabase, there being no role-assignment UI — a Role cannot be written by the account that holds it. See ADR 0017 and ADR 0019.
_Avoid_: `user` (every account is a user; the word distinguishes nothing — superseded ADR 0004 term), captain, crew, tactician, trimmer (legacy terms from initial design)

**Locked Entry**:
A drawer row naming a section a **Guest** can see exists but cannot open: **inert** — not a link, muted, with a padlock directly after the label — and carrying a right-aligned "Sign in" that is the only control on it and opens the **Auth Sheet** in place. There is **no screen behind it**: neither boat route has a signed-out rendering, so a guest reaching one directly is redirected to the dashboard with the sheet open and the route remembered (`/?signin=/boat-management`), and finishing sign-in lands them there. Each button names its section — "Sign in to open Boat management" — since three reading "Sign in" name nothing between them. The drawer's account block then offers "Sign in" a **second** time, deliberately: the two answer different questions, and a sailor who never reads a boat row would otherwise find no door (ADR 0021). Used only for **Boat management** and **Boat performance**. See ADR 0015 (and its LAY-102 amendment, which replaced the padlocked link and the locked screen) and ADR 0016.
_Avoid_: Teaser, preview, blurred state (nothing real is shown at reduced fidelity), locked screen / locked page (there is none — the row is the whole of it)

**Auth Sheet**:
Bottom sheet overlay that opens over whatever screen the sailor is on. **One mode: Continue with Google.** There is no password field, no Forgot password and no email field — Google is the only way in, and an account must already exist for it to sign in to (ADR 0020). Not a dedicated route — it mounts in the app layout, so a **Locked Entry** anywhere can open it without navigating first. **Sized to its contents** — a grab handle, a heading, one line of copy and the button, measured at 180px on a 390px screen (ADR 0021 estimated ~250px before anything had been built) — and it holds **no state at all**: no modes, no fields, no validation and no error region, because its one failure mode is the **Refused Stranger**, which is shown on another route entirely. See ADR 0016, which moved it up out of the dashboard layout, ADR 0020, which left it holding a single button, and ADR 0021, which sized it.
_Avoid_: Login page, auth page (it's a sheet, not a page), Sign in mode / Forgot password mode (there are no modes left to name), 82% sheet (that height was `mockups/Login-mockup.html`'s, never ADR 0004's, and it was drawn for four fields that no longer exist)

**Refused Stranger**:
Someone who tapped Continue with Google without an **Account** waiting for them. Supabase refuses it — `error_code=signup_disabled` — and because the refusal arrives at `/auth/callback` rather than in the **Auth Sheet**, that route renders it as a full screen: the owner makes accounts, ask them to add the Google address you just used. Supabase's own wording is logged and never shown, and no address is named, because the error carries none. Distinct from tapping **Cancel** on Google's consent screen, which returns the same `error=access_denied` with no `error_code` and is shown **nothing at all**. Distinct too from a handshake that merely broke, which gets the same route's other screen — "Sign-in didn't finish", the one arm that offers a retry, and it never mentions the crew list because nothing there knows whether an **Account** exists. The refusal offers no retry: the same Google address would be refused identically, and what changes the outcome is the owner, not a button. See ADR 0021.
_Avoid_: Error page, auth error, access denied (the generic OAuth code, which cannot tell a refusal from a change of mind), Sign-up failure (nobody was signing up)

**Identity Linking**:
How a hand-created **Account** gets its first session: the owner creates a row against the crew member's Google address, and the Google identity attaches to that row on first sign-in because the addresses match. Unconditional on hosted Supabase — there is no setting that enables or disables it, and `enable_manual_linking` is not it, that only gates the manual `linkIdentity()` routes. A closed front door does not block it: a matching row makes this a link rather than a signup, which is the only reason ADR 0019 and ADR 0020 can coexist. See LAY-115 and ADR 0020.
_Avoid_: Account Merging (ADR 0004's term, and now a misnomer — nothing merges, because the row the owner creates has no credential of its own to merge with)

### MCP

**MCP Server**:
Layline's read-only face to an AI assistant such as Claude: an endpoint an **Account** connects once, signs in to with Google, and then asks questions through. It answers only to an Account, and only with a **Connected App**'s token, never a first-party session's. Unlike the app, it has no **Guest** tier, not even for weather. See ADR 0042 and ADR 0046.
_Avoid_: API, integration, plugin (it is not a general-purpose interface to the data). Settings' **Integrations** section is named for the apps a crew member connects to it (Claude, ChatGPT, others), not for the MCP Server itself

**Connected App**:
An app an **Account** has approved at Layline's consent screen to reach the **MCP Server** as them, such as Claude or ChatGPT: a standing grant Supabase's OAuth server records. Settings lists each under the name the app registered itself with, which Layline shows verbatim and cannot vouch for, so a grant is never matched to the Claude or ChatGPT row. Revoking one stops it within the hour, not at once: the token it already holds works until it expires. See ADR 0042.
_Avoid_: Connector (Claude's own word for the setting, not a grant), integration (Settings' section, not a grant), session

**MCP Tool**:
One question the **MCP Server** can answer, shaped like a screen or a card, such as Current Conditions, a Race's summary or the **Sail Selection Screen**. It serves an **Answer**: the screen's own figures with the screen's own provenance beside them, never **Recording Rows**. Its figures must equal the screen's for the same input, and it holds no rule of its own to make them with, so a changed rule reaches it unaided. That is what makes it a tool rather than a second analysis. See ADR 0042 and ADR 0046.
_Avoid_: Endpoint, query (a tool does not search the archive, it states what a screen states)

### Companion App

**Companion App**:
Layline's native phone app: it signs in, shows **Current Conditions** and records a race from the phone's GPS and the boat's router. It's a companion, not a copy of the web: the analysis screens stay on the web. It is built with Expo for iOS first, with Android kept cheap. It calls nothing the web is built from (Server Components, Server Actions, cookies), so it talks to the **App API**, and to Supabase directly only for sign-in and for uploading **Streams**. It never reads or writes a table. A **Guest** sees Current Conditions in it, and only an `admin` records. See ADR 0046.
_Avoid_: iOS app (Android must stay possible). "Mobile" and "the app" are fine in conversation; in code its home is `apps/mobile`

**App API**:
The **Companion App**'s routes, versioned by path (`/api/app/v1/…`). Each one is an adapter over an **Answer** or a write, and holds no rule of its own. It takes only a first-party session's bearer token, never a **Connected App**'s, and except for Current Conditions it answers only to an **Account**. Within a version, fields are only ever added. A build below the server's minimum is answered with 426 and told to update. See ADR 0046.
_Avoid_: API on its own (the **MCP Server** is also an API, and the web uses neither), backend, REST API

**Answer**:
One screen-shaped result from the service layer (`services/answers/`): a function from a reader's Supabase client and an input to the figures a screen or card shows, with their provenance. Every client gets it through an adapter: the web's Server Components, an **App API** route or an **MCP Tool**. So all three show the same figures for the same input, and a rule changed in one place reaches every client. Its input and output are zod schemas in `types/contract/`, which are the contract. See ADR 0046.
_Avoid_: Response (that is the adapter's HTTP wrapper), DTO, payload

### UI Components

**Station Card**:
UI component displaying buoy data. Has two states:
- **Collapsed**: Shows current wind speed, direction, gust, status dot
- **Expanded**: Adds history charts, trend badges, detailed statistics

**Wind Rose**:
Radial display of wind observations from one **Buoy**: angle is wind direction, distance from centre is how recently the observation was taken, colour is wind speed. A weather display — it has nothing to do with the boat's **Polar**.
_Avoid_: Polar chart, polar (reserved for the boat's target-speed table)

**Summary Bar**:
Aggregated status display showing count of online stations, average wind across online sources, consensus direction, and last sync time.

**Trend Badge**:
Pill-shaped indicator showing speed or direction trend (e.g., "↑ Building +1.5 kts" or "↻ Veering +8° / 2h").

**Coverage Ledger**:
The permanent line under an **Analysis Filter** stating how much is matched — how many **Races**, and how much sailing — and then how much of that rests on sailing nobody annotated ("13 of 13 races · 4h 12m recorded", then "Of that, 49% has no Sea state recorded"). Always shown, never only on narrowing: half the archive carries no **Sea State** or **Sail Configuration**, and a figure that appeared only when something looked wrong would leave a sailor reasoning about numbers without knowing what they rest on. **Measured in time and never in rows** (ADR 0037): a row count cannot be held against a sailor's memory of the afternoon, which is the same reason the **Race Archive** list states a duration (ADR 0009), and because a **Recording** logs on events rather than on a clock the count is not even proportional to one — the same number of rows is twenty minutes on one recording and four hours on another. Each row's own measured interval is also what weights every figure beside it (ADR 0036), so the ledger and the figures count in one unit. A floor, not a wall clock: the last row of every window has no measured interval, and the figure says "recorded" rather than "exactly". Carries the one switch that admits or excludes unannotated sailing — naming the annotations it governs ("Include sailing with no sea state or sail recorded") and governing those alone, because a missing **Sea State** is something a sailor can go and write down while a missing `TWS` is a gap no annotating will fill. Itself read from the buckets currently selected rather than held separately. See ADR 0029 and ADR 0037.
_Avoid_: Coverage warning, data quality banner, completeness score (it states a share, it does not grade anything)

**Sail Selection Screen**:
The screen that draws the boat's **Crossover Chart** as its own grid — 26 angles × 13 wind speeds on this boat — and lays matched race data over it as four layers: the recommendation itself, coverage, percent of **Target Speed**, and **Cell Agreement**. One quantity per grid, switched by thumbnails of all four, because three numbers do not fit in a cell 24px wide. Every cell prints its number or glyph whatever its colour, since night vision draws the eight sail bands in only two hues, red and amber, and some sailors cannot separate hues at all. The chart layer is never narrowed by an **Analysis Filter**; the other three are, and a cell a narrowing emptied keeps a dotted ghost rather than going silently blank. Tapping a cell breaks it down by **Sail Configuration**, **Sea State** and time of day, each line carrying its own percent of target over its own rows. The "This season" rail's row into this screen headlines **Cell Agreement as a share** — how much of the judgeable sailing carried the sail its own cell calls for — with each side's own percent of **Target Speed** beneath it and the judgeable share stated, since half the archive's placed sailing carries no **Sail Configuration**. The two percents are shown side by side and **never subtracted into a verdict**: the share alone is ambiguous, because low agreement is either a crew that does not follow the chart or a chart that does not fit the boat, and the two efficiencies are what tell those apart — but across the whole archive they sit half a point apart over 294 differing rows, a fifth of them **Filler-Anchored**, so a computed difference would publish noise. The signal is real per **Race** and per cell and absent in the aggregate: 97.8% against 90.1% on one race, 80.3% against 86.5% on another. Its window is ten races and not the Polar card's five, because agreement is only legible where a race recorded its sails. See ADR 0030.
The mockup, the tickets and this file's older prose all call it the "Sail selection chart". As a *screen* name that is harmless, but it sits one word away from a phrase the **Crossover Chart** entry already forbids for the artifact, so this is the name to use from here.
_Avoid_: Sail selection chart (ADR 0023 settled that the artifact is the **Crossover Chart**, and the two must not be one phrase), living chart, sail matrix

**Cell Agreement**:
What a **Crossover Chart** cell's **Countable** rows say about that cell's own recommendation: `Agrees`, `Differs`, `Mixed` (both, across the rows in one cell — 38 cells today), `Not recorded` (no row's **Sail Configuration** was written down — 31 reached cells), `Off-chart` (a Sail Configuration naming no **Sail Definition**, which is never disagreement but the vocabulary running out), or `Other-version` (the row's Race was sailed under a different **Crossover Chart** **Version**, so its sail numbers mean other sails — drawn where it sailed and not judged; reserved and empty, this boat having one Version). The comparison is an **integer** one in one vocabulary — the Definition *number* a Configuration names against the number the chart's cell holds — and never a match on names, which would make "Main + A2" and "Main+A2" two different sails; it is the same comparison the **Race Track Heatmap** makes per row, and `services/analysis/__tests__/sail-agreement-reconciliation.test.ts` holds the two readings to one answer rather than leaving it to a sentence (ADR 0038). Which is the opposite key from the **Analysis Filter**'s `sail` chip, deliberately: a chip groups *across* Versions and the label is the only thing two Versions can be grouped on, while a comparison lives *inside* one and the number is exact there. A proportion over rows, never a flag on a cell, and never a verdict on the chart: a cell where the crew flew something else is worth looking at, not evidence the chart is wrong. See ADR 0030.
_Avoid_: Mismatch, error, wrong sail, chart accuracy, compliance (nobody is obliged to follow a recommendation)

**Instrument Tuning Screen**:
The screen that reports what the archive says is still off, as one card per **Calibration Channel** — `HDG`'s **Measured Offset** via `COG`, the **Apparent Wind Asymmetry**, and `STW`'s Measured Offset via `SOG` — read in that order, because compass deviation propagates into the other two. Each card's headline is shaped to its own channel rather than one uniform figure: `HDG` leads with the current Era's highest and lowest heading and the swing between them, with the era mean demoted to a stated-weighting secondary line; **Apparent Wind Asymmetry** leads with upwind and downwind figures side by side, since their mean would erase an asymmetry that leans opposite ways; `STW` leads with the fitted line's gap from 1:1 at 4 kt and at 6 kt. Every card also carries the era before the current one, a per-Race trend with the **Calibration Log**'s dates as dashed rules, the caveat that must travel with the figure, and the Races that produced nothing with the reason for each. Tapping a card opens its chart in a bottom sheet, interactive throughout: the compass as a strip or a rose, the **Tack Dial**, and boat speed led by its **Recalibration Verdict**, then as a per-Race chart by speed, a checklist of the five questions behind the verdict, or a scatter with its line. Each chart carries the Calibration Log's dates as dashed, labelled rules of its own, over the season it is reading, so a figure is always seen next to the last time anybody touched the instrument; the Apparent Wind Asymmetry chart additionally marks `HDG` acts, muted and labelled by channel, since compass deviation propagates into the recomputed wind columns. Nothing else crosses channels. What a chart **prints** is its figure, its readout and its coverage word with the reason beside it; a legend and the caveat are folded behind a disclosure on the chart itself — read once and read when doubted respectively, and neither is the answer the screen exists to give. A caveat still travels with its figure, which on a 390px screen has to mean one tap away rather than three lines of prose under every chart. An **absence** is never folded away: a Race that produced no figure, a heading nobody sailed and a speed the boat never reached are findings, and they stay on the chart's own face (ADR 0012). **Never drafts a value**: each card's coverage verdict is a statement of coverage — `SOLID` / `THIN` / `ANECDOTAL`, by how much of the compass, how many **Tack Pairs**, or how many Races with their own line the figure rests on — which says how far to trust the figure and never what to set the instrument to. The one recommendation on the screen is `STW`'s **Recalibration Verdict**, which says *whether* to recalibrate and never by how much (ADR 0041). The **"This season" rail's row** is the three channels side by side — each channel's own headline figure, the words its coverage rests on, and a bar for how close that is to `solid` — with the worst of the three coverage words as the clause beneath, lowercased and in one neutral tone. LAY-149 variant D's tile, chosen on LAY-160 over the single word ADR 0035 first specified, and never a count of channels. A channel that produced no figure says so in words and draws no bar. See ADR 0032, ADR 0034, ADR 0035 and ADR 0041.
_Avoid_: Calibration screen (ambiguous with **Boat management**'s **Instrument Calibration** entry, which is where numbers are typed in), instrument health, calibration report, offsets page

**Tack Pair**:
A steady starboard segment and a steady port segment at the same point of sail — both upwind (`AWA` under 50°) or both downwind (over 110°), each at least three rows — no more than five minutes apart. The unit an **Apparent Wind Asymmetry** is measured in: half the difference between the angles the two tacks held. Reaching is never paired. See LAY-145.
_Avoid_: Tack (bare — a tack is the maneuver or the side the wind is on, not a pair of segments), tack comparison

**Tack Dial**:
The **Apparent Wind Asymmetry** chart: the boat at the centre, bow up as on the instrument, starboard right and port left, one dot per tack of every **Tack Pair** at the angle it held — upwind above, downwind below, each dot its own tap target. Port's average is folded onto the starboard side, so a symmetric instrument shows one ray and an asymmetric one a labelled wedge, and upwind and downwind are compared in one look. The two rays sit at the angles the tacks actually held, averaged per **Race** first and then across Races, exactly as the figure between them is — never at a centre angle reconstructed from the Asymmetry, which would be a correct number over a picture of a course nobody sailed. Shows the season, either side of a **Calibration Era** boundary, or one Race over the season. The boundaries offered are **`AWA`'s own** — a vane **Programmed Offset** is applied before a **Recording** is written, and re-typing it moves the two tacks' held magnitudes in opposite directions, so the Asymmetry either side of that day is two different quantities — **plus `HDG`'s**, labelled by channel, for the check that asks whether an asymmetry is compass-driven. A date both channels were touched on is offered once, as the chart's own. The season figure is the one figure on the screen that spans a boundary, because it is what guides how far the vane is set over. States which tack reads wider and by how much; never what to set the vane to. See ADR 0034 and ADR 0039.
_Avoid_: Wind rose (that is a chart of wind direction frequency), AWA chart, offset dial (invites reading it as a setting)

**Race Track Heatmap**:
The boat's GPS trace on the Race analysis screen, coloured by a **Track Overlay** the sailor chooses — by default each row's percent of **Target Speed**, on a dedicated seven-band diverging ramp (amber below, neutral gray at 100%, teal above). Colour is spent only on what the chosen overlay can honestly claim: a row it cannot read is still drawn (the boat was there) as an uncoloured hairline, and never as a step of the ramp. A row whose Target Speed is **Filler-Anchored** is coloured by its percent like any other, carrying a distinct marker so it still reads differently from a fully measured cell — refined from the sub-floor hairline this screen originally shipped with, now that trust is per-cell rather than a single scalar (ADR 0036). Tapping a stretch reads that row out, with each figure's provenance beside it. The readout sits in a card over the map where the map is the only picture of the selection, and below both pictures, sticky, where the **Polar Plot** shares it (ADR 0040). **Testimony** is drawn on it too — each **Sail Configuration** and **Sea State** at the place on the water it was given about, in the amend flow's own glyphs and in a treatment no overlay's scale uses, since it is neither measured nor computed. It is the first section below the Transcription boundary, and the frame is a stable *shape* the sailor zooms and pans inside — fluid in width, never reshaped to the track's extent. After dark every scale keeps its daylight meaning in night vision's own long-wavelength palette — amber below target and green above, port red and starboard green — so one legend sentence serves both themes. See ADR 0033, ADR 0036, ADR 0038, ADR 0040 and ADR 0043.
_Avoid_: Speed heatmap (the colour is whichever overlay is chosen), polar overlay, GPS heatmap, breadcrumb trail

**Track Overlay**:
Which quantity the **Race Track Heatmap** is coloured by: percent of **Target Speed**, percent of **Target VMG**, agreement with the **Crossover Chart**, `SOG`, `TWS`, or `TWA`. Each gets a scale of its own *kind*, because a scale is a claim about the shape of its quantity — a ratio diverges about 100%, a speed is sequential, a signed angle diverges by tack, and agreement is categorical, green where what was up matches the chart and red where the two records differ. `TWS` is the one overlay the wind-condition bands belong to, since that is the quantity they mean. The two ratios and agreement are gated on **Countable** rows, because each is a claim about how the boat was sailed and a manoeuvre's `TWA` sweeps through head to wind; the three channel overlays are *readings* and exclude only **Frozen** rows, whose values are a copy rather than a measurement — a parked boat's speed over the ground is simply what the GPS recorded. See ADR 0038.
_Avoid_: Layer, mode, filter (a filter removes rows; an overlay recolours the same ones), metric (three of the six are not metrics)

**Polar Plot**:
The boat's own sailing drawn against its **Polar** as a half rose: bow up, one side only, radius as boat speed, colour as percent of **Target Speed** on the **Race Track Heatmap**'s ramp. Behind it are the Polar's own columns for the wind actually sailed, each stitched where its cells are **Filler-Anchored**. On the Polar performance screen it is drawn as patches of angle × speed inside a **focus window** of uniform width that owns the wind axis, so no patch mixes wind speeds. On one **Race** it is drawn as every scored moment as its own dot, sharing one selection and one readout with the Race Track Heatmap. In the "This season" rail it is the small patched form. Filler-Anchored sailing is coloured and stitched, the same rule as the track. See ADR 0040.
_Avoid_: Polar chart (banned twice over: it means the **Wind Rose** to a weather screen and the **Polar** table to a boat one), polar (bare, which is the table), rose (bare, which is ambiguous with the **Wind Rose**), performance chart

**Dropout Bridge**:
The dashed segment a map draws between the two fixes either side of a **Dropout**, labelled with the gap's own duration. Ringing **Frozen** rows is necessary and not sufficient — a frozen run repeats one position, so 815 frozen rows on one distance race produce three rings that stack into a pixel — and an ordinary line across the gap asserts a course the recording never recorded. Extends ADR 0014's obligation on every map view in Layline. See ADR 0033.
_Avoid_: Interpolated track, estimated path, gap fill (nothing is filled in; the gap is labelled)

### Data Structures

**Wind History**:
Time-series of wind measurements from a buoy. NDBC provides 10-minute interval readings (up to 72 hours). Each point: `{ timestamp, spd, dir }`, plus `gust`/`waveHeight`/`wavePeriod`/`waveDir` where the station's own **Station Capability** supports them — present and nullable per reading, never fabricated when a given moment has no reading. timestamp is ISO 8601 format. UI components filter to needed time ranges (last hour, last 6h, last 72h, etc.) and calculate relative time offsets at render time to prevent timestamp drift.

## Relationships

- A **Boat Setup** comprises five artifacts: a **Polar**, a **Crossover Chart**, a **Rig Tune**, an **Instrument Calibration**, and a **Device Inventory**
- Each **Boat Setup** artifact has many **Versions**; each **Race** points at the four Versions current when it was sailed, or at none of them
- A **Race** holds zero or more **Recordings**; each Recording belongs to exactly one Race, and the Race is the sailor-supplied **Race Window** over them (ADR 0045)
- Every **Recording** on a **Race** was made aboard that boat; another boat's recording of the same race is that boat's own Race, and a boat's Races and Recordings are private to it
- One export *file* may back several **Recordings** — a regatta day is uploaded once per **Race** and annotated differently each time
- Everything on a **Race** except its **Transcription** is **Testimony**, and all of it is editable by **Amendment**; the Transcription never is
- An **Amendment** carries no change reason and no history, unlike a **Boat Setup** **Version**, because nothing points at a **Race**
- An **Amendment** is made in the flow that logs a race, minus its file step; logging a second race from one export is the same flow *with* it
- A **Race Window** may reach past the end of its **Recording** — that means the recording dropped out, and it is stated on the race page, never refused
- Deleting a **Race** takes its **Annotations**, its **Transcription** and its stored bytes with it; a failed deletion leaves stored bytes behind rather than a **Race** whose bytes are gone
- Deleting a **Race** deletes all its **Recordings** with it; deleting one Recording leaves the Race standing, even when it was the last; no **Annotation** can ever destroy a **Transcription**
- The **Sweeper** removes only stored bytes no **Recording** claims, so a **Race** can never lose its file to one
- A **Recording** is stored as a **Transcription** — complete and verbatim — and every other view of it is computed, never stored back
- A **Recording** comprises many **Recording Rows**; each column of a Row has one **Provenance**, fixed by the export format
- A **Race** carries **Sail Configurations** and **Sea State** as **Annotations**, resolved onto **Recording Rows** by time on read
- An **MCP Tool** reads as the **Account** that called it, under the same row-level security as a screen, and computes its figures with that screen's own functions
- An **Annotation** lives on the **Race**, never on a **Recording Row**; correcting one edits one entry, not hundreds of rows
- A **Recording Row** that is not **Water-Referenced** has no honest true wind; it is shown as different, not as a caveat
- **Row Quality** is computed over the whole **Transcription** and then filtered to the **Race** window, so a **Dropout** that begins before the start is still seen
- A **Frozen** **Recording Row** supports no claim at all; **Not Water-Referenced** and **Low-Speed** are narrower judgements about rows whose values are real
- **Row Quality** says how far a row can be trusted; what the boat was *doing* is a separate axis, and the two never share a field
- **Gap Seconds** is measured between non-**Frozen** rows, so it is defined by **Row Quality** and must be recomputed with it
- A **Maneuver** and a row's **Row Quality** are independent axes computed separately and never merged into one field; only **Frozen** ever gates a **Maneuver Window**, because there is no real heading to flip there
- **Countable** composes **Row Quality** and **Maneuver Window**: a row fails it for any of three independent reasons — **Frozen**, **Low-Speed**, or inside a **Maneuver Window** — checked together as one test (ADR 0025)
- A **Race Track Heatmap** draws every **Recording Row** and colours only the **Countable** ones, so *why* a row is excluded has to reach the renderer as a distinct state rather than as a missing number: three exclusions draw three different ways, a **Dropout** is both ringed and bridged, and a **Filler-Anchored** row is coloured like any other but distinctly marked, since it is not excluded at all (ADR 0033, ADR 0036)
- **Polar Efficiency**, **VMG Efficiency**, the **Sail Selection Screen**'s percent-of-target, and every Instrument Tuning check read only **Countable** rows; the per-Race GPS-track heatmap renders a non-Countable point too, since it is a track and not an average, but styles it as a distinct excluded state rather than by its own percent-of-target (ADR 0025)
- An **Analysis Filter** matching a row and that row being **Countable** are independent questions: a row can match every selected bucket and still be excluded from a number if it is not Countable (ADR 0026)
- A **Measured Offset** is computed from a **Race** and displayed; it is never written into a **Transcription** or into an **Instrument Calibration**
- A **Crossover Chart** carries its own **Sail Definitions**, in the same Version: a cell names one, every cell must resolve to one, and a Sail Definition need not appear in any cell — so no cell can resolve against a list it was not authored against
- A **Crossover Chart** **Version** is uploaded as two files in one action — the grid and the definitions — and the grid file's name and hash are the Version's own columns while the definitions file's live inside the payload, because a second file is not machinery every artifact shares (ADR 0022)
- A **Sail Configuration** names one **Sail Definition** of the **Crossover Chart** **Version** its **Race** points at, and the database holds it to that Version — there is one sail vocabulary and it is the chart's (ADR 0023)
- A **Sail Configuration** is what was flown; a **Crossover Chart** says what was suggested — the two are compared, never conflated
- **Cell Agreement** is that comparison counted over one cell's **Countable** rows; a cell can hold agreeing and differing rows at once, and 38 of this archive's do (ADR 0030)
- **Target Speed** is computed from the **Polar**, never read from a **Recording**
- **Polar Efficiency** compares boat speed against **Target Speed** at the angle sailed; **VMG Efficiency** compares **VMG** against **Target VMG** and judges the angle itself
- **Target Speed** depends on both true wind angle and true wind speed; **Target VMG** depends on wind speed alone
- A **Sail Configuration** says at least one of two things — a **Sail Definition** or a note — and a **Race** with no **Crossover Chart** **Version** can hold none at all
- A **Rig Tune** has one row per **Wind Band**; each row holds a **Turnbuckle Gap** and a **Turns From Base** for every **Shroud Position**, port and starboard
- Exactly one **Wind Band** in a **Rig Tune** is the **Base Tune**; its **Turnbuckle Gaps** are absolute and every other band's **Turns From Base** counts from it
- **Wind Bands** are contiguous and the top one is open-ended, so every wind speed falls in exactly one band
- Changing the **Base Tune**'s **Turnbuckle Gaps** marks every other band's Gaps stale; their **Turns From Base** are unaffected
- A **Race** points at the **Rig Tune** Version in force when it was sailed and records which **Wind Band** the boat was set to, or at neither — the archived races predate any Version
- The **Wind Band** a **Race** was set to is what the crew chose, never derived from the **Recording**'s own wind; the gap between the two is a finding, not an ingest error
- A **Calibration Event** records a human action; a **Measured Offset** is derived from a **Race** — neither produces the other
- An **Instrument Calibration** holds one multiplier and one **Programmed Offset** per **Calibration Channel**; a **Calibration Event** names the Channels it was performed on and holds no numbers at all
- The **Calibration Log** is a view over **Calibration Events** and **Instrument Calibration** Versions; the current Version answers what the boat is set to, and the Log never does
- A **Race** points at the **Instrument Calibration** Version in force when it was sailed, or at none — an unrecorded calibration is left empty rather than guessed
- A **Programmed Offset** is what a person put into the instrument; a **Measured Offset** is what the data says is left over
- A **Calibration Era** is bounded only by **Calibration Log** entries, never by a step Layline noticed in the data; with no entries there is one Era
- An **Apparent Wind Asymmetry** is not a **Measured Offset** and is never displayed as one — it cannot be isolated to the `AWA` **Calibration Channel**
- The **Instrument Tuning Screen** reports figures, a coverage verdict and, for `STW`, a **Recalibration Verdict**; it never drafts a correction — no line's slope or intercept and no percentage is printed, and neither a swing nor an upwind/downwind pair is two candidate corrections — and no figure on it is pooled across a **Calibration Era** boundary (ADR 0034, ADR 0035, ADR 0041)
- A **Wind Rose** displays **Buoy** observations; a **Polar** describes the boat — they share no data
- A Guest sees no **Boat Setup** and no **Race**; a **Profile** with `role` `admin` may write them
- A **Guest** can use all dashboard and weather features without a **Profile**
- A **Profile** is created by a trigger whenever an account is, whatever made the account
- A **Profile** has exactly one **Role**, `admin` or `viewer`, and never null
- **Identity Linking** attaches a Google identity to the row the owner created, matching on email address
- The **Auth Sheet** opens over any screen, from the drawer's account block, from a **Locked Entry**'s "Sign in", or from a screen's own Sign in such as Settings' Integrations rows (ADR 0018, LAY-191); it does not navigate to a separate route
- A **Locked Entry** has no screen behind it; a **Guest** who asks for one of its routes is redirected to the dashboard with the sheet open and the route remembered
- `/auth/callback` is the only dedicated auth route; there is no recovery route, because there is no credential to recover
- `/auth/callback` **renders as well as redirects**: it shows the **Refused Stranger** screen rather than sending a reason back to the **Auth Sheet** (ADR 0021)
- `/auth/callback` reads the refusal on the server and completes a `?code=` in the **browser** — a page render cannot write a session cookie (ADR 0021, amended by LAY-126)
- An **Account** exists only if the owner made one, and enters only through Google — losing the Google account loses the **Profile** with it
- A **Buoy** is a type of **Data Source**
- A **Weather Model** is a type of **Data Source**
- Each **Buoy** has one **Data Source Status** at any given time
- Each **Weather Model Result** has one **Data Source Status** at any given time
- **CHII2** is always operational (never seasonally offline)
- **Purdue Buoy** is seasonal (May-October only)
- **Live Fetch** ignores cache, **Cached Fetch** respects cache TTL
- **Staleness** determines **Data Source Status** (online → recent → stale → offline)
- **Station Card** has collapsed (dashboard) and expanded (Wind Data page) states
- **Wind History** provides 10-minute interval data that UI components filter by time range
- **Speed Trend** calculated from filtered **Wind History** (20min avg vs 2h avg)
- **Veering** is positive direction delta, **Backing** is negative direction delta
- **Summary Bar** only averages wind from **Online** stations (excludes recent/stale/offline)
- Each **Weather Model** has a **Forecast Horizon** (HRRR: 48h, GFS: 384h, ECMWF: 240h)
- Each **Weather Model** has **Model Run Times** (HRRR: hourly, GFS: 6h, ECMWF: 12h)
- **Weather Model Result** contains multiple **Forecast Points** (one per timestamp)
- All **Weather Model Results** use the same **Forecast Location** (COLYC Race Circle)
- **Forecast Points** with null wind speed or direction are filtered out (data quality enforcement)
- A **Target Time** is optional and sailor-set; with none set, Layline shows **Current Conditions**
- A **Target Time** selects one **Forecast Point** per **Weather Model** for emphasis; it never filters the others out
- **Current Conditions** come from **Buoys**; a **Target Time** is served by **Weather Models**

## Example dialogue

> **Dev:** "When CHII2 is marked as **Recent**, can we still display it?"
> **Domain expert:** "Yes — **Recent** means the data is 2-30 minutes old, which is still useful for race prep. Just show the timestamp so sailors know it's not brand new."

> **Dev:** "Should we treat **Purdue Buoy** being **Offline** in November as an error?"
> **Domain expert:** "No — that's expected. Mark it **Offline** with a note that it's seasonal. **Error** is for unexpected failures."

> **Dev:** "What's the difference between **Live Fetch** and **Cached Fetch**?"
> **Domain expert:** "**Cached Fetch** is for the dashboard where 10-minute-old data is fine (NDBC updates every 10 minutes anyway). **Live Fetch** is for the dedicated buoy page where someone's actively monitoring conditions before heading out — they want the absolute latest."

> **Dev:** "The wind direction changed from 230° to 250°. Is that **veering** or **backing**?"
> **Domain expert:** "That's **veering** — clockwise rotation. If it went from 250° to 230°, that would be **backing**."

> **Dev:** "Should the **Summary Bar** include **Recent** stations in the average wind calculation?"
> **Domain expert:** "No — only average **Online** stations. If data is older than 15 minutes, it's not representative of current conditions."

> **Dev:** "What's a good **Gust Factor** threshold for showing a warning?"
> **Domain expert:** "Above 30% is **puffy** — that's when sailors need to be ready for significant speed variations. Below 15% is **smooth**, easy to manage."

> **Dev:** "The **Recording** already has a target speed column. Why compute **Target Speed** ourselves?"
> **Domain expert:** "Because that column is qtVlm's number, not ours — it was computed inside that software against settings we can't see and can't recover. We recompute from the **Polar** so every race is measured the same way."

> **Dev:** "The crew flew the main alone for two minutes. Which **Sail Definition** is that?"
> **Domain expert:** "If this chart has no entry for it, none — and then you write it down in words. That's what the note is for. What you don't do is invent a way to spell it, because the next thing you'd want is to compare it against the chart, and the chart has never heard of it."

> **Dev:** "We were at 101% **Polar Efficiency** upwind but only 88% **VMG Efficiency**. Is one of them wrong?"
> **Domain expert:** "Both are right — that's the boat going beautifully in the wrong direction. Full speed for the angle you're steering, but you're steering too low to make good progress to windward. If they ever read the same, one of them is broken."

> **Dev:** "We re-measured the **Polar** in July. Does the June race's percentage change?"
> **Domain expert:** "No. That race points at the **Version** that was current in June, and it keeps pointing at it forever."

> **Dev:** "The display has a `+2°` wind angle offset programmed. So the **Measured Offset** for a race should come out near zero?"
> **Domain expert:** "It should come out near zero if the `+2°` was right. The display corrects the reading before the recording is written, so what you measure afterwards is whatever is *still* wrong — the leftover. If it reads 3°, the boat needs 3° more, not 3° instead of the 2°."

> **Dev:** "The **Base Tune** is one of the heavy bands? I assumed base meant the middle of the range."
> **Domain expert:** "It means the tune we actually set and leave in. We tune for the Mac — three days offshore, heavy-ish all round — and that's the rig for most of the season. Everything else is easing off it, so the light-air band is the furthest from base, not the closest."

> **Dev:** "If we store **Turns From Base** and the **Turnbuckle Gap** for the same band, isn't one of them redundant?"
> **Domain expert:** "No, they're for different moments. Turns are how I re-gear at the dock in five minutes with a spanner. The gap is how I put it back where it belongs when something's come loose and I don't trust anything — that's when the caliper comes out. Both are the spec. If they ever disagree, somebody miscounted, and I'd want to know."

> **Dev:** "We re-measured the **Base Tune** in July. The other bands' gaps are still on file — are they still good?"
> **Domain expert:** "No, and that's the trap. The turns are still right — light air is still a turn and a half looser than base, whatever base is. But every millimetre figure I wrote down for the other bands was measured against the old base, so they're all wrong until I go and measure them again."

> **Dev:** "The recording has an apparent wind angle column, so we can show what the masthead saw?"
> **Domain expert:** "No — that column is qtVlm working backwards from true wind and boat speed. The masthead reading is the one thing you'd actually want and the export throws it away. Label it derived or somebody will trust it over the instrument."

> **Dev:** "Three of the recording's columns are just arithmetic on columns we already store. Do we need to copy them?"
> **Domain expert:** "Copy the whole file. The moment you start deciding which columns are redundant, somebody's going to meet one that's *nearly* redundant and guess. 'The file is in the database' is a thing you can test."

> **Dev:** "The compass was reading 4° off for those June races. Should we store a corrected wind direction alongside the recorded one?"
> **Domain expert:** "Store nothing corrected. That's the exact mistake qtVlm made — it couldn't tell compass error from current, so it called the difference current, and now there's a knot and a half of imaginary Lake Michigan flow baked into two columns nobody was looking at. Show me the 4° as a **Measured Offset** and leave the recording alone."

## Flagged ambiguities

- "real-time" was used to mean both "no cache" and "frequently updated data" — resolved: use **Live Fetch** for uncached requests, describe update frequency separately (e.g., "CHII2 updates every 10 minutes").
- "offline" could mean "seasonal" (expected) or "error" (unexpected) — resolved: **Offline** is a neutral status, context determines if it's expected (Purdue in winter) or concerning (CHII2 in summer).
- "polar" meant both the boat's target-speed table and the dashboard's radial wind display — resolved: **Polar** is the boat's table only; the wind display is the **Wind Rose**. The two share no data and no purpose.
- "regatta" was used for what the data calls a race — resolved: **Race**, always. Layline models one race per **Recording** and no multi-race event, so "regatta" promises a fleet, a series, and results that do not exist here.
- A **Recording**'s `POL` column looks like a target speed and is one — but it is qtVlm's own computation, made against coefficients held in that installation and recorded nowhere in the export. Resolved: Layline ignores it and computes **Target Speed** from the stored **Polar** instead. Do not read `POL` for anything.
- `PRE` in a **Recording** reads like "performance" and is **atmospheric pressure** (and is empty in every row this boat has produced). The percent-of-polar channel qtVlm does have is `PPC`, which is absent from the export entirely. Code treating `PRE` as performance is silently wrong.
- "calibration" meant an action, a number a person programs into the boat, and a number derived from data — resolved into three terms: a **Calibration Event** is the action, a **Programmed Offset** is what was typed into the instrument, and a **Measured Offset** is what the data says is still wrong. Bare "calibration" is avoided, and so is bare "offset".
- A **Calibration Event** on `HDG` changes far more than heading. A **Recording**'s true wind direction is computed from the compass, so a heading error lands in the wind columns too — the archive's recordings from before July 2026 carry roughly 10-12° of it. That propagation is a fixed property of the recording format, documented once in `docs/research/qtvlm-csv-columns.md`, so an Event names only the **Calibration Channel** it was performed on and never lists the columns it goes on to contaminate.
- The navigation software's polar penalties are deliberately **not** stored. They are a pessimistic planning hedge for long offshore races — a tired crew trims less actively — not a description of how the boat sails, so feeding them into **Target Speed** would flatter every result. Worse, tuning a penalty until races read 100% is circular: it calibrates the yardstick to the measurement and destroys the only number that was informative. The honest figure is **Polar Efficiency** against the unpenalised **Polar**, and the penalty is something that goes *out* to the navigation software, never something that comes back in.
- A **Version** is immutable everywhere except an **Instrument Calibration** or **Rig Tune** correction. A Polar or Crossover Chart cannot be edited after minting — an upload can simply be re-uploaded. A calibration Version is different because it is a transcription off a display: left uncorrectable, a mistyped figure would stand permanently as what the boat ran, and every **Race** pointing at it would report against a number that never existed. A Rig Tune was first ruled out on the ground that it is a measurement, and a wrong one is superseded by the right one — true of a rig that moved, but not of a band the owner tuned for and never entered. A recording mistake in a Rig Tune is corrected in place; a changed rig is still a new Version (ADR 0031).
- "wind band" meant three different sets of edges for one boat. The dashboard classifies conditions at 0-8 / 9-15 / 16-22 / 23+ knots (`lib/utils/wind.ts`, shipped and used by four components), the mockup's analysis screens classify at ≤9 / ≤14 / 15+ (`classifyBin`), and the rig tune mockup used 0-8 / 9-14 / 15-20 / 21+. Resolved by separating concerns rather than picking a winner: the dashboard classification owns *display*, and a **Wind Band** is data on a **Rig Tune** Version, entered from whichever tuning guide the numbers came from. What is forbidden is sharing the *words*: the mockup keyed its rig bands `light` / `base` / `medium` / `heavy`, three of which are also `classifyBin` return values with different ranges — rig `medium` is 15-20 kt, which `classifyBin` calls `heavy`, and 9-14 kt has no `classifyBin` key at all. Indexing a tune by a classification result compiles and returns the wrong rig.
- "rig" meant both the boat's standing rigging and the trim advice on the dashboard. `RigRecommendation.tsx` renders a card headed "Rig setup" carrying backstay, cunningham and outhaul — which are running rigging, adjusted continuously while sailing, and generated per forecast. A **Rig Tune** is standing rigging, measured on the dock, and versioned. Resolved: "Rig Tune" is the artifact and "Rig setup" is not a phrase Layline uses; that card is trim and is renamed accordingly. It is currently hidden, so the rename is deferred rather than dropped.
- The boat's own tuning guide makes the **headstay** its dominant per-band adjustment — North's card swings it -6 to +12 turns where `V1` moves -1 to +1 — and a **Rig Tune** does not record it at all. This is deliberate, not an oversight: the headstay turnbuckle is not easily reachable on Handsome Pete, so the crew shifts gears on the shrouds alone, which is itself published practice (Doyle's guide for the sister boat prints `N/A` in its head stay column for every band). The consequence to understand is that the remaining per-band spread is only about one to three turns, so a **Rig Tune**'s value rests as much on its notes and on the per-race band record as on the numbers.
- Headstay *sag* has no target and no field, in any unit. No tuning guide in this family publishes one, and on a swept-spreader fractional rig it is governed dynamically by the backstay and statically by `D1` and `D2` stiffness — not, as is easy to assume, by cap shroud tension, whose published job is side bend. Nothing should be built expecting a sag or headstay-tension number to validate against.
- A **Rig Tune** looked like a file and is not one. The mockup gave it a filename (`Wayward_Wind.rig`), a Download action and an Upload action, for an artifact that has never existed as a file for this boat and is typed in by hand. Resolved: no filename, no upload, no download. It keeps its row alongside the uploaded artifacts, showing only its Version and date.
- Sail configurations were spelled three ways — `Main + Jib 1` in the design, `main+jib-1` in the analysis pipeline, `[main, jib-1]` in the annotations. Resolved: a **Sail Configuration** is the set of sails flown plus a reef state; the numbered form belongs to **Sail Definitions** and is the **Crossover Chart**'s identifier, not Layline's. The two schemes cannot express each other — the numbered list has no entry for mainsail alone (which was flown), and the set-based annotations have no reef token (though reefed entries cover a large share of the chart). **Superseded**: "the two schemes cannot express each other" was the observation that eventually killed the set-based one — see the one-vocabulary entry below.
- The sail previously annotated `reaching-spin` is the **`A3`**, and that is its name from now on. The old annotations and two **Sail Definition** labels ("Main + Reaching Spin", "Reef + Reaching Spin") use the old word. Since nothing outside Layline reads those files, the **Sail Definitions** are authored correctly at seed time as **v1** — Layline's version history starts with the right names rather than recording a correction to a name it never used.
- A **Crossover Chart** and its **Sail Definitions** were two artifacts, versioned independently, and that pairing was unsound. A **Race** froze a pointer to each, so it could point at chart v1 alongside definitions v2 — a combination that never existed on the boat, in which a cell resolves to a different sail than the one it was authored for, or to nothing. Resolved by collapsing them into one artifact rather than by adding a rule nobody could enforce: the numbered list is the chart's own identifier scheme and has no meaning apart from it. **Boat Setup** therefore has four artifacts and a **Race** freezes four pointers. See ADR 0012.
- The sails aboard the boat had no name of their own and no home. `main` / `jib-1` / `A2` is neither a **Sail Definition** (which is a **Crossover Chart**'s numbering) nor a **Sail Configuration** (which is a set of them plus a reef state) — it is a third thing, and every list of it was previously written inline wherever it was needed. Resolved as the **Sail Inventory**, one named **Sail** per row on the boat, which is what makes the `reaching-spin` → `A3` rename a single correction instead of a text rewrite across every annotation that mentions it. **Superseded by ADR 0023**: the third thing was the mistake, not the missing home for it — see the entry below.
- Two sail vocabularies were one too many. A **Sail Configuration** was a set of **Sails** from a boat-wide **Sail Inventory** plus a **Reef State**; a **Sail Definition** was a **Crossover Chart**'s own numbering; and the log entries above declared, twice, that the two never resolve into each other. That was true and it was fatal, because the single question the Crossover Chart exists to answer — *did we carry what the chart called for?* — is a comparison between them. Every proposal to bridge it (a mapping table, a Layline slug per Definition, matching on label text) put a hand-maintained translation between the sailor and the answer, with its own drift. Resolved by deleting the **Sail Inventory** and keeping the chart's: a Configuration names one **Sail Definition** of the **Version** its **Race** points at, reefing included because the chart's labels already say it, plus a note for what the chart has no word for. There is nothing left to resolve *across*, and the comparison is a lookup in the same list. It cost the archive's existing sail annotations, which are re-entered by hand rather than machine-translated — a set of sails cannot become a Definition without inventing the translation. See ADR 0023.
- **Polar Efficiency** and **VMG Efficiency** are different numbers and must never be shown as one. Polar Efficiency compares boat speed against the target *for the angle being sailed*, so it rewards a well-trimmed boat sailing the wrong course. VMG Efficiency compares progress against the best the boat could theoretically make, so it penalises the bad angle. A boat pinching or sailing too low can read high on the first and low on the second at the same instant — that gap is the useful signal, and collapsing the two into "percent of polar" destroys it.
- **Polar Efficiency**'s numerator is not yet decided. Speed through the water is the dimensionally correct choice, because the **Polar** is a through-water target — but that is the uncalibrated paddlewheel, whose calibration is known to vary between sessions. Speed over ground is trustworthy but measures a different quantity against a through-water target, which is wrong in any current. A related trap: recordings with a blank through-water speed also have their *wind* columns computed from GPS, so those rows change meaning in two ways at once. **Resolved: `SOG`.** The paddlewheel-vs-SOG divergence check (ADR 0027) measured a real, speed-dependent bias in `STW` on this boat — roughly a 2% underread around 4-5kt widening to roughly 10% by 9-10kt — while Lake Michigan's current is negligible for this venue, so `SOG`'s one theoretical weakness against a through-water target barely applies here and `STW`'s practical, session-varying flaw does. A boat or venue with meaningful current would have a stated reason to revisit this rather than a silent default to fight. Refined by ADR 0034: over **Countable** rows alone the gap is U-shaped rather than steadily widening — about +0.45 kt at 2-3 kt, near zero at 4-6 kt, +0.3 to +0.5 kt at 8-9 kt — and the slope of a fitted line depends on the method (0.94 regressing `SOG` on `STW`, 0.98 fitted orthogonally, 1.02 the other way round), so the screen fits orthogonally by default and says so. The numerator decision stands.
- **Neither efficiency figure means anything below about 45° true wind angle** *for the polar-table display rule, which hides rows wholesale and is unaffected by what follows.* The **Polar**'s 30° and 35° rows are manufactured filler rather than measurements — row 35 is exactly twice row 30 in every column — so a boat pinching at 28° computes to roughly 480% of target on that rule. **Refined: the angle is detected per file, never written down.** `polarSuppression()` reading this boat's own certificate answers **52°**, not 45; "about 45" is a fact about two example files that happen to agree, and a screen carrying the constant mislabels 37 rows in a 258-row race.
- **Resolved, as LAY-150 (ADR 0036): the scoring path reads per-cell, not per-row, and never suppresses a row that actually happened.** `polarSuppression()`'s single scalar is right for the table and wrong for scoring: this certificate's filler ramp stops at a different row in every wind-speed column (real from 40° above 10 kt, from 45° at 6–8 kt, only from 52° at 4 kt), so the scalar floor was discarding six real cells at 40° and eight at 45° and suppressing the boat's best upwind angle in every condition it sails in. A row's Target Speed is now scored by its own bilinear bracket; any one filler corner marks the result **Filler-Anchored** rather than withholding it, and every consumer — **Polar Efficiency**, the **Race Track Heatmap**, the **Sail Selection Screen** — shows the computed figure with that flag instead of a dash or an uncoloured hairline. A race or season aggregate is a ratio of sums over the window, never a mean of per-row percentages, so a handful of Filler-Anchored rows cannot dominate a number nobody can see the rows behind. **Target VMG carries its own, broader caveat**: because beat/gybe angle moves with wind speed and a rectangular Polar grid cannot hold a moving optimum, Target VMG is always an estimate of the certificate's true optimum, never a reproduction of it — verified true even for a grid built directly from the certificate's own stated figures, where several wind speeds' true optimum sits closer to a neighboring angle than the certificate's own published precision can distinguish. Layline states no point beat or gybe angle, from any Polar, ever. The polar-table display rule is untouched and keeps the scalar floor, which remains correct for its job.
- The **Crossover Chart**'s TWS axis looked hand-edited — a `25` sitting between `24` and `30` while every other step is 2 kt — and was flagged as possibly a data-entry artifact (LAY-86). Resolved: it is genuine. qtVlm's own documented example and a second vendor's published template both show irregular TWS steps are normal usage, and on this boat's own chart the `25` column differs from its `24` neighbor in 6 of 26 rows and from `30` in 18 of 26 — it is where the A2 gets retired for a reaching spinnaker before everything collapses to Reef+Jib3 by 30 kt. See `docs/research/orc-polar-file-formats.md` and ADR 0028.
- The **Polar** and **Crossover Chart** don't share a TWS axis (this boat: `[4,6,8,10,12,14,16,20,24]` vs `[4,6,8,10,12,14,16,18,20,22,24,25,30]`), and any analysis reading both — most directly, coloring a Sail Selection Chart cell by percent of **Target Speed** — needs a rule for querying one at a TWS the other doesn't define. Resolved: never resample one grid onto the other's axis. Query each independently at a row's own real TWS — bilinear interpolation on the Polar (continuous), floor lookup on the Crossover Chart (categorical thresholds) — and treat a query outside either grid's covered range as missing, never extrapolated. See ADR 0028.
- The **Analysis Filter**'s "when" dimension and a **Calibration Era** are two controls over one axis, and on the **Instrument Tuning Screen** they conflict: a month chip can span an era boundary, and the figure it produces is two instrument configurations averaged together without saying so. Resolved: that screen has no "when" chip at all. The Era is its structure, and structure is not a filter dimension. Elsewhere — Polar performance, the **Sail Selection Screen** — "when" is unaffected, because nothing there is era-sensitive. See ADR 0029 and ADR 0032.
- **Boat performance**'s "This season" rail (once its Overall tab) now holds two rows beginning "Instrument …" that mean unrelated things: the existing **Instrument Calibration** row opens a *file* of numbers somebody typed in, and the new **Instrument Tuning Screen** row opens a *season of measurements*. Both carry amber pills. Unresolved, and it belongs to whoever owns that rail rather than to either screen — LAY-147's prototype deliberately left the collision visible instead of renaming one row in passing.
- **Sea State** is not the Douglas scale. NOAA marine forecasts carry formal numeric sea state; Layline's four named bands are what a sailor can honestly report from the rail. Never join the two as if they were the same vocabulary.
- A **Polar**'s wind-speed axis is defined at 10 m above the water. **CHII2** measures at 85 ft (~26 m), where wind runs 20-30% stronger. Feeding a CHII2 reading into a Polar lookup overstates **Target Speed** by roughly that margin.
- "race time" was used to mean both a fixed weekly moment (Wednesday 7:00 PM) and "whenever the user cares about" — resolved: **Target Time**, always optional and always sailor-set. Layline assumes no schedule and no fleet. Wednesday-night series racing is one occasion among many (weekend regattas, distance races, or simply watching the lake).
- "raw" cannot be said of instrument data at all. `STW` off the paddlewheel is the only **Measured** channel a **Recording** carries; every wind value is **Computed** by qtVlm using smoothing, a wind-instrument altitude and a solved current, none of which appear in the export, and all of it downstream of the display's own multiplier and **Programmed Offset**. Resolved: the standard is **as recorded, with known provenance** — see ADR 0008. Do not write "raw" of a recording, and do not read the founding principle's "store measurements exactly as received" as a claim that a raw wind measurement exists to store.
- **Provenance** is not a two-way raw/derived split. A third class exists that is neither: an **Annotation** is **Testimony** — a sailor's memory, typed in at upload — and it is neither measured nor computed. Treating it as data of the same kind as `TWS` invites the two mistakes of writing it onto **Recording Rows** and of stamping it with a `source: auto | manual` field that distinguishes nothing.
- `TWA` and `TWA (calc)` name the same quantity and disagree. `TWA` is what the instrument chain produced; `TWA (calc)` is `wrap(TWD − CTW)` and carries the fluxgate's deviation with it. They differ in *sign* on 19 of 5,344 rows, with outliers to 158°, and tack detection reads that sign. Resolved: plain `TWA` is authoritative, `TWA (calc)` is stored by the **Transcription** and read by nothing.
- "clean" was used for two different acts. Copying the file into the database is a **Transcription** and is lossless by definition; marking rows low-speed or in-maneuver, choosing an `SOG_THRESHOLD`, suppressing angles below 45° — that is cleaning, it encodes judgement calls not yet settled, and it produces a computed view. Resolved: nothing cleaned is stored on a Transcription. The prior art's `cleaned-recordings/` conflated the two and lost data twice over — 2,249 rows deleted, and every `ALARM` value silently emptied by a pandas default nobody chose. Cleaning itself is not deferred, though: **Row Quality** and **Gap Seconds** are computed at read from the first release, because a **Dropout** makes a recording actively misleading rather than merely unrefined.
- "stale" means two unrelated things, and only one of them is Layline's. Cached weather 30-120 minutes old is **Stale** (a **Data Source Status**, on screen today). A **Recording Row** whose feed had died is **Frozen**, inside a **Dropout**. The prior art marks the latter `stale` in its `STATUS` column, and that word must not be carried across: both conditions can be rendered in the same session, and one is about how old a fetch is while the other is about whether a number was ever measured.
- One column cannot hold both how much a row is worth and what the boat was doing. The prior art's `STATUS` carries `valid` / `stale` / `low-speed` / `tack` / `gybe` in a single field, so a row that is both slow and mid-tack keeps only whichever marker was assigned last — measured at 34 rows across 5 recordings, and they are exactly the rows a tack-cost comparison wants. Resolved: **Row Quality** is one axis and the maneuver a row sits in is another, computed independently. The prior art is not wrong to collapse them, it is writing a CSV; Layline is not, and should not inherit the constraint.
- A **Dropout** is not caught by a speed gate, and a speed gate is not caught by a **Dropout** check. 855 of the archive's 869 frozen rows sit at `SOG` of 2 knots or more — the feed latched at a sailing speed — so **Low-Speed** flags almost none of them. Nor can the pure-function **Water-Referenced** column stand in: it agrees on most frozen rows only by accident, misses the frozen-but-live ones entirely, and undercounts the start of every dropout block by one row. The three states are genuinely three tests.
- "Frozen" was read two ways about a **Race**'s **Version** pointers. It means the pointer does not follow the current **Version** — a June race never silently starts reporting against July's polar — and not that a person cannot change it. The pointers are nullable so seeding does not backdate a guess, which means somebody fills one in later when they remember; that is an **Amendment**, and it is the one most likely to happen while seeding the archive. See ADR 0010.
- An empty **Annotation** list is not a gap to fill. Six of the archive's thirteen recordings have no sail or sea-state record at all — the same six on both kinds, so annotation is all-or-nothing per race — and that means the sailor does not remember the race. So no default is offered and no chip is pre-selected — the mockup pre-selects by index, which would record for those six races that the boat started on main and jib-1 in slight chop, which nobody said. Same failure as `wind_direction ?? 0`.
- A qtVlm **Recording**'s timestamps carry no timezone. The `Date` column has no offset. The zone is a qtVlm user setting (manual p. 43) that the file does not record. The archive shows local Chicago time from the laptop's own clock, not GPS time: the stamps keep advancing through a 73-minute dead feed. This was first resolved by keeping the **Race Window** naive. That was superseded by ADR 0048: the window is stored in UTC, and the zone becomes the Recording's own **Recording Zone**, stated, amendable and applied only when read. A conversion made with a *guessed* zone could still silently move a boundary, which is why the zone is Testimony and never a hidden constant.
- A missing wind direction is not north. `services/buoys/ndbc.ts:395` renders `wind_direction ?? 0` and plots the result as a real observation; the same file discards source units on conversion and rounds before caching, under fields commented `// knots (raw, unmodified)`. These are named as pre-existing debt in ADR 0008 and are not precedent for anything.
- "**Seed**" is retired, and there is no seeding step. The word crept in for the act of getting the existing archive into Layline, and it carries two implications the boat owner has repeatedly had to deny: that a program does it, and that it is part of building. Neither is true — the owner enters every configuration and every race **by hand through the finished UI, after it is built, as ordinary use.** So there is no migration script, no importer, no backfill, and **no race count in any specification**; the thirteen recordings are *evidence* that the upload gates and the schema hold, never a checklist or an acceptance test. What survives untouched is every decision reasoned from *a person typing the archive in from memory* — nullable **Version** pointers so nothing backdates a guess, no pre-selected **Annotation** chip, upload gates tolerant of real hand-written windows — because that person is precisely who does this. Read "at seed time" in ADR 0005, 0007, 0009, 0010, 0012 and `docs/design-docs/race-archive-schema.md` as "when the owner first enters the archive by hand"; their reasoning is unaffected and they are dated records, so they are not rewritten. The one legitimate survivor of the word is a **database** seed: `boats` and the four `boat_setup_artifacts` rows are reference data inserted by migration, which is a different act entirely. (`sails` was a third such table and is gone — ADR 0023 leaves sail names nowhere but a **Crossover Chart** **Version**'s payload, which is uploaded, not seeded.)
- A matched cell was a **dot**, and a cell has five states. The mockup's **Sail Selection Screen** marks a cell that has race data and says nothing else: it cannot distinguish 4 rows from one **Race** from 90 rows across seven, and it has nowhere to put a cell that holds rows and still has no **Target Speed**. Measured on this boat's own two artifacts: of 338 cells, 150 hold **Countable** rows, **74 can never hold a percent of target** (35° and 40° are below the **Polar**'s first measured angle, 25 kt and 30 kt are past its last, and ADR 0028 forbids extrapolating either way), and **11 hold rows with no computable target anyway**. Resolved as five states, none of which is a fabricated zero, plus a ghost for a cell an **Analysis Filter** emptied. See ADR 0030. **The 74 is superseded at 52, as the shipped screen measures it (LAY-158):** ADR 0036 made trust per-cell, so the 35° and 40° rows carry a shown, **Filler-Anchored** percent rather than a dash, and what can never hold a figure is the two wind-speed columns alone — 26 angles × the 25 kt and 30 kt columns, which the certificate structurally cannot reach past 24 kt. ADR 0030 already carries that amendment in writing; `services/analysis/__tests__/archive-sail-selection.test.ts` pins the 52.
- Mainsail alone looked like it would force a **Crossover Chart** vocabulary entry, and it does not — at least not from this screen. ADR 0029 gave "sail used" a third state (*Note only*) for the 26 Aug Race's mainsail-alone **Sail Configuration**, and the map expected the **Sail Selection Screen** to settle whether the chart should mint a **Sail Definition** for it, that being "the screen where an unnameable sail actually has to be plotted". It is not plotted: the four rows carrying it sit at **TWS 3.0–3.6 kt**, below the chart's own first column, so they have no floor, no recommendation and no cell. The screen still reserves an `Off-chart` **Cell Agreement** state for the day a boat sails mainsail alone in raceable wind, and that state is never counted as disagreement. The vocabulary question stays open and belongs to ADR 0023's domain, not to this screen.
- One artifact arriving as two files had nowhere to record the second file's provenance. `boat_setup_versions` carries one `filename` and one `content_sha256`, added when a file-backed **Version** meant one file, and a **Crossover Chart** upload brings two whose bytes are both retained and both downloadable. Resolved in the payload rather than in the schema: the grid file keeps the Version's columns, and the definitions file's format, name and hash sit under `source.definitions`, beside the definitions those bytes were read into. A second pair of columns would be null on every **Polar**, **Rig Tune** and **Instrument Calibration** row, and a side table reintroduces what ADR 0011 removed. Consequences worth knowing: both files share the Storage prefix `boat-setup/crossover_chart/{version_id}/`, so an upload of two identically named files is **refused** rather than allowed to overwrite one with the other; the download route takes `?file=definitions` to reach the second half; and a **Version** list row can only name the grid file, because a summary deliberately carries no payload. See ADR 0022.
