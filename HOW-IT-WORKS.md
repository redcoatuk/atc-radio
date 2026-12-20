# How the Simulator ATC Radio app works

This guide explains how the app is built, in plain English. You don't need to be a programmer to follow it. The code itself (`index.html`) has a map at the top and a short note at the start of every section, numbered §1 to §35. Search the file for `§28`, for example, to jump to the radio effect.

## The big picture

The whole app is **one web page**, `index.html`. There's no server and no database in the cloud. When you open the page, your browser:

1. reads the **CSS** (how things look),
2. builds the **HTML** (the panels, buttons and boxes), and
3. runs the **JavaScript** (the program that makes the buttons work).

Everything you make is kept **in that browser on that device**: settings, playlist, history, prepared MP3s and your keys. That's why the iPad and the work PC each have their own playlist.

## The files in the project

| File or folder | What it is |
|---|---|
| `index.html` | The entire app: look, layout and program. |
| `vendor/lame.min.js` | The MP3 encoder (lamejs). Kept with the app so it works without internet access to other sites. |
| `samples/` | One short MP3 per voice ("Panther 2-0, descend to two thousand feet"), played by ▶ in Voices. The file name is the ElevenLabs voice ID. |
| `backgrounds/` | Example settings files for each aircraft and radio type, plus `apache-real.mp3`, the looped real Apache cockpit recording. |
| `.gitlab-ci.yml` | Instructions for GitLab Pages, so the same app can be published on the work GitLab. |
| `HOW-IT-WORKS.md` | This guide. |

## The page, top to bottom

| Part of the page | In the HTML | What it does |
|---|---|---|
| Top bar | `.topbar` | Title and **? Help**. |
| ATC & Operator panel | `#atcPanel` | Left message box (`#atcMsg`), callsign bar, 🎤 Dictate, Transmit / Prepare / + Playlist / Save MP3. Switches between ATC and Operator (military radio). |
| Radio settings | `#radioCard` | Shared settings in the middle: signal strength, static, crackle, speed, and the status line, player and credit use. |
| Aircraft panel | `#acPanel` | Right message box (`#msg`), for Helicopter, General aviation or Airline, with fine-tune and mixer. |
| Battlefield effects | `#fxCard` | Machine gun, cannon, explosions and battle, and battle noise under a chosen speaker. |
| Playlist and History | `.cols` | Playlist with tabs, groups, Play all and **▦ Cue board**; History with the newest 10 and an **Older** group. |
| Callsigns & numbers | `#csBox` | Mission lists for the callsign bars, with Save list / Load list. |
| Abbreviations | `#abbrBox` | Words said in full, e.g. FL becomes "flight level". |
| Voices | `#voicesBox` | The 27 voice slots, each with ▶ to hear it. |
| Setup | `#setup` | Voice provider (ElevenLabs or Google via UDAL), keys, model and save folder. |
| Cue board and Help | `#cue`, `#help` | Full-screen pages, hidden until opened. |
| CAP 413 page | `#rtPage` | Full-screen RT phraseology reference and reading lists (📖 CAP 413). Its contents are **not in this app**: they come from `rt/cap413.js` in the Hold Trainer repository, the one shared copy, loaded by §36 the first time the page opens. Edit the CAP 413 page there and both apps update. |

## The journey of one message

This is the heart of the app. Every message follows the same path:

```
 you type:  Army 1-2-3, descend FL3-4-0, squawk 7000
     │
     ▼  toSpoken()           §8   abbreviations expanded, numbers said radio-style
 "Army one two three, descend flight level three four zero, squawk seven thousand"
     │
     ▼  settingsKey()        §30  a "fingerprint" of the text, voice and every setting
     │                             (if this exact message was made before, reuse it: no cost)
     ▼  tts()                §27  ask ElevenLabs, or Google via UDAL, for the clean voice
     │                             (also cached for the session, so changing effects is free)
     ▼  radioize()           §28  the sound engine:
     │      • aircraft background from bgSamples() (rotor, engine, turbine, wind) §15
     │        or the real Apache recording
     │      • voice "chopped" by the rotor, battle noise if set for that speaker
     │      • radio sound: band-pass filter, distortion, compression, static,
     │        squelch clicks, fading for weak signals
     │      • mixer levels for that transmitter type (§2)
     ▼  toMp3()              §29  turned into an MP3
     ▼  idbPut()             §31  saved on this device
     ▼  play()               §30  played (the ■ STOP button appears)
```

The buttons are different combinations of the same steps:

- **Transmit** = make the message, then play it (`transmit()`).
- **Prepare** = make it, but don't play it.
- **+ Playlist** = make it and add it to the playlist (`addPl()`).
- **Save MP3** = make it and save the file.

