# Iyengar Practice Timer — PWA v1.5.0

A mobile-first Progressive Web App for building and running timed Iyengar Yoga self-practice sequences.

The app is designed primarily for an installed Android PWA, while also working in a modern desktop browser. It is hosted with GitHub Pages and stores the user's sequence, settings, and pronunciation corrections locally in the browser.

## v1.5.0 release highlights

### Flow and Settings

The setup screen is now divided into two focused tabs:

- **Flow** — build, load, edit, reorder, and export the practice sequence.
- **Settings** — audio, timing, pronunciation backup, installation, and app-update controls.

The Flow screen uses a compact mobile layout so the current sequence is easier to review and edit on a phone.

### Compact editable sequence

Each pose appears as a compact row showing:

- pose number
- Sanskrit/display name
- hold duration
- right + left status
- repetitions
- custom-pose status when applicable

Tap a pose row to expand it and edit:

- pose name
- hold time
- repetitions
- right + left sides
- spoken **Say** text

Expanded rows also provide insert, delete, and arrow-based reorder controls.

### Drag to reorder

Sequence poses can now be reordered directly on touch devices.

Use the **⋮⋮ drag handle** at the left of a pose row and drag it to a new position. The new order is saved immediately.

The existing **Up / Down** buttons remain available as a fallback.

### Flow text files

Flows can be loaded from and exported to plain-text files.

Supported per-pose fields include:

```text
Pose Name | hold=SECONDS | reps=NUMBER | sides=yes/no | say=TEXT | note=TEXT
```

The export format preserves pronunciation edits with `say=` and preserves explicit right/left behavior with `sides=`.

Valid flow files can be loaded directly into the current sequence. Invalid files open in the text editor so errors can be reviewed and corrected without replacing the current flow.

### Edit as text

The Flow tab includes an **Edit as text** bottom sheet.

This allows the complete sequence to be reviewed or edited as text and then applied back to the visual sequence editor.

### Level 1 pose library

The Level 1 pose library opens as a searchable bottom sheet.

Poses can be:

- appended to the sequence
- inserted above a selected sequence position
- searched by name

Library family names follow the Level 1 syllabus structure. Timer values are app defaults only; they are not prescribed Iyengar timings.

### Flow summary

The Flow screen displays:

- number of poses
- approximate total practice time
- loaded flow filename when applicable

The **Start practice** button also shows the approximate total duration.

### Practice-screen refinements

v1.5.0 also includes:

- progress ring
- right/left side chips
- confirmation before leaving an active practice
- continued one-countdown practice flow
- preservation of the fixed, non-scrolling practice screen

## Practice timing model

The intended timing flow remains:

**spoken pose name → one configurable preparation countdown → pose hold**

There is no separate per-pose Setup timer.

For right/left poses, the hold duration applies to each side. Repetitions are expanded automatically into the required practice stages.

## Sanskrit pronunciation

The correct Sanskrit/display name and spoken pronunciation remain separate.

- **Name** — correct display name.
- **Say** — device-tuned phonetic text used by text-to-speech.

Edits to **Say** are saved as persistent pronunciation overrides and reused when the pose is later added again from the Level 1 library or a preset.

Pronunciation corrections can also be exported and imported as a backup.

## Local data

User data is stored locally in browser storage. GitHub does not store personal sequences or settings.

Stored data includes:

- current sequence
- hold durations
- repetitions
- right/left settings
- voice and speech settings
- bell selection and volumes
- preparation countdown
- pronunciation corrections

Updating the PWA normally should not require clearing site data.

## PWA and offline use

The app uses a service worker to cache the core application files for offline use after the app has been loaded successfully.

The practice screen also uses the Screen Wake Lock API, with the existing fallback behavior, so the installed PWA can keep the phone awake during practice.

## Deployment

The production site is published from the repository's `main` branch using GitHub Pages.

Release workflow:

1. Merge the tested release branch into `main`.
2. Create the release version tag.
3. Allow GitHub Pages to publish the updated `main` branch.
4. Open the hosted site once in Chrome while online.
5. Confirm **PWA v1.5.0** is displayed under **Sequence timer**.
6. Tap **Refresh app files**.
7. Fully close the installed PWA.
8. Reopen it from the home screen.
9. Confirm the sequence and locally saved settings are still present.

Do **not** clear site data or uninstall the PWA as part of a normal update, because local settings and pronunciation corrections are intentionally stored on the device.

## Repository structure

```text
index.html
manifest.webmanifest
sw.js
README.md
icons/
    icon-192.png
    icon-512.png
```

The app intentionally has no backend or account system. It uses HTML, CSS, JavaScript, browser APIs, localStorage, a service worker, and GitHub Pages.
