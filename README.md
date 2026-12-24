# SoundRoom

A beginner-friendly music workstation that runs in the browser, styled like an 80s-90s home studio. It is built for people who don't know music theory: chords and melodies are made with pads, knobs and wheels, and the app explains each control in plain words.

![SoundRoom home screen with three large doors: Buttons, Remix and Studio](screenshots/18-home.png)
*The first screen asks one thing: Buttons, Remix or Studio.*

## Overview

Most music tools assume you already read music or know what a ii-V-I is. I wanted the opposite: a place where someone who has never studied theory can still make a song that sounds right. SoundRoom is a full music workstation that runs in the browser and is built around one idea: the app always knows the key, so you can't play a wrong note. Chords, melodies and drums are made with pads, knobs and wheels, and every control explains itself in plain words.

There are three ways in, from easiest to fullest. **Buttons** makes a song by pressing the button that lights up. **Remix** starts from a finished track and changes it with squares. **Studio** is the whole workstation, with every track, sound and tool. A song made in either simple mode opens in the studio when I want more control.

The studio is styled like an 80s-90s home studio, tape and all, and it goes from a single loop to a finished, mixed and mastered song without leaving the page. The two simple modes are calmer and show one thing per screen. It is a personal project, reachable only on my own network.

This repository holds the documentation and pictures. The source code is not included here; the app itself is licensed AGPL-3.0-or-later.

## Architecture

```mermaid
flowchart LR
  subgraph browser["Browser (React 19, TypeScript, Vite)"]
    simple["Simple modes<br/>Buttons, Remix"] --> store
    midi["MIDI keyboard<br/>(Web MIDI)"] --> store
    ui["Pads, studios, labs, mixer"] --> store["One song model<br/>Zustand store"]
    store --> keyeng["Key / scale engine<br/>keeps every note in key"]
    store --> engine["Audio engine<br/>Tone.js (Web Audio)"]
    engine --> master["VHS master<br/>wow, flutter, hiss, crackle"]
    master --> out["Playback / export"]
  end
  server["Node.js server<br/>LXC 118, Brazilnode2<br/>(Tailscale-only)"] -->|"HTTPS via Tailscale Serve"| browser
```

*All sound is made in the browser with Tone.js; the server only serves the app. One Zustand song model feeds the simple modes and every studio and lab, and a key-and-scale engine is what keeps a beginner from playing a wrong note.*

## Walkthrough

### Buttons: a song from the button that lights up

![Seven mood cards: Easy, Rainy, Happy, Heartbreak, Soulful, Dark and Dance](screenshots/19-moods.png)
*Buttons starts with one question, "How should it feel?", and seven moods.*

![Button Mode: eight chord buttons, one lit, with Pause and Record underneath](screenshots/20-button-mode.png)
*Button Mode: eight chord buttons for the mood. The music is already playing, and the lit button is the chord that fits right now.*

One tap on a mood starts the music. The screen shows eight buttons, each a chord with a one-word feeling under it (Home, Uneasy, Bright, Moody), and the light moves along with the song's parts (verse, chorus, outro) shown as a line across the top. The buttons also answer to the number keys 1 to 8.

Record counts in, then records the buttons I press, starting from the first beat. After a take I can listen to it, record it again or move on. The steps at the top are Chords, Tune and Studio: the tune is played over the recorded chords and lands on its own track, so the chords are not touched.

![The Change panel next to the buttons, with tabs for Buttons, Keys and Sound](screenshots/21-change.png)
*Change: swap the chord on a button, change the key, the sound or the speed. Everything else stays off the screen until it is asked for.*

When the key changes, each chord moves with it. A song made here can be kept in My songs, downloaded as a sound file, or opened in the studio.

### Remix: start from a finished track

![Twenty ready-made tracks as coloured cards, from Study Night to Neon Highway](screenshots/22-remix-tracks.png)
*Remix starts from 20 ready-made tracks, with the calm ones first: lo-fi, dreamy, relaxed and subtle, then pop, soul, trap, dance, bossa nova, reggaeton, funk and synthwave.*

![Remix screen for Rainy Window: rows for drums, bass, chords and melody, with the Hook selected](screenshots/23-remix.png)
*A remix of "Rainy Window" with the Hook selected: one row each for drums, bass, chords and melody, four choices per row, and sounds and effects underneath.*

Every change is one tap:

- **Rows.** Drums, bass, chords and melody each have four choices. Tapping the row's name switches that instrument off or on.
- **Parts.** The song has parts (intro, verse, hook, second verse, outro). With "Whole song" on, a tap changes every part. Tapping a part loops it and changes only that part, so the song can develop from one part to the next.
- **New.** "New beat", "New bass", "New chords" and "New melody" write a new version of the square that is playing and leave the other squares alone.
- **Sounds and effects.** Rain, vinyl crackle and coffee-shop noise can be laid over the track, and Slower, Faster, Underwater and Big hall change the whole song.
- **Remix.** The big button changes everything at once, and Undo takes back the last change.

![Add a sound panel with Record, Use a file and sound groups; the Beats group is open](screenshots/24-add-sounds.png)
*Add a sound: pick from groups such as Nature, Places, Old tape and Beats, record my own, or use a file from the computer.*

### From a simple mode into the studio

