# EP-40 Riddim piano multisamples: grand and upright

Two free, full-keyboard **stereo piano multisamples** for the Teenage Engineering **EP-40 Riddim**. Each is one pad, 8 zones, voiced so the zone changes are as smooth as possible.

| Instrument | Load this file | Source | Licence |
|---|---|---|---|
| Grand piano (Steinway Model D) | `Grand Piano (bitKlavier Steinway D)/grand piano.wav` | bitKlavier Grand Piano Sample Library, binaural mics | CC BY 4.0 |
| Upright piano | `Upright Piano (Meta Piano)/upright piano.wav` | Meta Piano (Meta Open Sound) | CC0 |

## ▶ Listen first (plays in your browser, one click)

| | |
|---|---|
| 🎹 **Grand piano**: Mozart, *Rondo alla Turca* (excerpt) | [**▶ Play**](https://cdn.jsdelivr.net/gh/mtwomey/ep40-piano-multisamples@50018d68c2cd/demos/grand%20piano%20demo.mp3) |
| 🎹 **Upright piano**: Scott Joplin, *Maple Leaf Rag* (excerpt) | [**▶ Play**](https://cdn.jsdelivr.net/gh/mtwomey/ep40-piano-multisamples@50018d68c2cd/demos/upright%20piano%20demo.mp3) |

**About the demos:** `demos/grand piano demo.mp3` and `demos/upright piano demo.mp3`.
- **Grand:** W. A. Mozart, *Rondo alla Turca* (Piano Sonata K. 331, 3rd movement), opening section.
- **Upright:** Scott Joplin, *Maple Leaf Rag* (1899), first strain.
- **How they were made:** played on an EP-40 Riddim over MIDI and recorded straight from its USB audio output. No processing apart from trimming and normalising.
- **Sources:** both pieces and the note data used are public domain. The scores come from the [Mutopia Project](https://www.mutopiaproject.org/) and are released there as Public Domain. The upright excerpt ends on an added final A-flat chord.

## How to load
1. Connect the EP-40 over USB-C and open TE's **EP Sample Tool**: https://teenage.engineering/apps/ep-sample-tool
2. Drag `grand piano.wav` or `upright piano.wav` onto a free slot. It arrives as a ready-mapped multisample: 8 zones, Key play mode.
3. Assign the slot to a pad and play it in KEYS.

The files are standard WAVs with Teenage Engineering's multisample zone map embedded (`TNGE` chunk). They also open in EP-PatchStudio. Each `zones/` folder holds the 8 individual notes, named by root note and key range, for other samplers.

**Built-in speaker tip:** the samples are full-range. If the EP-40's little speaker buzzes on low-mid chords, use the pad's high-pass filter (about 80-120 Hz) or lower the volume a step.

## What makes them sound good
- **Chosen in blind listening:** about 30 grand and upright libraries were auditioned blind, pitch-checked and level-matched.
- **More zones where the ear cares:** zones are spread more densely through the middle and low-middle, with the extremes stretched further. The grand's lowest zone change sits exactly on the Steinway's own bass-to-tenor string break (E2|F2). The upright's zone changes sit on its measured natural timbre breaks.
- **Bad takes skipped:** dull, near-mono or quiet recordings were screened out.
- **Seams matched:** each zone has its volume (by average level, not peaks), a gentle per-zone tone tilt and a per-zone decay shape matched, so pitch-stretching doesn't make the zone changes jump.
- **Format:** 26.25 kHz / 16-bit stereo. This fits 8 zones of about 4.5 s each inside the EP-40's sample budget. In an A/B listening test against 48 kHz the difference wasn't audible.

Details per instrument are in each folder's README.

## Credits and licence
- **Grand piano samples:** *bitKlavier Grand Piano Sample Library* by **Dan Trueman** (Princeton University), CC BY 4.0, https://archive.org/details/bitKlavierGrand_Binaural_48k24b. Modified: selected notes, trimmed, resampled to 26.25 kHz, and level/EQ/decay-shaped for the EP-40.
- **Upright piano samples:** **Meta Piano** (Meta Open Sound), CC0.
- **This pack:** released under **CC BY 4.0** (see `LICENSE`). When sharing music or derivatives, please credit the grand as above.

Not affiliated with or endorsed by Teenage Engineering, Princeton/bitKlavier, Meta or Steinway & Sons.
