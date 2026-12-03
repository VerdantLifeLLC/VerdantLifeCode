# The Lattice Chronicles

An epic fantasy LitRPG series about two estranged brothers, Lex and Antho, the hidden System that rules their world, and the father who sealed their power away.

| Book | Chapters | Words | 6 x 9 pages |
|---|---|---|---|
| **Book One: The Sorcerer's Reckoning** | Prologue, 40 chapters (Part One: The Awakening; Part Two: The Shadow's Descent) | ~216,000 | 703 |
| **Book Two: The Sorcerer's Legacy** | Prologue, 37 chapters, an Interlude and an Epilogue (Part One: The Key of Shadows; Part Two: Echoes of the Past) | ~196,000 | 659 |
| **Book Three: The Sorcerer's Hollow** | Prologue, 37 chapters, an Interlude and an Epilogue (Part One: A Light in the Window; Part Two: The Moth and the Flame) | ~200,000 | 713 |
| **Book Four: The Sorcerer's Crown** | Prologue, 37 chapters, an Interlude and an Epilogue (Part One: The Last Thread; Part Two: The Grey Country) | ~242,000 | 806 |
| **Book Five: The Sorcerer's Dawn** | Prologue, 37 chapters, an Interlude and an Epilogue (Part One: The Open Edge; Part Two: The Sorcerer's Dawn) | ~191,000 | 704 |

The series is complete in five books. Book Five, *The Sorcerer's Dawn*, ends the Lattice Chronicles; Books Four and Five were rewritten (more leveling mechanics, Hollowcast Vessels that bank experience past the Wall at 99, and Seren Harrow's turn from hero to villain); the rewrite is in `BIBLE.md` section 13 (13.6 is the Book Five end state), and the series end-state is at the bottom of `CONTINUITY.md`.

## Files

| Path | What it is |
|---|---|
| `book1/chapters/` to `book5/chapters/` | The manuscripts, one Markdown file per chapter |
| `BIBLE.md` | Series bible: the System's rules, world, characters, secrets, chapter plans (7b is the revised Book Two plan; 9 is the arc for Books Three to Five; 10 to 10c are the Book Three plan and changes; 11 to 11.4 are the Book Four plan and changes; 12 to 12.3 are the Book Five plan and changes; 13 to 13.6 are the Books Four and Five rewrite, which supersedes 11 and 12) |
| `CONTINUITY.md` | Running ledger of levels, stats, skills, items and plot facts, chapter by chapter |
| `ORIGINAL-OUTLINE.md` | The author's original outline both books grew from |
| `build.py` | Builds the KDP 6 x 9 paperback interiors (PDF) and Word files |
| `output/` | The built books: `*-KDP-6x9-Interior.pdf` (upload-ready interior) and `*-KDP-6x9.docx` (editable), plus `*-KDP-7x10-*` for 7 x 10 editions |
| `covers.py` | Builds the covers: full-wrap KDP paperback covers (back, spine and front, 0.125 in bleed, spine sized from the interior page count), a 6 x 9 front cover and a 1600 x 2560 Kindle cover |
| `output/covers/` | The built covers |
| `fonts/` | EB Garamond, Cinzel and IBM Plex Mono (SIL Open Font License); DejaVu Sans / Sans Mono as glyph fallback (see `DejaVu-LICENSE.txt`) |

## Building

```
pip install reportlab python-docx fonttools
python3 build.py              # both books, PDF + DOCX
python3 build.py book2        # one book
python3 build.py book3        # Book Three (author The Skill Junky, published by Verdant Life LLC)
python3 build.py book4        # Book Four (same; 11/14.2 type, no blank pages, ISBN 9798140949440 = 806 pages)
python3 build.py book5        # Book Five (0.9 in gutter, no blank pages = 704 pages; back page reads THE END)
python3 build.py book4 --trim 7x10   # Book Four, 7 x 10 edition: 736 pages
python3 build.py book1 --pdf-only
python3 covers.py             # covers for both books (white paper)
python3 covers.py book2 --paper cream
python3 covers.py book3              # KDP width 13.968 is set in covers.py
python3 covers.py book4 --paper groundwood   # 806 pages: 1.941 in spine, 14.191 x 9.25 in
python3 covers.py book5 --paper groundwood   # 704 pages: 1.695 in spine, 13.945 x 9.25 in
python3 covers.py book4 --trim 7x10  # 7 x 10 wrap, 736 pages: 16.022 x 10.25 in (kdp_width_7x10)
```

Interior spec: 6 x 9 in trim, no bleed, mirrored margins (inside 0.85 in, outside 0.6 in, top 0.8 in, bottom 0.75 in), EB Garamond 11.5/15.2, chapters open on recto, running heads and folios. Books Four and Five override this for KDP's 701-828-page rule (0.875 in minimum gutter): inside 0.9 in, outside 0.55 in, no blank pages. Book Four also sets 11/14.2 type with 0.75/0.7 in top/bottom margins to stay under KDP's 812-page groundwood limit. System panels (`:::system`, `:::root`, `:::error`) are set in IBM Plex Mono.

7 x 10 edition (`--trim 7x10`, Book Four so far): inside 0.95 in, outside 0.7 in, top 0.85 in, bottom 0.8 in, EB Garamond 12/16. Files are named `*-KDP-7x10-Interior.pdf`, `*-KDP-7x10.docx` and `covers/*-KDP-7x10-Paperback-Cover.pdf`; the 6 x 9 files are unchanged.

## Manuscript conventions

- Optional first line `@@PART Part One: Title` starts a new part.
- `# Title` is the chapter title. Titles beginning with Prologue, Epilogue or Interlude are unnumbered.
- `---` is a scene break. `*italic*`, `**bold**`. Lines starting with `>` are verse.
- `:::system` (silver Lattice), `:::root` (gold Root/Ember) and `:::error` (corrupted) open a boxed System panel, closed by `:::`. Keep panel lines to 44 characters or fewer.
