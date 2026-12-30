# P-7 CFW for P-6, v2

P-7 is a free, unofficial firmware mod for the Roland P-6, built on stock version 1.02. It adds chords, longer patterns, sidechain and per-pattern sound. Everything else works as in Roland's manual.

> ⚠️ You install it at your own risk and it may void the warranty. It is not affiliated with or endorsed by Roland. Back up your patterns and samples first.

This repository contains only the patcher page. It does not contain Roland's firmware: you need your own copy of the original 1.02 update.

## Contents

- [What's new in v2](#whats-new-in-v2)
- [Install](#install)
- [Chords](#chords)
- [Longer patterns](#longer-patterns)
- [Sidechain](#sidechain)
- [Pads and sound](#pads-and-sound)
- [Export pads one at a time](#export-pads-one-at-a-time)
- [Saving](#saving)
- [Quick reference](#quick-reference)
- [Display messages](#display-messages)

## What's new in v2

- Pads that follow the chords: bass, lead or arpeggio
- Three sidechain shapes
- Volume of each sample pad kept in every pattern
- Export of the pads one at a time
- `LAST` moves between 16, 32 and 64 steps
- The microphone is off when you enter sampling mode
- Lower processor load
- MFX filter without overload, with its own level setting

## Install

1. Download Roland's original 1.02 update for the P-6 and extract `P6_UPD.BIN`.
2. Open the patcher page (`index.html`) in a browser and choose that file. It gives you back the modded `P6_UPD.BIN`. Everything happens on your device; the file is not uploaded.
3. Connect the P-6 to the computer by USB and turn it on while holding **SHIFT**. The display shows `UPd`.
4. Copy the modded `P6_UPD.BIN` to the drive that appears.
5. Eject the P-6 drive on the computer, then press **SHIFT** on the P-6 to start the update.
6. Wait for the update to finish without unplugging anything, then restart.

To update from an earlier version of this mod, start again from Roland's original file.

To go back, install Roland's original 1.02 the same way. If the P-6 does not start, turn it on while holding **SHIFT** and install again.

Please share the patcher page, not the modded file: that one contains Roland's firmware.

## Chords

Hold **KYBD** and press **LO-FI** to turn chord mode on: each key of the keyboard now plays a whole chord with the selected pad. The same combo turns it off again. Pressing **KYBD** alone gives you the normal chromatic keyboard, and chord mode is always off at power-on.

Two notes share one voice, so a four-note chord uses two voices. A new chord on the same pad cuts the previous one. Stereo samples play chords in mono.

### Chord banks

Hold **KYBD** and press a bank button to choose a bank. Press the same button again for its second bank.

| Button | First press | Second press |
| --- | --- | --- |
| **A/E** | A: ninths and extended chords, mostly in C | E: open, colourful voicings |
| **B/F** | B: plain chords in C, with passing chords on the black keys | F: open, darker voicings |
| **C/G** | C: major 7th on every key | G: high, wide voicings |
| **D/H** | D: minor 7th on every key | H: close, tense voicings |

### Make your own chords

1. Hold **KYBD** and press **REC**. The display shows `KEy`.
2. Press the key you want to change. The display shows `notE`.
3. Press up to 6 notes, one at a time. Press a note again to remove it.
4. Press **TIE** to store the chord. The display shows `Sto.`.

To leave without storing, press **KYBD + REC** again.

- **Delete one chord:** in chord mode, hold **KYBD** and its key for 3 seconds (`dEL`). That key then plays single notes.
- **Empty a whole bank:** hold **KYBD** and its bank button for 3 seconds (`dL.` and the bank letter). There is no undo.

### Chords in the sequencer

A step takes the last note or chord you played on that pad, whether you enter steps by hand or record live. A chord takes one of the step's 8 places, however many notes it has.

- Only one pad can have a chord on a given step. A second pad's chord is refused with `FULL`; single notes still fit.
- If you hold a chord while playing the next one on another pad, the new chord takes over from its step.
- Each pattern can hold 24 different chords. Beyond that, each note takes its own place.

### Pads that follow the chords

A pad can play along with the chords of the other pads: the lowest note, the highest note or an arpeggio. It starts and stops with each chord.

1. Hold a sample pad and press **OCT+**. The display shows its current mode, and **ENTER** and **EXIT** blink. ENTER is key C♯ and EXIT is key C.
2. Turn **VALUE** to choose a mode.
3. Press **ENTER** to confirm (`Sto.`) or **EXIT** to leave everything as it was (`End`).

| Mode | What the pad plays |
| --- | --- |
| `OFF` | Nothing by itself (default) |
| `bASS` | The lowest note |
| `LEAd` | The highest note |
| `A.UP` / `A.dn` | An arpeggio going up / down |
| `A.Ud` | An arpeggio going up and down |
| `A.rn` | The notes in random order |

- **Arpeggio speed:** open the mixer (**SHIFT** + key **A**) and go to `A.SPd`, right after `S.ChN`. It runs from `1.4` to `1.32`, with triplets (`t`).
- **Steps:** the pad writes its own steps next to the chords, including chords already in the pattern. They change when the chords change. Notes you enter on that pad yourself stay.
- **After deleting the pad's sequence:** choose the mode again and press **ENTER**, even if it is the one already shown. The steps are written again.
- **Live:** it also works while you play chords on the keyboard. When you record, the steps appear when you let go of the chord.
- **GATE:** choosing a mode turns GATE on for that pad, so its sound ends with the chord. `OFF` leaves GATE on.
- **Limits:** up to 8 pads per pattern can follow. The display shows `FULL` when a step has no free place or all 16 voices are taken; the pad then skips the note.

## Longer patterns

Two neighbouring patterns can be linked into one of up to 128 steps.

1. Press **PATTERN** to open the pattern screen.
2. Hold **PLAY** and press the step buttons of the two patterns, for example 1 and 2.
3. The display shows `LinK`. Do the same again to separate them (`SPLt`).

Both patterns must be next to each other in the same bank of 16. `USEd` means one of them is already linked to another pattern.

A linked pair is selected, played, copied and saved as one pattern. Move through the pages as usual: the display shows the page and the total, such as `P5-8`. Mutes, tempo and pad settings are shared by both halves.

### Pattern length

`LAST` moves between 16, 32 and 64 steps. Patterns with another length keep it until you turn VALUE. Inserting an empty step still makes the pattern one step longer.

### Start from the page on screen

Open the menu (**SHIFT + OCT+**) and choose `PLAy`:

- `StRt`: PLAY starts from the first step, as on the stock P-6.
- `PAGE`: PLAY starts from the page you are looking at.

## Sidechain

Sidechain makes some pads dip in volume each time another pad plays, for example a bass that ducks under the kick.

1. Select the pad and open the mixer (**SHIFT** + key **A**, labelled MIXER).
2. Go to `S.ChN` and choose a value.

| Value | What the pad does |
| --- | --- |
| `OFF` | Nothing (default) |
| `SEnd` | Makes the receiving pads dip whenever it plays |
| `rECv` | Dips whenever a sending pad plays |

Any number of pads can send or receive, including the granular pad. The setting is stored separately in each pattern.

### Sidechain shape

The volume always drops almost to silence; the shape sets how it comes back. Open the menu (**SHIFT + OCT+**), go to `S.SHP`, right after `P.SEt`, and choose one. It applies to every pattern.

| Value | Shape | Back to full after |
| --- | --- | --- |
| `FASt` | Short and tight, for busy rhythms | 0.13 seconds |
| `NorM` | Medium (default) | 0.26 seconds |
| `PuMP` | Slow, smooth rise for a pumping effect | 0.42 seconds |

## Pads and sound

- **Last chop:** on a chopped sample, the sample pad plays the last chop you played instead of the first. Each pattern remembers its own.
- **Poly by default:** every pad starts out polyphonic. If you set a pad to mono, it stays mono after power-off.
- **Delay and reverb into MFX:** both effects pass through the MFX in stereo, so the MFX processes them too.
- **Filter level:** the MFX Filter+Drive has more headroom, so delay and reverb do not overload it. To match its volume to the track, open the menu (**SHIFT + OCT+**), go to `F.LEv`, right after `S.SHP`, and choose from `0` to `-24` dB. The default is `-3`. It applies to every pattern and saves itself.

### Sampling

The microphone is off every time you enter sampling mode, and **DELETE** is lit. Press **DELETE** to turn it on.

### Wavetable scan

Hold a sample pad and press **OCT−** to loop a tiny slice of its sample, like a wavetable oscillator. The display shows `SC.On`.

- Turn **START** to scan through the sample, and use the keyboard to play it in pitch.
- Repeat the combo to turn it off (`SC.OF`).
- The sample itself is never changed, and the scan applies only to the current pattern.

## Export pads one at a time

Export plays the current pattern once for each pad, with that pad alone, so you can record everything in one go and split it on your computer.

1. Open the menu (**SHIFT + OCT+**), go to `EXPt`, right after `F.LEv`, and turn it to `On`.
2. The display shows how many pads will play, such as `P.05`, and **ENTER** and **EXIT** (keys C♯ and C) blink.
3. Start recording on your computer, then press **ENTER**. **EXIT** cancels.

Each pad plays the whole pattern from the first step, followed by 2 bars (32 steps) of silence. The display shows the pad (`A-1`, `GrAn`), and `End` when it is done. **EXIT** or **PLAY** stops it at any time.

- **Where to cut:** every pad takes the same time. With 64 steps at 120 BPM, that is one cut every 12 seconds.
- **Skipped pads:** empty and muted pads.
- **Effects:** recorded as they are set. Turn them off first for a dry sound.
- **Tails:** samples, delay and reverb still sounding at the last beat of the 2 bars are cut. A delay time longer than a quarter note can leave a faint repeat, and tails made by the MFX itself are not cut.
- **Sidechain:** stays active, even when the pad that triggers it is silent.

## Saving

The notes in your patterns are saved only when you use WRITE (**SHIFT + TIE**). The mod's own settings save themselves a few seconds after you stop playback, and the display shows `SAvE`.

> ⚠️ `SAvE` on the display does not mean your notes are saved. Always WRITE before turning the P-6 off.

| What | How it is saved |
| --- | --- |
| Notes, steps and chords in steps | WRITE: `Ptn` (current pattern), `Pt.AL` (all changed patterns) or `ALL` |
| MFX type and settings | WRITE: `EFCt` (effects only) or `ALL` |
| Volume of each sample pad, filter, delay and reverb sends, sidechain, chord-following mode and arpeggio speed | By itself, in each pattern |
| Pattern links, chord banks, last chop, wavetable scan, sidechain shape, filter level | By itself |

### Settings per pattern

Each pattern always keeps its own volume, filter, delay send and reverb send for every sample pad. To do the same with the other sample settings, open the menu (**SHIFT + OCT+**) and set `P.SEt` to `On`.

- `OFF` (default): the other sample settings are shared by all patterns, as on the stock P-6.
- `On`: changes you make to a pad stay in the current pattern.
- To clear a pattern's own settings, hold **KYBD + GATE** for 3 seconds (`PS.CL`). This works only when `P.SEt` is `On`.

### Backup

The P-6's normal USB backup and restore also cover pad volumes, chords, chord banks, links, sidechain, chord-following pads and per-pattern settings. Make a backup before every firmware update.

## Quick reference

| Press | Result |
| --- | --- |
| **KYBD + LO-FI** | Chord mode on or off |
| **KYBD + bank button** | Choose a chord bank |
| **KYBD + bank button**, 3 seconds | Empty that chord bank |
| **KYBD + REC** | Edit a chord |
| **KYBD + key**, 3 seconds, in chord mode | Delete that key's chord |
| **Sample pad + OCT+**, then VALUE and ENTER | Make the pad follow the chords |
| **Sample pad + OCT−** | Wavetable scan on or off |
| **PLAY + two step buttons**, on the pattern screen | Link or separate two patterns |
| **KYBD + GATE**, 3 seconds | Clear the pattern's own settings (`P.SEt` on) |
| **SHIFT + OCT+**, then `PLAy`, `P.SEt`, `S.SHP`, `F.LEv` or `EXPt` | Start position, settings per pattern, sidechain shape, filter level, export |
| **SHIFT + key A**, then `S.ChN` or `A.SPd` | Sidechain, arpeggio speed |

## Display messages

| Display | Meaning |
| --- | --- |
| `CH.On` / `CH.OF` | Chord mode on / off |
| `bk.A` to `bk.H` | Selected chord bank |
| `FULL` | No room. The step has no free place, or another pad already has a chord on it. Also: a pad that follows the chords found all voices taken, 8 pads already follow, a chord already has 6 notes, too many pads use wavetable scan, or a linked pair was copied to the last place of a bank |
| `LinK` / `SPLt` / `USEd` | Patterns linked / separated / already linked elsewhere |
| `SC.On` / `SC.OF` | Wavetable scan on / off |
| `Shrt` | The sample is too short to scan |
| `SAvE` | The mod's own settings are saved, not your notes |
| `PS.FL` | No room left for more per-pattern settings |
| `PS.CL` | The pattern's own settings are cleared |
| `Er.` and a number | The mod's settings could not be saved or loaded; make a backup and restart |

The standard key combinations follow [Roland's P-6 manual](https://www.manualslib.com/manual/3552740/Roland-P-6.html).