![The studio's tape timeline holding the remix as separate tracks for drums, bass, chords, melodies and rain](screenshots/25-remix-in-studio.png)
*The same remix opened in the studio: every part is an ordinary track on the tape timeline, with the mixer below. The Buttons and Remix buttons at the top left lead back.*

Nothing is lost on the way. The squares become normal tracks and clips, and the Buttons and Remix buttons in the top bar return to the simple screen for that song.

### Playing a MIDI keyboard

![MIDI keyboard menu open in the studio's top bar](screenshots/26-midi-menu.png)
*The MIDI menu in the top bar: connect a keyboard, choose how its keys are mapped, which track it plays, and how a take is recorded.*

A MIDI keyboard works across the whole app through the browser's Web MIDI support, which needs the HTTPS address. Its keys can snap to the key of the song, map the white keys to the key, or play freely. A take can be recorded with a click and a count-in, with "Fix my timing", and saved as notes, as audio or as both. Pitch bend and the mod wheel are ignored. So far I have only tried this with a simulated keyboard, not a real one.

### The studio

The studio's tools sit in six groups along the bottom: Start, Chords, Melody, Play, Arrange and Sound. The pictures below show the built-in demo song, "Rainy Window Tape", except the last one, which shows an empty song.

![Pads: loop, beat, chord, note and sound pads under a Quick Start strip](screenshots/01-pads.png)
*Pads: loop, beat, chord, note and sound pads under a Quick Start strip.*

![Beat Grid: click squares to make a drum beat, with style presets and knobs](screenshots/02-beat-grid.png)
*Beat Grid: click squares to make a drum beat, with style presets and knobs.*

![Auto Lo-Fi: pick a mood tape and make a whole lo-fi beat with one button](screenshots/03-lofi.png)
*Auto Lo-Fi: pick a mood tape and make a whole lo-fi beat with one button.*

![Chord Studio: pick a vibe or type chords, and they become notes in the song](screenshots/04-chord-studio.png)
*Chord Studio: pick a vibe or type chords, and they become notes in the song.*

![Harmony Wheel: every chord of the key on a wheel, with next-chord ideas and reasons](screenshots/05-harmony-wheel.png)
*Harmony Wheel: every chord of the key on a wheel, with next-chord ideas and reasons.*

![Melody Machine: six knobs that reshape a melody while it follows the chords](screenshots/06-melody-machine.png)
*Melody Machine: six knobs that reshape a melody while it follows the chords.*

![Melody Lab: paint, tap or hum a melody that lands in the key](screenshots/07-melody-lab.png)
*Melody Lab: paint, tap or hum a melody that lands in the key.*

![Piano Roll: a clip's notes with key lock, safe-note highlighting and chord names](screenshots/08-piano-roll.png)
*Piano Roll: a clip's notes with key lock, safe-note highlighting and chord names.*

![Magic Keyboard: chord and note pads with only the notes of the key](screenshots/09-magic-keys.png)
*Magic Keyboard: chord and note pads with only the notes of the key.*

![Jam Radio: an endless, changing loop steered by mood and energy](screenshots/10-jam.png)
*Jam Radio: an endless, changing loop steered by mood and energy.*

![Song Builder: section tapes and an energy curve turn a loop into a song](screenshots/11-song-builder.png)
*Song Builder: section tapes and an energy curve turn a loop into a song.*

![Style Lab: style cartridges that restyle the song and keep its chords and melody](screenshots/12-style-lab.png)
*Style Lab: style cartridges that restyle the song and keep its chords and melody.*

![Sound Lab: turn any sound into an instrument, or record a voice track](screenshots/13-sound-lab.png)
*Sound Lab: turn any sound into an instrument, or record a voice track.*

![Feel & Mix: a groove for each part and an automatic mix](screenshots/14-feel-mix.png)
*Feel & Mix: a groove for each part and an automatic mix.*

![Mixer: a channel strip per track, a master strip and the tape effects](screenshots/15-mixer.png)
*Mixer: a channel strip per track, a master strip and the tape effects.*

![VHS Master: old-tape wow, flutter, warmth, hiss and crackle on the whole song](screenshots/16-fx.png)
*VHS Master: old-tape wow, flutter, warmth, hiss and crackle on the whole song.*

![First visit: an empty tape with starter loops ready to press](screenshots/17-welcome.png)
*First visit: an empty tape with starter loops ready to press.*

## How it works

- **Front end:** a single-page app built with React 19, TypeScript and Vite. All sound is generated in the browser with Tone.js over the Web Audio API; there is no audio processing on the server.
- **One song model:** a Zustand store holds the whole song, from loops, the beat grid, chords and the melody to per-track feel and the mix. Every studio, lab and the mixer read and write that one model, so a change made in one place shows up everywhere.
- **In-key by design:** the app always knows the current key and scale. Safe-note highlighting, the piano roll's key lock, the Harmony Wheel's next-chord suggestions and the Magic Keyboard's key-only pads all come from that, which is how a beginner is kept from hitting a wrong note.
- **Simple modes:** Buttons and Remix are separate screens that write to the same song model as the studio. Buttons saves its chord plan with the song, and Remix saves which square is chosen for each part, so both can be reopened later and changed again.
- **From a loop to a song:** the Song Builder arranges section tapes along an energy curve, Style Lab re-skins a song while keeping its chords and melody, and Feel & Mix and the Mixer add groove and an automatic mix.
- **MIDI:** one MIDI menu in the top bar serves every screen. It uses the browser's Web MIDI support, and a take can be stored as notes, audio or both.
- **Tape character:** a VHS master chain (wow, flutter, warmth, hiss and crackle) processes the whole mix.
- **Server and hosting:** a small Node.js server serves the built app and its sound assets. It runs as `soundroom.service` on an unprivileged Debian 13 LXC (118, Brazilnode2: 6 vCPU, 8 GB RAM, 64 GB disk), bound to localhost and published tailnet-only through Tailscale Serve.

## Tech stack

React 19, TypeScript, Vite, Tone.js, Zustand, a small Node.js server, and a Proxmox LXC container reached over Tailscale.
