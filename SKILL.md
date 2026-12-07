---
name: edfinity-homework-pdf
description: Turn an Edfinity homework assignment (opened from Canvas) into a print-ready LaTeX PDF titled 'Edfinity Homework N', with point values, adjustable work space and answer boxes. Use whenever the user shares a Canvas/Edfinity assignment link or asks to make their homework printable.
---

# Edfinity homework -> printable LaTeX PDF

Goal: read every problem of one Edfinity assignment, typeset it in an exam-like layout (optional title/grading page, point values, blank work space, boxed answer slots), compile it to a PDF, check the layout visually, and send the PDF plus the .tex. Always deliver a compiled, print-ready PDF; the user does not want to compile it themselves. Build an answer key only if the user asks for one (see step 0).

**Naming:** never call the document an "exam". The title and running header say **Edfinity Homework N** (N = the assignment number, e.g. 17). Files: `edfinity_hwN.tex`, `edfinity_hwN.pdf`, `edfinity_hwN_answer_key.pdf`.

## 0. Ask three questions up front

At the start (alongside the first browser steps, not blocking them), ask in **one** AskUserQuestion call:

1. **Work space**
   - Roomy (Recommended): `\workscale` 1.5
   - Standard: 1
   - Compact: 0.8
   - One problem per page: work space fills each page (`\onepageperproblem`)

   ("Extra roomy" = 2 if they type it.)
2. **Title / grading page?**
   - Yes (Recommended): cover page with title, name line, instructions and a grade table; problems start on page 2.
   - No: compact title and name line at the top of page 1, problems start right away (`\nocoverpage`).
3. **Answer key?** State in the question that the key is machine-generated and could contain errors.
   - No: blank homework only (faster; skip solving).
   - Yes: also build `edfinity_hwN_answer_key.pdf` with worked solutions; answers may contain errors, so check them against Edfinity.

If there is no answer or no one to ask, use Roomy, with a title page, and no answer key, and say so.

## Ground rules

- This is read-only on Edfinity. Never click **Submit answer**, **Turn in assignment**, **Practice similar**, or type into answer fields. Only open items and read them.
- The user signs in themselves (school SSO, e.g. CPP SSO / Duo). If Canvas redirects to a sign-on page, stop and ask them to sign in in the browser pane, then continue.
- Edfinity randomizes problems per student. The output is for this user's own study; don't suggest distributing their answer key.

## 1. Find the problems

Use the session's browser (built-in browser or Claude in Chrome; same steps). Request site access as prompted for the Canvas host, the SSO host (e.g. idp.cpp.edu) and edfinity.com.

1. The Canvas assignment page is usually a stub ("No additional details", submission shows "No Preview Available"). Note the title, number, due date and course, then open the course's **Edfinity** link in the left course menu (`/courses/<id>/external_tools/<n>`).
2. Edfinity's list defaults to **Active assignments**, which hides past-due ones. If the target isn't listed, switch the filter dropdown to **All assignments** (or **Past**). Typing in the search box and clicking the magnifier also works.
3. Open the assignment. In the wide layout the right sidebar shows **Progress** (e.g. `0/30` = total points) and numbered item circles; click each circle in turn. In the narrow layout (browser pane is small) the sidebar is hidden and Edfinity may reopen on the last item you viewed: use the **<** / **>** buttons beside the item number to step through every item instead, and read the points from each item's Answers table.

### Reading the items

- The Edfinity view is a cross-origin iframe launched by an LTI form POST: `get_page_text`, `read_page` and `find` cannot see inside it, the iframe `src` is `about:blank`, and opening edfinity.com in its own tab is not signed in. Don't spend time on those routes; read each item from a **full-scale screenshot**.
- After clicking an item circle, wait ~3 s before the screenshot (a spinner shows first). Clicks can land on the wrong element while a page loads, so confirm the item number ("N." beside Submit answer) before transcribing.
- `zoom` only crops the downscaled screenshot; it does not magnify. If a character is genuinely ambiguous, take the most plausible reading, check whether it affects the answer, and list it for the user to verify.
- **Point values:** use the **Answers** table under each item (`- / 2`, `- / 4`, or a Points column), not the "(1 point)" label in the problem text. Multi-blank items have one row per blank; sum them. Check the per-problem points add up to the Progress total.
- For multi-blank items (find n, then curl F, then the integral), make each blank group a lettered part with its share of the points.

