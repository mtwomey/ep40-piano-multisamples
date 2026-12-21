# EP-40 Upright Piano: Meta Piano

A one-pad, full-keyboard upright-piano multisample for the Teenage Engineering **EP-40 Riddim**. It has 8 zones and is stereo.

## Source and attribution
- **Library:** **Meta Piano**, from Meta Open Sound.
  - GitHub `facebookincubator/Meta-open-sound`, release `meta-piano-v1.0.0`.
  - An 88-key upright recorded at every note, 4 velocity layers, 48 kHz / 24-bit.
- **Licence:** **CC0 1.0** (public domain dedication). No attribution is legally required.
- **Courtesy credit (optional):**
  > Piano samples: Meta Piano (Meta Open Sound), CC0.
- **Notes used:** velocity layer 3 of 4 (`INSPiano_Vel03_*`) at **F1, C#2, A2, F3, C4, G#4, F#5, F#6**.

## What's in this folder
- **`upright piano.wav`:** **the file to load.** It holds all 8 zones back to back (26,250 Hz, 16-bit stereo, 35.6 s), with the zone map embedded in Teenage Engineering's multisample format (a `TNGE` metadata chunk). Drag it into a slot in TE's EP Sample Tool (or open it in EP-PatchStudio) and it arrives as a ready-mapped multisample. The short file name becomes the sample name (the tool keeps at most 16 characters).
- **`zones/`:** one WAV per zone. Each file name gives the zone's root note and key range. Handy for rebuilding it in EP-PatchStudio or another sampler.
- **`zone-map.json`:** root, key range and frame offsets for each zone, plus the EQ and decay settings applied.

## Zone layout

| Zone | Recording | Plays keys |
|---|---|---|
| 1 | F1 | lowest key to A1 |
| 2 | C#2 | A#1-E2 |
| 3 | A2 | F2-C3 |
| 4 | F3 | C#3-G#3 |
| 5 | C4 | A3-E4 |
| 6 | G#4 | F4-C5 |
| 7 | F#5 | C#5-C6 |
| 8 | F#6 | C#6-top |

## How it was made to sound good on the EP-40
1. **Chose by blind listening.** This library was chosen as the best of 9 upright candidates in a level-matched blind listening test.
2. **Fit the time budget.** The EP-40's "20 s stereo" is really a frame count. At 26.25 kHz that gives 8 zones of about 4.5 s each.
3. **Zone changes on the piano's own breaks.** This library has every key, so all 88 notes were scanned to find where the real instrument's tone naturally shifts between neighbouring keys. The biggest shifts are at A1/A#1, E2/F2, G#3/A3 and C6/C#6, and four of the zone changes sit exactly there, hidden inside changes the piano already makes.
4. **Zones packed where the ear is most sensitive:** about one recording every 7-8 notes through the middle, with the extremes stretched further.
5. **Bad recordings skipped.** A3/A#3 (very quiet, odd stereo) and C#5 (nearly mono) were not used as recordings.
6. **Volume, tone and decay matched,** the same as the grand:
   - Average-level matching.
   - A gentle per-zone treble tilt (±3 dB/octave at most) to even out stretched-up vs stretched-down brightness.
   - A per-zone decay ramp so notes fade consistently across zone changes.
   - Calculated zone-change jumps dropped from 20-36% to 14-20% in brightness, and from up to 65% to at most 26% in decay.
7. **Kept full-range.** For the built-in speaker, use the EP-40's high-pass filter or lower volume rather than thinning the sample.
