# CMU Typewriter Slashed

A fork of CMU Typewriter Text with a slashed zero so `0` is distinguishable
from `O`. Four variants: Regular, Bold, Italic, Bold Italic.

The `.sfd` files are the source of truth; the `.ttf` files are generated
artifacts and must be regenerated whenever the SFDs change.

## Modifications from upstream

Baseline: the CMU Typewriter Text TTFs from cm-unicode 0.7.0, as packaged
by the AUR `ttf-cm-unicode` 0.7.0-3 (`cmuntt.ttf`, `cmuntb.ttf`,
`cmunit.ttf`, `cmuntx.ttf`). Against that baseline, every glyph set and
every advance width is identical (still 525 units, fully monospaced). The
complete list of intentional differences:

| Change | Variants | Details |
|---|---|---|
| Slashed zero | all | `zero` (U+0030) gets a diagonal slash as an extra contour. This is the only glyph whose shape differs from upstream. |
| Family name | all | `CMU Typewriter Text` → `CMU Typewriter Slashed` in the `name` table, so it can be installed next to the original. |
| Line metrics | all | Typo ascender/descender/line gap `775/-225/200` → `800/-200/0`; hhea and win ascent/descent → `800/200` (upstream `827/233` regular, `866/230` bold); `USE_TYPO_METRICS` (fsSelection bit 7) set. Gives a uniform ~1000-unit line height in every app instead of 1060–1096. |
| Private Use Area cmap entries removed | all | U+E000–U+F8FF mappings dropped (298 in Regular, 164 in Bold and Italic, 160 in Bold Italic). These were LaTeX TS1 alternates (e.g. `dieresis.ts1`) that made fontconfig claim Nerd Font codepoints and blocked fallback to symbol fonts. The glyphs remain in the font and are reachable by name. |
| Weight class | Regular, Italic | `Weight: Medium` / `usWeightClass` 500 → `Regular` / 400 (Bold variants stay 700). Required for Emacs: at 500 its default `:weight normal` face rejects the family and silently falls back to another monospace font (verified with Emacs 31.1 pgtk). |

### Incidental differences (FontForge round-trip, not edits)

Regenerating from SFD through FontForge also produces these:

- `OS/2` table version 1 → 4; panose and `xAvgCharWidth` (Bold, Bold
  Italic) recomputed.
- Embedded bitmap strikes (`BDF `, `EBDT`, `EBLC`, Regular only) and the
  `TeX ` table are dropped; an empty `MATH` table appears in Italic and Bold
  Italic.
- A few glyphs (e.g. `uni02DE`, `uni01C4`) are offset by 1 unit and some
  composite glyphs are stored as references instead of outlines. They render
  identically.
- `GPOS` and `post` are regenerated.

To re-verify, compare outlines and tables against the upstream TTFs with
fontTools (e.g. `DecomposingRecordingPen` per glyph, plus `OS/2`/`hhea`).

## Editing the font

1. Edit the SFD in FontForge:

   ```bash
   fontforge ~/cmu-typewriter-slashed/fonts/CMUTypewriterSlashed-Regular.sfd
   ```

2. Re-export every TTF (run from this directory):

   ```bash
   for f in *.sfd; do
     fontforge -lang=ff -c 'Open($1); Generate($2)' "$f" "${f%.sfd}.ttf"
   done
   ```

3. Commit and push the source repo:

   ```bash
   git add -A && git commit -m "..." && git push
   ```

4. Bump the submodule pointer in `~/dotfiles`:

   ```bash
   cd ~/dotfiles/.local/share/fonts/cmu-typewriter-slashed && git pull origin master
   cd ~/dotfiles && git add .local/share/fonts/cmu-typewriter-slashed
   git commit -m "Bump cmu-typewriter-slashed submodule"
   ```

5. Install the new TTFs and refresh the fontconfig cache:

   ```bash
   ~/dots_hooks/install_fonts.bash
   ```

   This script copies every `.ttf` under `~/dotfiles/.local/share/fonts/**/`
   into `~/.local/share/fonts/` and runs `fc-cache -f`.

6. Reload any running apps so they pick up the new glyphs:

   - Waybar:   `pkill -x waybar && nohup waybar >/dev/null 2>&1 & disown`
   - Dunst:    `pkill dunst` (auto-restarts via dbus activation)
   - Kitty / foot / alacritty: open a new window
   - Emacs:    restart the frame

## Fresh-machine install

`~/dots_hooks/hooks_setup.bash` calls `install_fonts.bash` at the end, so on
a freshly cloned dotfiles tree (`git clone --recurse-submodules`) just run:

```bash
~/dots_hooks/hooks_setup.bash
```

## Family renaming

If you ever rename the family (e.g. spin off another variant), update the
SFDs *before* re-exporting so the TTF `name` table stays consistent:

```bash
sed -i 's/OldName/NewName/g' *.sfd
```

Check with `grep` first — a global replace inside an SFD can hit string
literals you didn't mean to touch.
