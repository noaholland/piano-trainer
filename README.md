# Piano Trainer

Learn any song on the piano from a MIDI file. You get 3D falling notes, and it listens to what you play and waits until you hit the right note. Every note also shows which finger to use.

**Try it: https://noaholland.github.io/piano-trainer/**

![Piano Trainer](screenshot.png)

It opens with Für Elise loaded. To learn your own song:

- **From a YouTube link:** click **▶ YouTube link**, paste the link, then press **Listen & transcribe** and share the tab with its audio (Chrome or Edge on a computer). The video plays through once while an AI model ([Spotify's basic-pitch](https://github.com/spotify/basic-pitch-ts)) writes down the notes, right there in your browser. The result is saved, so the next visit loads it instantly. You can also share `?v=<video id>` links.
- **From an audio file:** MP3, WAV or M4A, with the same transcription.
- **From a MIDI file:** **Open MIDI**, or drag a `.mid` onto the page. This is the most accurate option.

Everything runs in your browser and nothing gets uploaded. Solo piano and piano covers transcribe well; full band mixes come out messy.

## What it does

- **Listens to your piano.** Use the laptop mic for an acoustic piano, or plug in a MIDI keyboard (Chrome/Edge). In "Wait for me" mode it won't move on until it hears the right note.
- **Shows fingering.** Each note has a finger number (1 thumb to 5 pinky). The hand diagrams in the corners light up the finger you need next.
- **Practises one hand at a time.** Right hand is blue and left hand is orange. Pick which hand you play, and it plays the other one for you.
- **Lets you slow down and loop.** Set the speed from 25% to 100%, loop a section, and use the brackets above the keys to see where each hand goes next.

## How the fingering works

MIDI files don't contain fingering, so the trainer works it out. Each possible finger choice gets a cost based on the comfortable and practical hand-stretch limits for each pair of fingers, taken from Parncutt et al. (1997), *An ergonomic model of keyboard fingering for melodic fragments*. Crossings other than the thumb, and thumbs or pinkies on black keys, add extra penalties. A Viterbi pass (dynamic programming over chords) then finds the lowest-cost path through the whole piece, separately for each hand.

It does a reasonable job, but it isn't a teacher. Big left-hand leaps in particular can come out differently from what's printed in a score.

## Tips

- Learn one section at a time: loop it at 50% speed with the right hand, then the left, then both.
- If you're using the mic, wear headphones, or untick "Play other hand aloud", so it doesn't hear itself. Raise **Mic sensitivity** if it misses notes and lower it if it skips ahead.
- MIDI files with separate tracks for each hand work best. A single-track file gets split at middle C.
- Keyboard shortcuts: Space plays and pauses, and the left/right arrows jump 3 seconds.

## Run locally

It's a single HTML file with no build step and no dependencies. Download `index.html` and open it.

## Credits

The Für Elise demo MIDI comes from the [Mutopia Project](https://www.mutopiaproject.org/cgibin/piece-info.cgi?id=931) and is in the public domain. Audio transcription uses [basic-pitch](https://github.com/spotify/basic-pitch-ts) by Spotify (Apache 2.0, vendored in `vendor/basic-pitch`). Built with an AI coding agent.

MIT licence.