Transcribe exactly: vectors, exponents, orientations, endpoints, and the order points are traversed in.

## 2. Solve (only if an answer key was requested)

If no key was requested, skip this step and leave each `solution` environment empty (it still produces the blank work space).

Work each problem carefully, then verify every final answer independently in sympy, preferably by a different route than the one in your solution (e.g. parametrize the boundary and compute the line integral directly when you solved with Stokes/Green). Wrap field components with `sympify` so constant components like `0` work with `.subs`. Short solutions: method, key computation, final exact answer. Never enter them into Edfinity.

## 3. Write the .tex

Use the `exam` class with this template (one `\question` per item). The spacing machinery means you never hand-place page breaks between problems: `\qneed`/`\partneed` start a new page only when a problem's statement + work space + answer box won't fit.

```latex
% Edfinity Homework [N] -- [COURSE], [SCHOOL]
%
% WORK SPACE: 0.8 = compact, 1 = standard, 1.5 = roomy, 2 = extra roomy
%   (or: latexmk -pdf -usepretex='\def\workscale{2}' edfinity_hw[N].tex)
\providecommand{\workscale}{[1.5]}
% Uncomment for one problem per page, work space filling the page:
% \def\onepageperproblem{}
% Uncomment to drop the title/grading page (compact title on page 1 instead):
% \def\nocoverpage{}
%
% ANSWER KEY: latexmk -pdf -jobname=edfinity_hw[N]_answer_key -usepretex='\def\withsolutions{}' edfinity_hw[N].tex

\ifdefined\withsolutions
  \documentclass[11pt,addpoints,answers]{exam}
\else
  \documentclass[11pt,addpoints]{exam}
\fi
\usepackage[margin=1in]{geometry}
\usepackage{amsmath,amssymb,bm}
\usepackage{enumitem}
\usepackage{needspace}

\newlength{\worklarge}\setlength{\worklarge}{2.3in}  % multi-point problems
\newlength{\workpart}\setlength{\workpart}{1.3in}    % each part of a multi-part problem
\newlength{\worksmall}\setlength{\worksmall}{1.5in}  % short 1-point problems
\ifdefined\onepageperproblem
  \newcommand{\wk}[1]{\stretch{1}}
  \newcommand{\qneed}[1]{\newpage}
  \newcommand{\partneed}[1]{}
\else
  \newcommand{\wk}[1]{\workscale#1}
  \newcommand{\qneed}[1]{\ifprintanswers\needspace{2in}\else\needspace{\dimexpr\workscale#1+1.8in\relax}\fi}
  \newcommand{\partneed}[1]{\ifprintanswers\else\needspace{\dimexpr\workscale#1+1.1in\relax}\fi}
\fi

\newcommand{\F}{\mathbf{F}} \newcommand{\dr}{\,d\mathbf{r}} \newcommand{\dS}{\,d\mathbf{S}}
\newcommand{\curl}{\nabla\times}
\newcommand{\ansbox}[2][1.6in]{%
  \ifprintanswers\fbox{\parbox[c][0.35in][c]{#1}{\centering $#2$}}%
  \else\fbox{\parbox[c][0.35in][c]{#1}{\hfill}}\fi}

\pagestyle{headandfoot}
\firstpageheader{[COURSE CODE -- NAME]}{}{[TERM]}
\runningheader{[COURSE CODE]}{Edfinity Homework [N]}{Page \thepage\ of \numpages}
\firstpagefooter{}{Page \thepage\ of \numpages}{}
\runningfooter{}{}{}
\headrule
\bracketedpoints
\qformat{\textbf{Problem \thequestion}\hfill\textbf{Points: \totalpoints}}
\renewcommand{\solutiontitle}{\noindent\textbf{Solution:}\enspace}
\unframedsolutions
\SolutionEmphasis{\normalfont}

\begin{document}
\begin{center}
  {\Large\bfseries Edfinity Homework [N]}\\[4pt]
  {\large Due [weekday, date, time]}
  \ifprintanswers\\[4pt]{\large\bfseries ANSWER KEY}\\[2pt]
    {\small\itshape Generated automatically; answers may contain errors. Check them against Edfinity.}\fi
\end{center}

\vspace{0.3cm}
\noindent\makebox[\textwidth]{Name: \enspace\hrulefill\qquad Section: \enspace\makebox[1.2in]{\hrulefill}}

\ifdefined\nocoverpage
  \vspace{0.3cm}
\else
  \vspace{0.5cm}
  \noindent\textbf{Instructions.} Show all work in the space provided. Box your final answers.
  Leave answers exact unless told otherwise.

  \vspace{0.4cm}
  \begin{center}\gradetable[h][questions]\end{center}
  \newpage
\fi
% keep the blank lines above: without them the \vspace calls land mid-paragraph and the
% title block, name line and grade table run together
\begin{questions}

\qneed{\worklarge}                   % before EVERY problem, including the first
\question[4]
[Problem statement]
\begin{solution}[\wk{\worklarge}]
  [Worked solution]
\end{solution}
\hfill $[\text{answer label}] = $ \ansbox{[final answer]}

\qneed{\worksmall}                   % size matches that problem's work space
\question[1]
[...]
\begin{solution}[\wk{\worksmall}] [...] \end{solution}
\hfill $[\ldots] = $ \ansbox{[\ldots]}

% multi-part problem:
% \qneed{\worklarge}
% \question [stem]
% \begin{parts}
%   \part[6] [...] \begin{solution}[\wk{\workpart}] [...] \end{solution}
%   \hfill $[\ldots]=$ \ansbox{[\ldots]}
%   \partneed{\workpart}            % before every part after the first
%   \part[2] [...]
% \end{parts}
\end{questions}
\end{document}
```

