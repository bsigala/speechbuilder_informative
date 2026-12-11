# Informative Speech Builder

A free, browser-based workspace that walks students through building an informative speech in eight steps: personal story, research, outline, details, transitions, works cited, practice, and self-evaluation.

Built by Benjamin Sigala Jr. for Communication Studies courses at Rio Hondo College.

**Live page:** https://bsigala.github.io/speechbuilder_informative/

## What students get

- **Eight guided steps** with writing prompts, research ideas, outline suggestions, transition starters and MLA citation tips.
- **Sample topics** with facts, research leads and outline ideas, or students can type any topic of their own.
- **Autosave.** Work saves in the student's own browser as they type and comes back when they return. Nothing is sent to a server.
- **Print or save as PDF** produces a clean, formatted copy of the story, outline, details, transitions and works cited.
- **Download my work** saves everything as a plain-text file students can paste into a document or submit.
- **Practice tools:** rehearsal tracker with reflections, confidence meter, breathing exercise and segment practice.
- **Self-assessment rubric** with a running total out of 100.

## Accessibility

- Every input has an accessible name, and remove buttons say what they remove.
- Step navigation reports the current step, and the progress bar exposes its value to screen readers.
- Prompts and tips are announced as they appear.
- Visible keyboard focus outlines on all controls.

## Files

| File | What it is |
| :--- | :--- |
| `index.html` | Landing page with step-by-step instructions and the builder embedded below |
| `Informative_Speech_Builder_Enhanced.html` | The builder itself; also works opened directly |

## Use it in your own class

1. Fork this repo and turn on GitHub Pages (Settings, Pages, deploy from the `main` branch).
2. To change the sample topics, edit the `topicIdeas` object near the top of the script in `Informative_Speech_Builder_Enhanced.html`. Each entry has a `topic`, three `facts`, three `research` ideas and an `outline` string.
3. To change rubric weights, edit the score inputs in Step 8.
4. Link students to your Pages URL, or embed it in your LMS with an iframe.

Please do not add student names or other student information to the page. It is public.

## Privacy

The builder has no accounts, no analytics and no server. Saved work lives only in the browser's local storage on the student's device. Clearing browser data or switching devices removes it, so students should download or print a copy before they submit.

## License

MIT. See `LICENSE`.
