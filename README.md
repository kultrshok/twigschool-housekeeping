# Twig's Tinker School of House Keeping

An 11-week, self-paced workshop on cleaning and home upkeep, starting from no prior experience. It is written for ADHD, autistic and AuDHD users and for pathological demand avoidance (PDA): every task states its reason, has a "Done looks like" finish line and comes in three sizes (Crumb, Standard, Great Scott), and there are no "shoulds". Weeks can be taken in any order. The daily, weekly and monthly checklists reset automatically, without streaks or scores.

The host is Twig, a tinker gnome who explains the house as a machine.

The workshop runs from local files in Chrome, Edge or Firefox. It needs no server, installation or account, and sends nothing from the computer. Only outside links (marked ↗) use the internet.

## Contents

1. [Installation](#installation)
2. [Operation](#operation)
3. [Progress data](#progress-data)
4. [Workshop outline](#workshop-outline)
5. [Editing the workshop](#editing-the-workshop)
6. [Folder layout](#folder-layout)
7. [License](#license)
8. [Feedback](#feedback)

## Installation

1. Download the source code zip from the latest release on the GitHub **Releases** page.
2. Extract it to any location.
3. Open `index.html` and select the workshop card. `courses/house/index.html` can also be opened directly and bookmarked.

## Operation

| Control | Function |
|---|---|
| ← and → keys | Previous and next page |
| Goggles button | Cycle the three themes (workshop, parchment, slate) |
| Ctrl+P | Print the current page without the sidebar |

On a phone the page uses a compact top bar, a drop-down week list and horizontally scrollable tables.

## Progress data

Completed items, scores and typed entries are saved in the browser on the local computer.

- **Export** (top bar) writes the backup file `twig-house-progress.json`.
- **Import** restores it in the same or another browser.

> [!NOTE]
> Chrome and Firefox keep separate copies. Clearing the browser's site data erases progress; export a backup first.

## Workshop outline

| Section | Content |
|---|---|
| Start here | Workshop conventions, the three sizes, handling demand resistance, sensory toolkit |
| Phase 1, Brain and Bench | Cleaning kit, hazardous chemical combinations (never-mix list), organizing systems |
| Phase 2, The Shell | Floors, walls, windows and vertical surfaces |
| Phase 3, Rooms, Routines and Machines | Kitchen and bathroom, dishes, laundry, bedrooms, appliance maintenance |
| Phase 4, The Full House Special | Deep clean for a house with pets; cleaners from the garden and pantry |
| Toolbox | Self-resetting checklists, seasonal and yearly jobs, Rescue Mode, sleep help, quick-reference card, free resources, progress board, house log |

The text assumes a household with pets and flags climate-specific items (hard water, dust, heat, storm season).

## Editing the workshop

The source is `courses/house/course.md`. Building requires Python 3 and no extra packages. Run from the repository folder.

Command Prompt or shell:

```
python tools/build_course.py
```

The build regenerates `courses/house/course.js`, `courses/house/index.html` and the launcher list.

> [!NOTE]
> Edit only `course.md`; generated files are overwritten on each build. Keep the `id:` line at the top unchanged, or saved progress no longer matches the course.

## Folder layout

| Path | Content |
|---|---|
| `index.html` | Launcher |
| `courses/house/` | `course.md` (source) and the generated page |
| `courses/catalog.js` | Generated workshop list for the launcher |
| `framework/` | Shared engine, widgets, theme and Twig art |
| `tools/build_course.py` | Workshop builder |
| `LICENSE` | MIT, covering code, text and art |
| `CREDITS.md` | Attribution |

## License

[MIT](LICENSE) covers code, workshop text and artwork. Twig and the signs are by **Emacartoon**, released under MIT. The icons and textures are original to this project. See [CREDITS.md](CREDITS.md).

## Feedback

This is a public test. Report errors, breakage or content that does not work for a reader by opening an issue on the GitHub repository.

> [!NOTE]
> This is general household information, not medical, veterinary or professional advice. Follow product labels, appliance manuals and a doctor's or veterinarian's advice. US Poison Control: 1-800-222-1222.