Layout rules:
- The `solution` block (its optional length = blank work space on the blank copy) goes **before** the answer box, so students work, then box the result.
- Pick each problem's length by how much writing it needs, not only by points: `\worklarge` for real multi-step problems, `\worksmall` for one-line Green's/area computations, `\workpart` for parts. The `\qneed` argument must match that problem's `\wk{...}` length.
- Don't add manual `\newpage`s between problems; the only one is the cover-page break inside `\ifdefined\nocoverpage ... \else ... \fi`.
- Don't put a singular/plural `\ifnum` on `\totalpoints` in `\qformat` (not a number on the first pass, so the build fails with "Missing number"); don't use `\color` in `\SolutionEmphasis` without xcolor; don't combine `\pointsinrightmargin` with a `\qformat` that prints points.

## 4. Compile and check (always)

Use local TeX Live if present (`which latexmk`), otherwise the LaTeX compiler tool if the session has one. latexmk reruns until point totals and the grade table settle:

```bash
latexmk -pdf -interaction=nonstopmode -halt-on-error edfinity_hwN.tex
latexmk -pdf -interaction=nonstopmode -halt-on-error -jobname=edfinity_hwN_answer_key -usepretex='\def\withsolutions{}' edfinity_hwN.tex
grep -cE "Rerun|^!|Overfull" edfinity_hwN.log edfinity_hwN_answer_key.log   # expect 0
```

Set the user's choices in the .tex itself (the `\providecommand{\workscale}{...}` default, and uncomment `\onepageperproblem` / `\nocoverpage` as chosen) so the delivered .tex reproduces the delivered PDF. Run the answer-key command only if a key was requested.

Then look at it: render both PDFs with `pdftoppm -r 45 -png`, tile the pages into one contact-sheet image with PIL, and Read it. Check for:
- a page holding only a stray answer box or a nearly blank page: a problem or part is missing its `\qneed`/`\partneed`, or its argument doesn't match its work-space length; fix and rebuild;
- the grade-table total matching Edfinity's Progress total;
- every problem present, and answers in the key's boxes.

Repeat until both PDFs are clean, then run `latexmk -c` (and again with the key's `-jobname`) to clear build files.

## 5. Deliver

Send `edfinity_hwN.pdf` first, then `edfinity_hwN_answer_key.pdf` (if requested) and `edfinity_hwN.tex`, with a one-line caption naming the spacing used. In the reply: number of problems and points, the options used and how to change them (the `\workscale` and `\nocoverpage` lines), any characters you couldn't read with certainty, a reminder that the answer key may contain errors (if one was built), and confirmation that nothing was submitted on Edfinity.