# Edfinity Homework → Printable PDF (Claude skill)

A [Claude](https://claude.ai) skill that turns an Edfinity homework assignment into a clean,
print-ready PDF: every problem with its point value, blank space to work, and a box for the
final answer. Print it, work it on paper, then type your answers into Edfinity.

![Title page, problem page and optional answer key](docs/images/preview.png)

*Sample output, built from [`examples/edfinity_hw0.tex`](examples/edfinity_hw0.tex). The problems in it are made up for this demo.*

## What it does

1. **Finds the assignment.** You give Claude a Canvas assignment link (or just say "do HW 18").
   It opens the course's Edfinity page in your browser and finds the assignment, including
   past-due ones that Edfinity's default filter hides.
2. **Reads every problem.** It goes through each item and transcribes it exactly (vectors,
   exponents, orientations, endpoints). It takes point values from Edfinity's scoring table,
   and checks that they add up to the assignment total.
3. **Typesets it in LaTeX** using the `exam` class, then **compiles it to a PDF** for you.
   You never touch LaTeX unless you want to.
4. **Checks the layout.** It renders every page and fixes problems like an answer box
   stranded on its own page before handing the PDF over.

It is **read-only on Edfinity**: it never submits answers, turns in the assignment, or
types into answer fields.

## Options

Before it starts, Claude asks three quick questions:

| Question | Choices |
|---|---|
| Work space | Compact · Standard · **Roomy** (default) · One problem per page |
| Title / grading page | **Yes**: cover page with name line, instructions and grade table · No: problems start on page 1 |
| Answer key | **No** (default) · Yes: worked solutions in a separate PDF. *Machine-generated, so it may contain errors.* |

Page breaks are automatic: a problem is never split from its answer box, whatever spacing you pick.
The delivered `.tex` file records your choices at the top (`\workscale`, `\nocoverpage`), so you can
change them and recompile.

| With title page | Without title page |
|---|---|
| ![Title page](docs/images/title_page.png) | ![No title page](docs/images/no_title_page.png) |

## Install

The skill is the [`edfinity-homework-pdf/`](edfinity-homework-pdf/) folder, which contains a single `SKILL.md`.

- **Claude app (claude.ai / desktop):** download this repo, zip the `edfinity-homework-pdf` folder,
  and upload it as a custom skill under Skills in Claude's settings.
- **Claude Code:** copy the folder into your skills directory:
  ```bash
  git clone https://github.com/cranberrygingerale/edfinity-homework-pdf.git
  cp -r edfinity-homework-pdf/edfinity-homework-pdf ~/.claude/skills/
  ```

## Requirements

- Claude with **browser access** (the Claude in Chrome extension, or the Claude desktop app's
  built-in browser), signed in to your school's Canvas. You sign in yourself; Claude never handles
  your password.
- **Code execution with LaTeX** (TeX Live / `latexmk`), which Claude's workspace normally has.
  A LaTeX-compiler connector works as a fallback.

## Usage

> make my Edfinity HW 18 printable

> https://canvas.youruniversity.edu/courses/12345/assignments/67890 turn this into a PDF

You get `edfinity_hwN.pdf`, the `.tex` source, and, if you asked for one, `edfinity_hwN_answer_key.pdf`.

## Notes

- Written and tested against Cal Poly Pomona's Canvas + Edfinity setup. Other schools using
  Canvas with Edfinity should work the same way.
- Edfinity randomizes problem values per student, so each person should generate their own copy.
  Please don't share answer keys for graded homework.
- Not affiliated with or endorsed by Edfinity or Instructure (Canvas).
