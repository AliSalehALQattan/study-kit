<img src="docs/banner-v2.png" alt="Study Kit, shown as an exam answer sheet with pencil-filled bubbles" width="100%">

A Claude skill that turns your lecture slides into one page you can actually study from: a summary, a cheat sheet, flashcards, a quiz and code practice, all built from your own slides.

<img src="docs/header-1-v2.png" alt="How it works" width="100%">

1. **Attach your slides.** PowerPoint or PDF, any subject.
2. **Ask for a kit.** Name the exam and the chapters:
   > Make me a study kit for my midterm, chapters 1 to 5.
3. **Study.** You get one HTML file. Open it in any browser, on a laptop or a phone, with or without internet.

<img src="docs/header-2-v2.png" alt="What's inside" width="100%">

| Tab | What you get |
|---|---|
| **Start here** | A study plan sized to the time you have left |
| **Chapter summary** | The big idea in plain words, then the facts from your slides |
| **Cheat sheet** | Every chapter on one page, for the last ten minutes |
| **Flashcards** | Flip, then mark it; the ones you miss come back |
| **Quiz** | Multiple choice with instant feedback and the reason for every answer |
| **Code practice** | Fill in the blanks or write it yourself (programming courses only) |

Built the way exams test you:

- **Big idea first:** every chapter opens in plain words, so you can start from zero.
- **Traps are flagged:** the tricks multiple-choice questions rely on are marked.
- **Every answer explained:** right or wrong, you see why, then review your mistakes.
- **Nothing invented:** content comes from your slides. Slides that are only images are flagged for you to check.

<img src="docs/header-3-v2.png" alt="See it in action" width="100%">

<table>
<tr>
<td width="50%"><img src="docs/screen-summary.png" alt="Chapter summary with a big-idea box and an exam-trap box"><br><sub><b>Chapter summary:</b> big idea first, exam traps in orange</sub></td>
<td width="50%"><img src="docs/screen-flashcards.png" alt="Flashcard view with chapter filters"><br><sub><b>Flashcards:</b> filter by chapter, keyboard shortcuts</sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/screen-quiz.png" alt="Quiz question answered correctly with an explanation"><br><sub><b>Quiz:</b> instant feedback with the reason</sub></td>
<td width="50%"><img src="docs/screen-code.png" alt="Fill-in-the-blank code exercise being checked"><br><sub><b>Code practice:</b> blanks checked as you type</sub></td>
</tr>
</table>

<sub>Screenshots use the built-in sample content. Your kit is filled from your own slides.</sub>

<img src="docs/header-4-v2.png" alt="Install" width="100%">

**Claude apps (web and desktop):**

1. Download [study-kit.zip](https://github.com/AliSalehALQattan/study-kit/releases/latest/download/study-kit.zip). Don't unzip it.
2. In Claude, open **Settings**, find **Skills**, and upload the zip.

**Claude Code:** add this repo as a plugin source, then install it:

```
/plugin marketplace add AliSalehALQattan/study-kit
/plugin install study-kit@study-kit
```

Then attach your slides and ask for a study kit.

### Files

```
.claude-plugin/plugin.json       plugin metadata
.claude-plugin/marketplace.json  lets Claude Code install the plugin from this repo
skills/study-kit/SKILL.md        instructions Claude follows
skills/study-kit/template.html   the page template (open it in a browser to try it)
docs/                            images for this README
```

### Contributing

Ideas and fixes are welcome. Open an issue or a pull request.
