# TasmaniaWeb

TasmaniaWeb is a lightweight, self-contained, deployable browser note-taking web application built with vanilla HTML, CSS, and JavaScript.

---

![TasmaniaWeb](https://raw.githubusercontent.com/mdbench/TasmaniaWeb/master/demo.png)

---

## Functionality

- **Note Creation, Editing, and Auto-Save:** Create new notes, edit titles and bodies, and rely on automatic debounced saving with live word and character counts.
- **Organization, Search, and Filtering:** Pin important notes to the top of the list, assign comma-separated tags, and filter notes by keyword search, tag, or pin status.
- **Formatting Snippets:** Insert quick formatting snippets (`H1`, `Bold`, `List`, and `Code`) directly at the cursor position in the note editor.
- **Local IndexedDB Persistence:** Store notes locally in the browser using IndexedDB (`TasmaniaWebDB`), supporting offline use without external server dependencies.
- **JSON Export:** Export stored notes as a timestamped `.json` backup file directly from the browser.
- **10 Selectable Themes:** Switch between 10 built-in themes—defaulting to **Light Clay** alongside **Dark Clay**, **Tasmanian Red Ochre**, **Cradle Slate & Rust**, **Huon Pine & Terracotta**, **Basalt & Copper**, **Sandstone & Kiln**, **Obsidian & Vermilion**, **Eucalyptus & Clay**, and **Ironbark & Ember**—persisted in `localStorage`.
- **Responsive Mobile & Desktop Layout:** Adapts to mobile screens with a collapsible slide-out notes drawer and touch-friendly controls.

## Why is it called TasmaniaWeb?

The modern notepad was invented in 1902 by J.A. Birchall in Launceston, Tasmania, Australia. TasmaniaWeb was developed to provide a notepad experience using web technologies.

## Why do we need it?

Browsers have become state-of-the-art applications, allowing many tools to run with broad compatibility using a fraction of the codebase size and energy of native app store software. TasmaniaWeb is compact and designed to run locally in the browser without relying on remote cloud backends.

## Due-Outs

- Create Export to Cloud Storage Feature

## Want to contribute?

Send me a pull request.