## The playlist

The playlist is a list of items saved in the browser. Each item is a small record:

| Field | Meaning |
|---|---|
| `t` | The message text. |
| `v` | The voice ID (which speaker). |
| `b` | The transmitter: `{kind, type}`, e.g. `{kind: "heli", type: "Wild"}`. |
| `k` | The key of its saved MP3 on this device. |
| `g` | Present only on group headings: the group's name. |
| `f` | A loaded audio file (from Load MP3s). |
| `fx` | A battlefield effect. |

Playing an item (`playItem()`, §22) uses the saved MP3 if there is one. It only makes the message again (using credits) if the MP3 has gone. **Play all** (`runPlay()`, §24) plays the visible items in order with the chosen gap. The **Cue board** (§23) shows the same items as big buttons.

## The CAP 413 readback engine (§5)

`makeReadback()` splits an ATC call into its instructions and keeps the items CAP 413 says must be read back: levels, headings, speeds, squawk, QNH, runway and frequency. It turns them round in pilot style and puts the callsign at the end. Anything else gets "wilco". `rbInjectError()` can change one item to make a deliberate mistake for training, but never an emergency squawk.

## Voices and providers

- `VOICES` (§17) lists every voice the app knows: an ElevenLabs voice ID and a label. ★ voices are your own designs, saved in your ElevenLabs account.
- `GVOICES` lists the Google voices: 14 male and 14 female, each in British or American English. Their IDs look like `g:Iapetus` (British) or `g:Iapetus:American`.
- `slots` are your 27 numbered voice slots, saved per device. **ElevenLabs, Google and Gemini each have their own set**, and the set shown follows the provider chosen in Setup. Voice 9 means voice 9 of whichever provider is in use. Text files refer to voices by these numbers (1–27).
- `tts()` (§27) is the only function that talks to a voice service:
  - **ElevenLabs:** sends the text with your API key and gets an MP3 back.
  - **Google Cloud (your own API key):** sends the text straight to Google's Cloud Text-to-Speech with your key in the `X-Goog-Api-Key` header.
  - **Gemini voices:** `ttsGemini()` sends the text, the voice and an optional speaking style to Google's Gemini API with your Gemini API key, and gets WAV audio back. `GMVOICES` holds the 30 prebuilt Gemini voices; **Load British & American voice library** adds more.
  - **Google via UDAL:** `gToken()` swaps your 90-day personal access token (PAT) for a short-lived token (JWT) and renews it before it expires. `ttsGoogle()` sends the text in Google's standard format, and `gVoiceFor()` matches each app voice to a Google voice, asking Gemini TTS for its accent.

## Where things are kept on the device

| Store | What's in it |
|---|---|
| **localStorage** (names start `atc_`) | Settings, slider positions, playlist, history, voice slots, callsign lists, abbreviations, keys. |
| **IndexedDB** (database `atc-radio`, store `mp3`) | The prepared MP3s, loaded audio files and voice samples. Names starting `__` are protected from tidying. |

Nothing secret is in the code or on GitHub or GitLab. Your ElevenLabs key and UDAL token are typed into Setup and stay in that browser. Ticking **Don't remember the PAT** keeps the token only until the browser closes.

## File formats the app reads and writes

**Playlist text file**: one message per line.
```
## Start-up                         ← a group heading
Army 1-2-3, radio check              ← uses the defaults you pick when loading
3 HELI [Wild]: Wallop Tower, Army 1-2-3, radio check   ← voice 3, Wildcat
21 ATC RB: Army 1-2-3, descend altitude 2000 feet, QNH 1013   ← voice 21, with a readback
```

**Callsign list** (Callsigns & numbers → Save list):
```
mission = Exercise Wessex Storm
[Helicopter]
callsigns = Viper, Army
stations = Middle Wallop Tower, Boscombe Zone
numbers = 4-4, 1-2-3
```

**Aircraft or radio settings** (Fine-tune → Save settings): `name = value` lines, with `#` comments. See `backgrounds/`.

## Hosting

- **Now:** GitHub Pages publishes the repository `redcoatuk/atc-radio` at `redcoatuk.github.io/atc-radio`.
- **At work:** import the repository into GitLab. `.gitlab-ci.yml` copies the app into `public/`, and **Deploy → Pages** shows its internal address.

## Changing things safely

- Make a copy of `index.html` before editing by hand. One missing bracket can stop the whole program.
- To find something, search for the words you can see on screen (a button label, say), or for a section number such as `§23`.
- After any change, reload the page and press **F12 → Console** in Edge or Chrome. Red text means something broke.
