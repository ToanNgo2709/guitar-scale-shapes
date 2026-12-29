# Guitar scale shapes

**This page has moved to https://clickalong.app/tabs/.** `index.html` here only redirects there. The last standalone version is commit `351a8fb`.

An interactive practice page that shows scale shapes (the 5 minor pentatonic boxes, blues, major/minor 3-notes-per-string and more) on a glowing 3D guitar neck. Press play to hear each note while the tab scrolls and the current note lights up.

Open `index.html` in a browser — no build step. Controls: Space play/pause, ← → change shape, ↑ ↓ tempo, tap a note to hear it.

## Guitar Pro tabs

Press **Open tab file** (or drop a file on the page) to play a Guitar Pro file (.gp3, .gp4, .gp5, .gpx, .gp) or MusicXML the same way: the tab scrolls, the notes light up on the neck, and you can pick the track, slow it down and loop a range of bars. Files are read in the browser with [alphaTab](https://www.alphatab.net/) and never uploaded. Open `index.html#demo` for a sample tab.

The whole song plays with alphaTab's synthesizer and its General MIDI SoundFont, so drums, bass and the other parts are the backing. Turn **Backing** off to hear only the track you practise, and use **Guitar tone** to play that track through the page's own guitar and amp instead (overdrive, distortion, clean, acoustic). The neck and tab follow the track picked under **Track**.

## Playing along with the record

Set **Audio** to **Original (YouTube)** and paste a link to the song on YouTube: the video plays in a small window and the tab and neck follow it, at the chosen speed and around the loop.

**Auto sync** lines the tab up by ear. The browser asks to share this tab's sound (Chrome or Edge on a computer; leave "Also share tab audio" on), then the video plays from the start at normal speed while the page listens. It compares the pitches and note onsets it hears with every pitched track of the tab (dynamic time warping, in a worker), skips any intro before bar 1, follows tempo drift, and pins every bar; the tab lines up more as it hears more, and is finished when the video ends or you press **Stop listening**. Nothing is recorded or sent anywhere.

To set it by hand instead: play the video to where bar 1 begins and press **Tab starts here** (− and + nudge it), and press **S** on the first beat of any bar that drifts. The link and the sync are remembered for each song in this browser. Some videos can't be played outside YouTube; another upload of the song usually can. A recording that repeats sections the tab writes only once won't line up past that point.

## Playing techniques

Every Guitar Pro technique is marked on the tab and animated on the neck, and the current ones are named under the song title: bends (with release and pre-bend), slides (shift, legato, in and out), hammer-ons, pull-offs, tapping, harmonics (natural, artificial, pinch, tap, semi, feedback), palm mute, let ring, staccato, ghost notes, accents, trills, tremolo picking, whammy bar, pick strokes, strums and arpeggios, slap, pop, grace notes, fade-in, vibrato and dead notes. Open `index.html#demo` for a short tour of them.

## Sound in scale mode

Scales play in an electric lead tone (recorded guitar samples through a valve-style drive, a speaker cabinet, delay and room reverb) over a drum, bass and chord backing that follows a four-bar progression in the chosen key. **Backing** turns it off.

## Credits

Guitar samples: [tonejs-instruments](https://github.com/nbrosowsky/tonejs-instruments) by Nicholas Brosowsky (electric guitar by Karoryfer Samples, acoustic guitar by University of Iowa Electronic Music Studios), [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/). See `samples/CREDITS.txt`.
