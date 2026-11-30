# Canvas Import — Processing Sprite

This folder holds everything needed to put the lesson series into Canvas:

| What | Where |
|---|---|
| **Course front page, Lesson Pages, Assignments, and teacher copies** as Canvas-ready HTML | [`html/`](html/) — see [`html/README.md`](html/README.md) |
| Lesson content, one JSON file per lesson (the source the HTML is built from) | [`content/`](content/) |
| Course-level content for the front page — **the course title lives here** | [`course.json`](course.json) |
| Help pages for the Start Here module, one JSON file each (*Saving and Handing In Your Work*) | [`guides/`](guides/) |
| The generator that turns the JSON into HTML | [`build_canvas_html.ps1`](build_canvas_html.ps1) |
| Non-scoring rubrics as a CSV, for Canvas's rubric importer | [`canvas_rubrics.csv`](canvas_rubrics.csv) |

## Building the HTML

```powershell
powershell -ExecutionPolicy Bypass -File build_canvas_html.ps1
```

Reads every `content/*.json` and writes 3 files per lesson into `html/` — a student-facing
Page, a student-facing Assignment, and a teacher copy — plus `front-page.html` from
`course.json`, plus one Page per help page in `guides/`. 11 lessons and 1 help page → 36
files:  Lesson 4 splits the class, so it has two Pages (Mouse Group and Keys Group) sharing one
Assignment and one teacher copy.

Each output file is a **body fragment**: copy the whole file and paste it into the Canvas
HTML editor (the `</>` button in the Rich Content Editor). There are no `<style>` or
`<script>` tags and no external assets, so Canvas strips nothing.

**Before publishing:** every Page and Assignment has an AI-helper button with a placeholder
`href="PASTE_FLINT_URL_HERE"`, flagged by a `<!-- FLINT-LINK -->` comment. Swap in the Flint
chat URL for that lesson — two per lesson, one on the Page and one on the Assignment.

**The front page** (`html/front-page.html`) is a Canvas Page you then set as the course home
(Pages → ⋮ → *Use as Front Page*, then Home → *Choose Home Page* → *Pages Front Page*). It
carries the course overview, the goals, the four stages, and an index of all 11 lessons. Its
22 links are `LINK_*` placeholders — build the lessons first, then click each link in the
Canvas editor and re-point it at the real item. The full token list is in
[`html/README.md`](html/README.md).

**Help pages** come from `guides/*.json`, one Canvas Page each, in the Start Here module under
the front page.  The front page links to each one.  *Saving and Handing In Your Work* walks
through saving in Processing, zipping the sketch with SketchZipper, and uploading it, with
tables of fixes for when something looks wrong.  The Finder way is at the bottom, as a last resort.  Every Assignment's "What to turn in" box links to
it, and it has its own AI-helper button (`flint:files`).  Its longer twin is the book's Student
Reference, `../chapters/student_reference_files.md`:  keep the steps in the two the same.
A section's optional `shot` (`file`, `caption`, and a `width` in pixels, 440 by default) puts
a screenshot under its steps, and `shots`, a list of them, puts several.  Its `<img>` names the PNG in `../chapters/screenshots`, which the
manifest gives as `imageFolder`;  the Canvas importer uploads it to the course's Files and points
the `src` at it.

**Teacher copies** open with a red "keep this page unpublished" banner. They carry the direct
instruction notes, guided-activity script, common mistakes, and wrap-up answers that are held
in HTML comments in the source `.md` files. Put them in an unpublished module.

To change wording, edit the lesson's JSON in `content/` and re-run the build. Do not edit the
generated HTML by hand — the next build overwrites it.

## Importing into Canvas automatically

The build also writes `html/canvas-manifest.json`, which describes what every file becomes in
Canvas. The WinsorForms.Core CLI command `canvas-import-html` reads it and does the whole paste
job above in one step. It creates the Pages, Assignments, and modules, points the front page's
`LINK_*` links at the real items, and keeps everything unpublished. It's a dry run unless
`--apply` is given, and re-running it refreshes the content in place. **Read
[`CANVAS_MANIFEST_NOTE.md`](CANVAS_MANIFEST_NOTE.md) before renaming lessons or changing the
builder:** titles are how the importer recognises what's already in Canvas.

---

## The rubrics

These rubrics are **formative and non-scoring**. They mirror the `Rubric` section at the
end of each lesson file. Their job is to give a student (and you) a clear picture of where
they are and what to try next — a *map*, not a grade. There are no points, no mastery
numbers, and nothing that produces a rankable score.

This is a deliberate choice for a non-credit course: a consequential-looking number applied
to creative, exploratory work does more harm than it measures. The rubric describes the
work against a stated standard; it does not rank the student.

## The four stages

Every lesson uses the same named ladder. Each stage includes the one before it.

| Stage | Meaning |
|---|---|
| **Getting Started** | Not running yet — paired with a specific next step to try. |
| **Got It Working** | The lesson's thing runs / happens on screen. |
| **Made It Mine** ⭐ | …and the student made it personal. **The goal for everyone.** |
| **Went Beyond** | …and the student went somewhere the lesson didn't ask for. |

"Went Beyond" has **no fixed list** — the examples in each lesson are starting points, not a
checklist. Going somewhere the lesson didn't anticipate is the whole point.

---

## File — `canvas_rubrics.csv`

One row per lesson (1–7 plus Bonus Lessons A, B, and D), with the standard and the four stage
descriptions. No point columns.

**To use it in Canvas as a no-points rubric:**
1. Go to **Course → Rubrics → + Rubric**.
2. Add one criterion for the lesson; paste the **Standard** as the criterion description.
3. Add four ratings using the stage columns (Getting Started → Went Beyond).
4. Check **"Remove points from rubric"** (and leave "Use this rubric for assignment grading"
   *off*) so it stays purely descriptive feedback.
5. Attach it to the assignment/page for that lesson.

You can also hand the CSV (or the lesson-file rubric) to students directly as a
self-assessment — it's written to them in plain language.

---

## Why there's no Outcomes file

An earlier draft included a Canvas **Outcomes** import (`canvas_outcomes.csv`). It was
removed on purpose: Canvas Outcomes cannot exist without mastery *points* that feed the
Learning Mastery gradebook — i.e., exactly the flat, rankable instrument this course avoids.
If this course ever becomes credit-bearing and a standards-based Outcomes record becomes
genuinely useful, that file can be regenerated from the same stage descriptions.

---

*Source of truth: the `## Rubric` section at the end of each `lessons/lesson_*.md`.*
*If you edit a rubric, update the lesson file and regenerate this CSV to match.*
