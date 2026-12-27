# Automated Discovery

Course website boilerplate, modeled on the Efficient AI site.

## Layout

- `index.html` — course homepage
- `course-information.html` — course structure and grading
- `project.md` — project details, written in Markdown
- `project.html` — Project page that displays `project.md`
- `styles.css` — homepage styles
- `course_lectures/` — lecture slides, notes, and shared assets
- `course_lectures/assets/slide-background.png` — shared reveal.js background
- `course_lectures/_template/` — starter slides and notes pages
- `seminar_slides/` — seminar PDFs

## Adding a lecture

1. Copy `course_lectures/_template/slides.html` to `course_lectures/<topic>/slides/`.
2. Copy `course_lectures/_template/notes.html` to `course_lectures/<topic>/notes/`.
3. From a lecture slides file, point the background image at `../../assets/slide-background.png`.
4. Link the new slides and notes from the schedule table in `index.html`.
