# P-7-a-CFW-for-Roland-P-6

P-7 CFW for P-6: quick manual
P-7 is a free, unofficial firmware mod for the Roland P-6, built on stock version 1.02. It adds chords, longer patterns, sidechain and per-pattern sound; everything else works as in Roland’s manual.
⚠️ You install it at your own risk and it may void the warranty. It is not affiliated with or endorsed by Roland. Back up your patterns and samples first.
Install
1.  Download Roland’s original 1.02 update and extract P6_UPD.BIN.
2.  Open P6_mod_patcher.html in a browser and choose that file. It gives you back the modded P6_UPD.BIN.
3.  Connect the P-6 to the computer by USB and turn it on while holding SHIFT. The display shows UPd.
4.  Copy the modded P6_UPD.BIN to the drive that appears.
5.  Wait for the update to finish without unplugging anything, then restart.
To go back, install Roland’s original 1.02 the same way. Share the patcher page, not the modded file: that one contains Roland’s firmware.
Chords
Hold KYBD and press LO-FI to turn chord mode on: each key of the keyboard now plays a whole chord with the selected pad. The same combo turns it off again. Pressing KYBD alone gives you the normal chromatic keyboard, and chord mode is always off at power-on.
Two notes share one voice, so a four-note chord uses two voices. A new chord on the same pad cuts the previous one. Stereo samples play chords in mono.
Chord banks
Hold KYBD and press a bank button to choose a bank. Press the same button again for its second bank.
Button	First press	Second press
A/E	A: ninths and extended chords, mostly in C	E: open, colourful voicings
B/F	B: plain chords in C, with passing chords on the black keys	F: open, darker voicings
C/G	C: major 7th on every key	G: high, wide voicings
D/H	D: minor 7th on every key	H: close, tense voicings
Make your own chords
1.  Hold KYBD and press REC. The display shows KEy.
2.  Press the key you want to change. The display shows notE.
3.  Press up to 6 notes, one at a time. Press a note again to remove it.
4.  Press TIE to store the chord. The display shows Sto..
To leave without storing, press KYBD + REC again.
• Delete one chord: in chord mode, hold KYBD and its key for 3 seconds (dEL). That key then plays single notes.
• Empty a whole bank: hold KYBD and its bank button for 3 seconds (dL. and the bank letter). There is no undo.
Chords in the sequencer
A step takes the last note or chord you played on that pad, whether you enter steps by hand or record live. A chord takes one of the step’s 8 places, however many notes it has.
• Only one pad can have a chord on a given step. A second pad’s chord is refused with FULL; single notes still fit.
• If you hold a chord while playing the next one on another pad, the new chord takes over from its step.
• Each pattern can hold 24 different chords. Beyond that, each note takes its own place.
Longer patterns
Two neighbouring patterns can be linked into one of up to 128 steps.
1.  Press PATTERN to open the pattern screen.
2.  Hold PLAY and press the step buttons of the two patterns, for example 1 and 2.
3.  The display shows LinK. Do the same again to separate them (SPLt).
Both patterns must be next to each other in the same bank of 16. USEd means one of them is already linked to another pattern.
A linked pair is selected, played, copied and saved as one pattern. Move through the pages as usual: the display shows the page and the total, such as P5-8. Mutes, tempo and pad settings are shared by both halves.
Start from the page on screen
Open the menu (SHIFT + OCT+) and choose PLAy:
• StRt: PLAY starts from the first step, as on the stock P-6.
• PAGE: PLAY starts from the page you are looking at.
Sidechain
Sidechain makes some pads dip in volume each time another pad plays, for example a bass that ducks under the kick.
1.  Select the pad and open the mixer (SHIFT + key A, labelled MIXER).
2.  Go to the last item, S.ChN, and choose a value.
Value	What the pad does
OFF	Nothing (default)
SEnd	Makes the receiving pads dip whenever it plays
rECv	Dips whenever a sending pad plays
The dip is strong and short: the volume drops almost to silence and is back to full in about a quarter of a second. Any number of pads can send or receive, including the granular pad. The setting is stored separately in each pattern.
Pads and sound
• Last chop: on a chopped sample, the sample pad plays the last chop you played instead of the first. Each pattern remembers its own.
• Poly by default: every pad starts out polyphonic. If you set a pad to mono, it stays mono after power-off.
• Delay and reverb into MFX: both effects pass through the MFX in stereo, so the MFX processes them too.
Wavetable scan
Hold a sample pad and press OCT− to loop a tiny slice of its sample, like a wavetable oscillator. The display shows SC.On.
• Turn START to scan through the sample, and use the keyboard to play it in pitch.
• Repeat the combo to turn it off (SC.OF).
• The sample itself is never changed, and the scan applies only to the current pattern.
Saving
The notes in your patterns are saved only when you use WRITE (SHIFT + TIE). The mod’s own settings save themselves a few seconds after you stop playback, and the display shows SAvE.
⚠️ SAvE on the display does not mean your notes are saved. Always WRITE before turning the P-6 off.
What	How it is saved
Notes, steps and chords in steps	WRITE: Ptn (current pattern), Pt.AL (all changed patterns) or ALL
MFX type and settings	WRITE: EFCt (effects only) or ALL
Filter, delay and reverb sends, sidechain	By itself, in each pattern
Pattern links, chord banks, last chop, wavetable scan	By itself
Settings per pattern
Each pattern always keeps its own filter and its own delay and reverb sends for every pad. To do the same with the other sample settings, open the menu (SHIFT + OCT+) and set P.SEt to On.
• OFF (default): the other sample settings are shared by all patterns, as on the stock P-6.
• On: changes you make to a pad stay in the current pattern.
• To clear a pattern’s own settings, hold KYBD + GATE for 3 seconds (PS.CL). This works only when P.SEt is On.
Backup
The P-6’s normal USB backup and restore also cover chords, chord banks, links, sidechain and per-pattern settings. Make a backup before every firmware update.
Quick reference
Press	Result
KYBD + LO-FI	Chord mode on or off
KYBD + bank button	Choose a chord bank
KYBD + bank button, 3 seconds	Empty that chord bank
KYBD + REC	Edit a chord
KYBD + key, 3 seconds, in chord mode	Delete that key’s chord
KYBD + GATE, 3 seconds	Clear the pattern’s own settings (P.SEt on)
PLAY + two step buttons, on the pattern screen	Link or separate two patterns
Sample pad + OCT−	Wavetable scan on or off
SHIFT + OCT+, then PLAy or P.SEt	Start position, settings per pattern
SHIFT + key A, then S.ChN	Sidechain
Display messages
Display	Meaning
CH.On / CH.OF	Chord mode on / off
bk.A to bk.H	Selected chord bank
FULL	The step has no free place, or another pad already has a chord on it. Also: a chord already has 6 notes, too many pads use wavetable scan, or a linked pair was copied to the last place of a bank
LinK / SPLt / USEd	Patterns linked / separated / already linked elsewhere
SC.On / SC.OF	Wavetable scan on / off
Shrt	The sample is too short to scan
SAvE	The mod’s own settings are saved, not your notes
PS.FL	No room left for more per-pattern settings
PS.CL	The pattern’s own settings are cleared
Er. and a number	The mod’s settings could not be saved or loaded; make a backup and restart
The standard key combinations follow Roland’s P-6 manual.
