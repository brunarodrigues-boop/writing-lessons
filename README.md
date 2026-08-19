# Writing Lessons

Static teaching pages for writing instruction. No build step, no dependencies —
plain HTML and CSS, hosted on GitHub Pages.

## Lessons

| Lesson | Grade | Skill |
|---|---|---|
| [Writing a Well-Organized Paragraph](index.html) | 5 | Response to text, using "Why Schools Need Recess" |

## What the paragraph lesson covers

It walks a student through the whole process rather than just showing a finished
answer:

1. **The Task** — the prompt and the five scoring requirements
2. **The Passage** — "Why Schools Need Recess," all six numbered paragraphs
3. **Plan It** — the outline first: `TS → SD1 → SD2 → SD3 → CS`, with each
   detail traced back to the paragraph of the article it came from
4. **Build It** — the two things that turn an outline into a paragraph (give a
   reason for every detail, use transitions), plus a transition word bank
5. **Example** — the model paragraph, colour-coded so students can see which
   sentence does which job, with a toggle to hide the highlighting
6. **Your Turn** — a printable blank planner and a self-check list

`TS` = topic sentence · `SD` = supporting detail · `CS` = concluding sentence

## Notes for whoever edits this

- **Colour is never the only signal.** Each highlighted part also carries a text
  label (`TS`, `SD 1`, …) so the page still works in black and white, when
  printed, and for colour-blind students.
- **It is built to print.** A print stylesheet drops the navigation, toolbar and
  background colours so it comes out as a clean worksheet.
- The subject accent colour matches Writing in the TimeBack dashboard palette.

## Adding another lesson

Copy `index.html` to something like `lessons/<topic>.html`, swap the passage,
prompt, outline and example, then add a row to the table above. The five part
classes (`.ts`, `.sd1`, `.sd2`, `.sd3`, `.cs`) drive all the colour-coding, so
the structure carries over unchanged.
