# Syntax tree builder

A browser tool for building generative syntax trees with interlinear glosses. Built with Semitic languages in mind, it also works for English, German, French, Russian and other languages.

**Open it:** https://andreypshenitskiy-hub.github.io/syntax-tree-builder/

Nothing to install. The whole tool is one HTML file, and your work is saved in your own browser.

## What it does

- **Splits words into morphemes.** Hebrew קניתי, העוגה or שאשתי are several syntactic heads each. Mark affixes with `-` and clitics with `=`, as in `ש=אשת-י`.
- **Glosses each morpheme.** Category, meaning, transliteration, root or lemma, and grammatical features. The features include binyan/stem, conjugation (qatal, yiqtol, wayyiqtol), tense, aspect, mood, voice, person, number, gender, case, state and definiteness. Glosses follow the Leipzig conventions (`love.QAL.PTCP.SG.F`).
- **Builds the tree bottom-up.** Drag one node onto another to merge them. Merge three or more nodes at once with "Select several".
- **Adds silent material:** T, C, v, D and Asp heads, pro, PRO, null operators, traces, and ellipsis sites.
- **Draws movement.** Drag a node onto a node above it that contains it. A trace or a struck-through copy stays behind, with a coindex and an arrow.
- **Offers display options:** left-to-right or right-to-left trees, traces or copies.

## Frameworks

- **X-bar.** Bar levels are part of the label. *Project* builds X → X′ → XP above a head in one step. Drop the complement on X′ and the specifier on XP. *Set bar levels from the tree* relabels every node as XP or X′ according to the structure.
- **Bare phrase structure.** Merge is strictly binary, and there are no unary projections. You choose only the category. Whether a node is maximal (XP) or not (X) is computed from the tree. Nodes can optionally be labelled with their head word, for example {saw, {saw, Mary}}.
- **Flat.** Any number of daughters, for descriptive trees. Drop a node on a phrase to add it as a daughter.

In X-bar and bare phrase structure, every phrase is checked for exactly one daughter of its own category, its head. A phrase that fails is marked in red.

## Languages

Modern Hebrew, Biblical Hebrew, Aramaic, Syriac, Arabic, Akkadian, Ge'ez, Ugaritic, English, German, French and Russian, plus an "Other language" profile with every feature.

**Ugaritic** can be typed in cuneiform with the on-screen keyboard, or typed in Latin transliteration and converted. Cuneiform words are transliterated automatically.

## Outputs

- **Tree image:** PNG or SVG, with the interlinear gloss and free translation under the tree.
- **Labelled brackets**, for example `[TP [DP_j pro] [T′ …]]`, with the gloss below.
- **Interlinear gloss** as a table that pastes into Word or Google Docs.
- **LaTeX:** a `forest` tree with movement arrows, and a `gb4e` gloss.
- **Project file (JSON)** to save, reload or share an analysis.

## Quick start

1. Choose the language, paste a sentence and press **Build words**.
2. Tap a word to set its category, meaning and features, and to split off prefixes and suffixes.
3. Drag nodes onto each other to build constituents, then label them: Phrase, Intermediate or Head.
4. Use **+ Silent** for empty heads and null elements. To show movement, drag a constituent up to its landing site.
5. Export from the **Outputs** section.

Keyboard: `Ctrl+Z` undo, `Ctrl+Shift+Z` redo, `M` merge, `Delete` delete, `Esc` clear the selection.

## Running it locally

Download `index.html` and open it in any modern browser. It needs internet access only for the web fonts (Noto Serif, Noto Serif Hebrew, Noto Naskh Arabic, Noto Sans Syriac, Noto Serif Ethiopic, Noto Sans Ugaritic).

## License

[MIT](LICENSE) © 2026 Andrey Pshenitskiy
