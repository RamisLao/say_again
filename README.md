# Say Again?

A small local web app that turns a translator's past work into a searchable archive. You upload pairs of documents (an original and its translation), and then search for any word or phrase to see **how you translated it before**: each paragraph where it appears, side by side with its matching paragraph in the translation.

## Context

I built this in 2020 for a friend who works as a translator. Her past translations were spread across Word and PDF files, and finding how she had translated a term months earlier meant opening them one by one. Say Again? lets her search all of them at once, in Spanish, English and French.

## How it works

**1. Upload.** You upload an original document and its translation (`.docx` or `.pdf`) and pick the language of each. The app extracts the text, including Word footnotes, splits it into paragraphs, and saves them to a SQLite database.

**2. Index.** Every word of every paragraph goes into a word index, split into one table per language and first letter (`en_a`, `en_b`, … `fr_z`), so a search only looks in a small table.

**3. Search.** You type a word or phrase. The app finds every paragraph that contains it, and ranks them: paragraphs with the **whole phrase** come first, then the ones with most of its words. You can search all documents or only one, and set how many results you want.

**4. Match each paragraph to its translation.** This is the core of the app. An original and its translation rarely have the same number of paragraphs, so paragraph 40 in one is not always paragraph 40 in the other. For each paragraph it found, the app:

- machine-translates it with Google Translate, to get a rough version in the other language;
- starts at the same position in the translated document, and searches outward, one paragraph up and one down at a time;
- compares each candidate with the rough translation, and stops at the first one that's similar enough.

The result is the original paragraph next to the real human translation, not the machine one. The rough translation is only used to find it. Short paragraphs, where this matching is less reliable, get a warning.

**5. Manage.** An archive page lists every document in the database, and you can delete any of them, with their paragraphs and index entries.

## Project structure

| File | What it does |
|---|---|
| [`say_again.py`](say_again.py) | Starts the local server and opens the app in the browser |
| [`api.py`](api.py) | The app's endpoints: upload, process, search, list and delete documents |
| [`process_files.py`](process_files.py) | Text extraction from Word and PDF files, and paragraph splitting |
| [`db.py`](db.py) | The SQLite databases: paragraphs, word index and processed documents |
| [`translate.py`](translate.py) | Search, ranking and paragraph matching |
| [`static/`](static/) | The three pages: upload, search and archive |

## Running it

The app runs on **Python 2.7**. The Conda environment is in [`translator.yml`](translator.yml); the main libraries are Bottle, pdfminer, googletrans and Unidecode.

```
conda env create -f translator.yml
conda activate translator
python say_again.py
```

The app opens at `http://localhost:8014/`. Searching needs an Internet connection, for the machine translation step. Everything else, including your documents, stays on your computer.

> ⚠️ This is a 2020 project, and the unofficial Google Translate library it uses has changed since then, so the search step will most likely need updating to work today.

## Built with

Python · Bottle · SQLite · pdfminer · googletrans · Bootstrap · jQuery
