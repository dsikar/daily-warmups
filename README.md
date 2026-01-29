# Daily Warmups (Piano)

This repository is a personal piano-learning notebook focused on building
harmonic fluency at the keyboard (functional harmony, chord progressions,
inversions, hand independence). MusicXML files are the source of truth.

## Structure

```
exercises/
  <exercise-name>/
    <exercise-name>__v1.musicxml
    <exercise-name>__v2-inversions.musicxml
    NOTES.md (optional)
```

- `exercises/` holds all musical source files.
- Each exercise lives in its own folder for clear iteration over time.
- Only `.musicxml` is treated as source; no PDFs or binaries.

## Naming conventions

### Exercises
- Folder name: `kebab-case` and descriptive (prefer explicit names).
- Include focus and key when helpful, e.g. `ii-v-i-in-c`, `plagal-cadence-f`,
  `left-hand-shells-g`.

### Versions
- File name: `<exercise-name>__vN[-descriptor].musicxml`
- Examples:
  - `ii-v-i-in-c__v1.musicxml`
  - `ii-v-i-in-c__v2-inversions.musicxml`
  - `left-hand-shells-g__v3-hand-independence.musicxml`

## Adding a new exercise

1. Create a new folder under `exercises/` using the exercise name.
2. Export the MusicXML file into that folder using the versioned filename.
3. (Optional) Add a short `NOTES.md` with intent, constraints, or practice notes.

## Documentation convention (optional)

- `NOTES.md` inside an exercise folder.
- Keep it short: 3-6 bullets about goals, tempo targets, or iteration notes.
