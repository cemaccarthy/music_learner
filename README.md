# Musical Learner

<img src="icons/icon.svg" width="96" alt="Musical Learner icon: the twelve Neuro-Chroma colours around a note">

**Version 2.2.0**

Learn the **Neuro-Chroma** colour of every note — the pitch-class colours used by the Neuro-Chroma Light and Dark themes in [codeABC](https://github.com/cemaccarthy/codeABC) — and watch your progress grow.

Open `index.html` in a browser, or serve the folder (for example with GitHub Pages) and add it to your home screen: it installs as an app with its own icon.

## The colours

| Note | Colour | Light | Dark |
|---|---|---|---|
| C | red | `#d0021b` | `#ff5c5c` |
| C♯/D♭ | red-orange | `#e2420c` | `#ff7f4a` |
| D | orange | `#ec7400` | `#ffa23f` |
| D♯/E♭ | yellow-orange | `#f29d00` | `#ffc23a` |
| E | yellow | `#e0b800` | `#ffe45a` |
| F | light green | `#5fb336` | `#9be46c` |
| F♯/G♭ | forest green | `#1d7a36` | `#43b75c` |
| G | cyan-blue | `#0a93c4` | `#45cdf2` |
| G♯/A♭ | blue | `#1c55d4` | `#5e8fff` |
| A | indigo | `#3a24a8` | `#8273ff` |
| A♯/B♭ | violet | `#7426b8` | `#b47dff` |
| B | magenta-violet | `#a81b86` | `#ea6fce` |

Light uses the slightly deeper colours, Dark the slightly brighter ones, exactly as in codeABC.

## What's in it

- **Build up** (the default) — start with just two notes, C (red) and G (cyan-blue). Each time you get 9 of your last 10 right (and have answered every note twice), a new note is introduced with its own card, in this order: C, G, E, A, D, F, B, F♯, A♯, C♯, G♯, D♯. Works with every kind of round, and each kind keeps its own level.
- **Practise** — four kinds of round: *Colour → note*, *Note → colour*, *Staff → colour* (read a note on a treble staff) and *Sound → colour* (with a reference C). Build up, all 12 notes or naturals only; 10, 20, 40 or endless questions; answers shuffled or in pitch order. Notes you miss or answer slowly come up more often. Keys `1`–`9`, `0`, `-`, `=` pick an answer button; `Enter` moves on.
- **Absolute pitch** (the *Pitch* tab) — hear a note with no reference and name it. Two ways to practise:
  - *Build up*: start with C and G and add one note each time you get 9 of your last 10 right, with its own level, separate from the colour modes.
  - *Free practice*: all 12 notes, naturals only, or any notes you choose.
  - Options for both: octave range (around middle C, two octaves or four), sound (piano, pure tone, organ or a mix), a burst of noise before each note to clear the ear, answer buttons with names and colours or names only, and an optional C at the start of a round. After a wrong answer, *Compare the two* plays your choice and the right note one after the other. Press `R` to hear the note again.
- **Typing answers** — in *Colour → note* and *Absolute pitch*, type the note name and it is answered at once: a letter `C`–`B` on its own is the natural, `Shift` + letter is the sharp, and `Tab` + letter is the flat (Tab can be held or tapped just before the letter). Shift only counts if you press it after the question appears, so a Shift still held from the last answer is ignored. The colour-picking modes keep the number keys, since typing the note there would give the answer away.
- **Learn** — a colour wheel, keyboard and staff with every note coloured; tap one to hear it.
- **Statistics** — accuracy, answer count, median speed, notes mastered and day streak, each compared with the period before; accuracy and speed by day; every note's first-20 vs last-20 accuracy; a practice calendar; the colours you mix up most; results by mode and recent rounds. Filter by 7 / 30 / 90 days or all time, and by mode.
- **Neuro-Chroma Light and Dark themes**, following your device until you choose one.

## Your data lives in a GitHub repository

Musical Learner keeps your answers, rounds, Build up levels and settings in a GitHub repository of yours, so every device you link shows the same progress. The first screen asks you to link one:

1. **Make a private repository** for the data, for example `musical-learner-data`. It can be empty.
2. **Make a fine-grained personal access token** at *GitHub → Settings → Developer settings → Fine-grained tokens*. Give it access to **only that repository**, with the repository permission **Contents: Read and write**.
3. **Enter the repository** (`owner/name` or its URL) **and the token** in the app. On each other device, enter the same repository and a token for it.

The data is one JSON file, `musical-learner/progress.json` by default (you can change the path when linking). Each device pulls it when the app opens, when you come back to it and every minute, and pushes a few seconds after you answer, at the end of each round and when you leave. A sync reads the file, merges in everything this device has, and saves it with the file's version, so two devices practising at once never overwrite each other: if GitHub refuses a save because the other device saved first, the app reads again, merges and retries. Each save is a commit in your repository.

- **Statistics → Your data and GitHub sync** shows the linked repository and the last sync, with **Sync now** and **Unlink this device** (removes the token and the local copy from this browser; the data stays in the repository). The dot in the header shows the sync state; tap it to open this panel.
- **Delete all progress** deletes it on every linked device, not only this one.
- The token is kept only in this browser and sent only to `api.github.com`. Use a token that can reach this one repository and nothing else. If the repository is public, the app warns you before linking, because anyone could read the file.
- The app needs to reach `api.github.com`. Open it from its own address (for example GitHub Pages) or as a local file. If GitHub can't be reached (offline, or a page that blocks other sites, such as the Claude artifact preview), the link screen offers **Use on this device for now**, which keeps progress in the browser until you link.

## Changelog

### 2.2.0
- Typed answers register immediately: a letter alone is the natural, `Shift` + letter the sharp, `Tab` + letter the flat. The one-second wait for a following `#` or `b` (and typing `#`/`b` after the letter) is gone.

### 2.1.0
- Fixed: a Shift key still held, or reported as held, from the previous answer (for example after typing `#`) turned the next natural note into a sharp. Shift now only means sharp if it is pressed after the question appears, and any half-typed note, pending sharp or flat, or armed Tab is cleared when a new question is shown.
- `#` typed with Option/Alt (as on UK Mac keyboards) is accepted.
- The whole app now uses the Space Mono typeface.
- Opening a tab from a link starts at the top of the page.

### 2.0.0
- **Progress is stored in a GitHub repository**, linked with a fine-grained token, so all your devices share the same answers, levels and settings. Linking is the first step; syncing merges changes from several devices safely, and deleting progress deletes it everywhere.
- Header sync indicator, and *Sync now* and *Unlink this device* on the Statistics page.

### 1.4.0
- `Tab` + note letter types a flat (`Tab`+`E` is E♭), to match `Shift` + letter for a sharp. Tab can be held or tapped just before the letter.

### 1.3.0
- Type answers on the keyboard by note name (`C`–`B`, with `#` or `b`, or `Shift` for sharp) in *Colour → note* and *Absolute pitch*, with the candidate buttons highlighted while it waits for a sharp or flat.
- A hint under the answer buttons shows the keys to use.

### 1.2.0
- **Absolute pitch** tab: name notes by ear, in *Build up* or *Free practice*, with choices of notes, octave range, sound, ear-clearing noise, colour hints and a reference C. It has its own statistics, and its own column in *By mode*.
- Build up now counts only answers given after you first start it.

### 1.1.0
- **Build up**: learn two notes at a time and add one more each time you know them, with an introduction card for every new note, a level bar during rounds, unlocked notes in the round summary, and each mode's level on the Statistics page. It is now the default note setting.
- Answer buttons resize to the number of notes in play.

### 1.0.0
- First release: Practise (four modes), Learn and Statistics pages; Neuro-Chroma Light and Dark themes; Neuro-Chroma colour-wheel app icon and web app manifest.
