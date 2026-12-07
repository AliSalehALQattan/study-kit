---
name: "study-kit"
description: "Build an interactive study kit (summary, cheat sheet, flashcards, MCQ quiz, code practice) as one self-contained HTML page from course slides or PDFs before a quiz or exam."
---

# Study Kit

Use this when the user asks for a "study kit" (or "like the one you made before") for a quiz, midterm, lab test or final. The output is ONE self-contained interactive HTML page.

## Template

`template.html`, in the same folder as this file, is the approved format. Read it first and copy its CSS, header/nav markup and the whole `<script>` logic. Replace only:

- the `{{...}}` placeholders (title, subtitle, exam format line),
- the sample content in the Start / Summary / Cheat sheet sections,
- the data arrays `CW`, `CARDS`, `QUIZ`, `FILL`, `WRITE`.

## Workflow

1. **Get the material.** Use the files the user attached (pptx/pdf). Extract all slide text (python-pptx for .pptx; PDF tools for .pdf). Note which slides are image-only (code/diagrams) and tell the user at the end that those parts were reconstructed and should be checked against the slides. If no files are attached, ask for them; don't guess the content.
2. **Get the exam context.** Course name, exam type, chapters/weeks covered, date and how much time the user has to study. Use what the user said; ask briefly for anything missing that matters (the date and time left are optional).
3. **Write the page** to a file in the working folder (e.g. `<course>-kit/index.html`). Syntax-check the extracted `<script>` with `node --check` before delivering, if Node is available.
4. **Deliver.** If an artifact/publishing tool is available, publish the page privately (title like "<Course> <Exam> Study Kit (<Chapters/Weeks>)", icon "book"). Otherwise give the user the file path to open in a browser. Reply briefly: what's inside (counts) and any slides that were images.

## Page spec

Dark theme, Inter + JetBrains Mono, header with title, a one-line subtitle (course · chapters · exam date) and tab buttons. Tabs:

1. **Start here**: a timed study plan for the time the user has left, a table "the chapters in one picture" (chapter · topic · one-line idea), and the auto-filled "What's inside" count line.
2. **Chapter summary** (or "Course summary" by week): a clickable TOC grid, then one card per chapter/week. Start each with a blue **Big idea** box in plain words (assume the reader may be starting from zero), then the exact facts from the slides with headings, lists, tables and syntax-highlighted code (`.k` keyword, `.s` string, `.c` comment). Orange **Exam trap** boxes for everything MCQs are built around. Include the slides' own comparison tables. Diagrams as `pre.uml` boxes.
3. **Cheat sheet**: one card per chapter, dense bullets, for last-minute review.
4. **Flashcards**: `CARDS = [[chapter, front, back(html)], ...]`, ~10–14 per chapter. Chapter filter chips, flip on click/Space, "Got it" / "Again" (Again re-queues at the end), progress bar, arrow keys, shuffle & restart.
5. **Quiz (MCQ)**: `QUIZ = [[chapter, question(html), [options], correctIndex, explanation], ...]`, ~10–13 per chapter. Chapter chips + "All"; options shuffled; instant green/red feedback with explanation; final score with a verdict and a "Review your mistakes" list; retry.
6. **Code practice** (programming courses only): `FILL = [[chapter, title, instructions, code with [[answer|alt]] blanks]]` rendered as inline inputs with Check / Show answers / Reset (whitespace-insensitive, Enter to check); `WRITE = [[chapter, title, task(html), model answer, checklist[]]]` with a textarea (Tab inserts 4 spaces), a model-answer toggle and a self-marking checklist. For non-coding subjects, delete this tab's nav button and section.

Chips are generated from the keys of `CW` (chapter/week numbers) plus 0 for "All". Set `CHIP_WORD` to "Week" for week-based courses.

## Content standards

- Cover every slide topic, using the slides' wording for definitions and lists.
- Prioritise likely questions: definitions, true/false traps, "what's the output", "does it compile", comparison tables.
- Every quiz explanation says *why*, in one or two plain sentences. Double-check every answer key and expected output by tracing the code.
- Escape `<` `>` in HTML strings (`ArrayList&lt;Integer&gt;`). In FILL code, never put `[[` directly after `[` (write `int[ [[n]] ]`).
- Don't put personal details (the user's name, student ID, email, institution) in the page unless the user asks.
- English (or the user's language), simple and direct, no filler.
