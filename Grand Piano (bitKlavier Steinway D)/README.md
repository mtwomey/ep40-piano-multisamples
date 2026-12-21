# EP-40 Grand Piano: bitKlavier Steinway D (binaural)

A one-pad, full-keyboard concert-grand multisample for the Teenage Engineering **EP-40 Riddim**. It has 8 zones and is stereo.

## Source and attribution
- **Library:** bitKlavier Grand Piano Sample Library, *Binaural* mic image (48 kHz / 24-bit), by **Dan Trueman** (Princeton University).
  - Recorded 13-20 January 2021 on a new Steinway Model D in Taplin Auditorium, Princeton.
  - Download: archive.org item `bitKlavierGrand_Binaural_48k24b`.
- **Licence:** Creative Commons **Attribution 4.0** (CC BY 4.0), https://creativecommons.org/licenses/by/4.0/
- **Required credit, if you share anything made with it:**
  > Piano samples: bitKlavier Grand Piano Sample Library by Dan Trueman, CC BY 4.0. Modified (selected notes, trimmed, resampled to 26.25 kHz, level/EQ/decay-shaped) for the EP-40.
- **Notes used:** velocity layer 10 of 16 (a medium dynamic) at **C2, A2, D#3, A3, D#4, C5, A5, A6**.

## What's in this folder
- **`grand piano.wav`:** **the file to load.** It holds all 8 zones back to back (26,250 Hz, 16-bit stereo, 35.7 s), with the zone map embedded in Teenage Engineering's multisample format (a `TNGE` metadata chunk). Drag it into a slot in TE's EP Sample Tool (or open it in EP-PatchStudio) and it arrives as a ready-mapped multisample. The short file name becomes the sample name (the tool keeps at most 16 characters).
- **`zones/`:** one WAV per zone. Each file name gives the zone's root note and key range. Handy for rebuilding it in EP-PatchStudio or another sampler.
- **`zone-map.json`:** root, key range and frame offsets for each zone, plus the EQ and decay settings applied.

## Zone layout

| Zone | Recording | Plays keys |
|---|---|---|
| 1 | C2 | lowest key to E2 (bass strings) |
| 2 | A2 | F2-C3 |
| 3 | D#3 | C#3-F#3 |
| 4 | A3 | G3-C4 |
| 5 | D#4 | C#4-G4 |
| 6 | C5 | G#4-E5 |
| 7 | A5 | F5-D6 |
| 8 | A6 | D#6-top |

## How it was made to sound good on the EP-40
1. **Chose by blind listening.** This library was chosen from 29 grand and upright candidates in a level-matched blind listening test; the top three grands all turned out to be this same Steinway, recorded from different mic positions.
2. **Fit the time budget.** The EP-40's "20 s stereo" limit is really a frame count. Running at 26.25 kHz gives 8 zones of about 4.5 s each, so every note keeps its attack and early bloom.
3. **Zones packed where the ear is most sensitive.** There is a recording every ~6 notes through the middle, so no key there is stretched more than about 3 notes. The extremes stretch further. An evenly spaced layout makes every zone change obvious.
4. **Zone change on the piano's own break.** A Steinway D's copper-wound bass strings end at E2 and the main string section starts at F2. Putting the bottom zone change exactly there hides it inside a change the real piano already makes.
5. **Bad recordings skipped.** F#3 (dull and nearly mono), C4 (odd stereo) and A4 (quiet) were screened out as recordings.
6. **Volume matched:** each zone was set onto a smooth loudness curve using average level, not peaks. Neighbouring zones differ by less than 1 dB.
7. **Tone matched:** each zone has a gentle treble tilt, at most ±3 dB per octave. This evens out the brightness change caused by pitch-stretching at each zone change.
8. **Decay matched:** each zone has a gentle volume ramp, so notes die away at a consistent rate across zone changes.
9. **Kept full-range.** The built-in speaker can buzz on strong low-mid notes. Use the EP-40's high-pass filter (about 80-120 Hz) or a little less volume, rather than thinning the sample itself.
