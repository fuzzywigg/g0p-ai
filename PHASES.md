# Aesop phase map

Every g0p.ai fable uses the same seven `---` sections, in this order. Templates (how Geryon the crab moves through the theater) are shared. Only the **imagery** — wall copy, badges, encore title — is unique to that episode.

Source of truth: `js/phases.mjs`. 0006 paint: `js/fables/0006.mjs`. Composer: `js/tableaux.mjs`.

| # | `phase:` | Title | Template | Frames | Motion |
|---|----------|-------|----------|--------|--------|
| 1 | `hook` | Hook | `spotlight` | 1 | Crab steps into the light with the epigraph. |
| 2 | `room` | The Room | `set` | 1 | The world as it seemed — Geryon on the set. |
| 3 | `itch` | The Itch | `unease` | 1 | Something is one off. The crab notices. |
| 4 | `turn` | The Turn | `breakthrough` | 2 | Race-car at the false picture, then smash through into the true one. Split after the first caption of the section. |
| 5 | `craft` | The Craft | `scar` | 1 | The concrete scar — the work, the retract. |
| 6 | `moral` | The Moral | `lesson` | 1 | Geryon holds the portable rule. |
| 7 | `encore` | The Encore | `curtain` | 2 | Side-stage entrance in front of a curtain, then a bow to an audience of crabs. Last two captions are the bow. |

These headings are the ones on the public Aesop pages (Room / Itch / Turn / Craft / Moral / Encore) plus the cold-open Hook.

## Episode file

```
episode: <new-storage-id>
title: …
---

phase: hook

[Geryon] …

---

phase: room
…
```

`---` order **is** the phase map. The `phase:` key is required in spirit and checked against the enum.

## New fable

Use one storage id, <id>, for every file: a four-digit id such as 0008 or a provisional id such as p01. The <new-storage-id> in the example above is a placeholder. The menu shows a separate viewer number, which is the episode's rank after sorting the storage ids. See [README.md](README.md#now-playing). Only add hub-approved public episodes. Never publish episode 0005.

1. Add episodes/<id>-….txt with seven sections labeled phase: hook … phase: encore. Set the file's episode: header to <id>.
2. Add js/fables/<id>.mjs exporting { episode, title, imagery } keyed by those phase ids. For turn, set approach and breakthrough walls (and burst copy for the smash frame). For encore, set title and footer.
3. Import that module in js/fables/bank.mjs and add it to FABLE_BANK under <id>. FABLE_IMAGERY in index.html is only the opening paint for 0006; selecting another episode loads its paint from FABLE_BANK.
4. After hub approval, add an entry to HUB_APPROVED_PUBLIC_BANK in js/catalog.mjs with the same id, the title, source, script path, hubApproved: true, and public: true. The player fetches the script named by this entry.
5. If the episode has recorded narration, add audio/<id>.mp3 and an entry keyed by <id> in audio/manifest.json, keeping the manifest in menu order. Follow an existing entry for src, title, leadCaptions, duration, phaseAt, and cues. List the episode in [README.md](README.md) and run npm test.

Geryon stays the crab. After the first click, recorded narration plays from audio/manifest.json when the episode is listed there. Browser speechSynthesis is the fallback when there is no manifest entry, audio fails, or the listener is muted.

Preview ASCII:

```bash
node scripts/preview-phases.mjs
```
