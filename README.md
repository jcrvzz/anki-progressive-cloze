# Anki Progressive Cloze

A cloze note type for [Anki](https://apps.ankiweb.net/) that lets you ask for hints a little at a time. A normal cloze shows either `[...]` or the whole answer. This one lets you reveal the answer one letter at a time, so you only take as much help as you need.

No add-ons required. It's just a template and a stylesheet.

## How it works

**Front of the card**

- Every word of the hidden answer appears as its own blank line, so you can see how many words the answer has.
- Short connecting words (*the, of, in, to, and…*) stay visible. For example, `Treaty of Versailles` shows as `____ of ____`.
- If the cloze has a hint (`{{c1::answer::hint}}`), the hint is shown instead.
- **Click the cloze** to switch it to one underscore per letter (`______ of __________`).
- **Click any word** to reveal one random letter of it. Keep clicking for more letters until the word is complete.
- Images inside a cloze are hidden behind a blank line too.
- A trailing period at the end of a sentence is removed, so it doesn't give away where the answer ends.

**Back of the card**

- The full sentence with the answer highlighted.
- **Extra Information** is folded away behind a small `[ + ]` toggle that turns into `[ - ]` when open. It's there when you want it and stays out of the way when you don't.
- **Image** is shown large: as big as it can be while staying on screen, never cropped or stretched. Tap the image to view it full-screen, and tap again to close.

**General**

- A dark night mode for Anki desktop and AnkiDroid.
- Tighter spacing on AnkiDroid, which otherwise adds large gaps between paragraphs and list items.
- An optional `scroll-table` class for long tables. Wrap a table in `<div class="scroll-table">…</div>` and it scrolls, with a header row that stays visible at the top.
- Supports cloze numbers `c1` to `c20`.

## Why use it

- **Hints you control:** you get exactly as much help as you need, without seeing the whole answer. That makes it easier to grade yourself honestly.
- **Structure without the answer:** seeing the number of words and the small connecting words is often enough to jog your memory.
- **Works with your existing notes:** it uses standard Anki cloze syntax, so you can switch existing cloze notes to this note type.
- **Nothing to install:** plain HTML, CSS and JavaScript, so it syncs like any other note type.

## Fields

| Field | Purpose |
|---|---|
| `Front Description` | The text with clozes (`{{c1::...}}`). |
| `Extra Information` | Optional notes, shown behind the `[ + ]` toggle on the back. |
| `Image` | Optional image, shown large on the back. |

## Installation

### Easiest: import the package

Download [`progressive_cloze.apkg`](https://github.com/jcrvzz/anki-progressive-cloze/releases/latest/download/progressive_cloze.apkg) from [Releases](https://github.com/jcrvzz/anki-progressive-cloze/releases) and double-click it, or use **File → Import** in Anki. This adds the **Progressive Cloze** note type and a small "Progressive Cloze – Samples" deck with 3 example notes. You can delete the deck afterwards; the note type stays.

### Manual setup

1. In Anki, go to **Tools → Manage Note Types → Add**, choose **Add: Cloze**, and give it a name.
2. Click **Fields** and set up the fields from the table above. Rename the default `Text` field to `Front Description`, and the default `Back Extra` field to `Extra Information`.
3. Click **Cards** and paste in the files:
   - `front_template.html` into **Front Template**
   - `back_template.html` into **Back Template**
   - `styling.css` into **Styling**
4. Save, and start adding notes with this note type.

## Customising

- **Image size:** change `width: 90vw` and `height: 70vh` under `.card-image img` in `styling.css`.
- **Font size:** change `--base-font-size` at the top of `styling.css`.
- **Words left visible:** edit the `STOPWORDS` list at the top of the script in `front_template.html`.

## Other Anki tools by me

- [Card Pulse](https://github.com/jcrvzz/anki-card-pulse): an add-on that shows when you last saw a card and the interval it got, on the answer side.
- [Card Length Inspector](https://github.com/jcrvzz/anki-card-length-inspector): an add-on that finds notes with too many words or characters, so you can shorten or delete them.
