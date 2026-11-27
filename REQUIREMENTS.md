# Chapter Trail: Requirements (v1)

## 1. Goal
Let a learner upload any PDF (for example, a 22-chapter book) and learn it as an interactive course. Each chapter becomes a sequence of short lessons the learner steps through in the UI, with animated visuals, flashcards, quizzes, and real-world scenarios.

## 2. Decisions so far
| Area | Decision |
|---|---|
| Platform | Web app first. Mobile later (wrap the web app). |
| Quiz/scenario generation | Both: offline rules by default, optional Claude API upgrade. |
| Users | Owner plus a few friends/students. Needs simple accounts and cloud sync (to be confirmed in v2). |
| PDF types | Text-based PDFs, diagram-heavy PDFs, and very large PDFs (500+ pages). |
| Course size and visuals | Lessons scale with chapter size (about 1 per 1,500 words, 2 to 8 per chapter). Use PDF figures when present, adapted for the site; generate from text otherwise. Checkpoint failures warn but do not block. |
| Learning experience | Interactive course: each chapter is a lesson path the learner moves through step by step, with animated diagrams that advance one stage at a time, and checkpoints (quiz or flashcards) between stages. |
| Visual formats | Mind/concept maps, diagrams and charts, flashcards and animations, page images with highlights. |
| Storage (v1) | Browser only (localStorage/IndexedDB). No server. |
| Tech stack | React + Vite, with PDF.js for rendering and text extraction. |
| AI budget | No API key yet. Build the offline version first; the Claude API is added later behind a setting. |

## 3. Users and core flow
1. User opens the app and uploads a PDF (drag-and-drop or file picker).
2. App reads the PDF and splits it into chapters.
   - Priority 1: PDF outline/bookmarks.
   - Priority 2: headings such as "Chapter 3" or "1.2 Title".
   - Fallback: fixed page blocks (for example, 10 pages), which the user can edit.
3. User picks a chapter and studies it through tabs:
   - **Visual map:** concept map of key terms, term-frequency chart, and key ideas.
   - **Pages:** original PDF pages with key terms highlighted; previous/next navigation.
   - **Diagrams:** auto-generated flowchart, timeline, or comparison table where the text supports one.
   - **Flashcards:** flip cards built from key terms and definitions; spaced repetition (know / review).
   - **Quiz:** multiple-choice and fill-in-the-blank questions with explanations and a score.
   - **Scenarios:** practical "what would you do" situations; the user writes an answer, then compares it with the principle.
   - **Notes:** free-text notes per chapter.
4. Progress is tracked per chapter (done, quiz score, flashcards due).

## 4. Functional requirements
### PDF handling (must have)
- F1. Upload PDF by drag-and-drop or picker; reject non-PDF files with a clear message.
- F2. Extract text per page, keeping page numbers.
- F3. Render any page to an image (PDF.js canvas), zoomable.
- F4. Detect chapters (outline, heading patterns, fallback blocks); user can rename, merge, or split chapters.
- F5. Show a loading progress bar for large files; process in chunks so the UI does not freeze.
- F6. Handle password-protected PDFs by asking for the password, or show a clear error.

### PDF handling (should have)
- F7. Flag scanned PDFs (no text layer) and offer OCR later (Tesseract.js in v2).
- F8. Extract images and figures from pages so they can appear in visual cards.

### Visual learning (must have)
- F9. Concept map per chapter: top terms as nodes, linked by co-occurrence in sentences.
- F10. Key-idea extraction: sentences with definitions ("X is/means/refers to ...") ranked by term weight.
- F11. Term highlighting on page images and text.
- F12. Diagrams: at least flowchart and timeline views, built from detected sequences ("first", "then", "step 1", years).

### Quiz and practice (must have)
- F13. Offline question generation: fill-in-the-blank and multiple choice built from key sentences, with distractors from other chapter terms.
- F14. Each question shows the source sentence and page number after answering.
- F15. Quiz score saved per chapter; user can retake.
- F16. Flashcards from key terms and definitions, with flip animation and simple review scheduling (SM-2 or a basic interval).

### Scenarios (must have)
- F17. Offline scenario prompts: template-based "Situation → question → principle" cards from key concepts.
- F18. The user writes an answer; the app reveals the principle and the source page.

### Interactive course experience (must have)
- C1. Course structure: book → chapters → lessons → steps. Lesson count scales with chapter size: about 1 lesson per 1,500 words, with a minimum of 2 and a maximum of 8 lessons per chapter. Each lesson has 3 to 8 steps.
- C2. Step player: the learner moves forward and back through steps with Next/Previous buttons, arrow keys, and a progress bar. Each step shows one idea, one visual, and one short text block.
- C3. Animated diagrams: each step can animate a diagram (for example, boxes appear, arrows draw, a process runs stage by stage). The learner controls play, pause, and replay.
- C3a. Visual source priority: (1) if the PDF contains images or figures for a topic, extract them and adapt them for the site (crop, label, highlight, and animate their parts); (2) otherwise, generate a diagram from the text using the offline rules.
- C4. Checkpoints: after every lesson, a short check (2 to 3 questions or flashcards). A failed checkpoint shows a warning and a suggestion to review the lesson, but does not block the next lesson.
- C5. Course map: a visual overview of the chapter path showing locked, in-progress, and completed lessons.
- C6. Resume: the course reopens at the last step the learner viewed.
- C7. Hints and feedback: wrong answers show a hint and the source page before the learner retries.
- C8. Lesson types in v1: concept intro, step-by-step process, comparison table, timeline, and worked example.
- C9. Authoring: generated lessons (offline rules from the PDF text, plus any extracted figures) can be edited by the user in the UI. The user can also hand-write lessons and animations for the first few books. Lessons are stored as JSON so they can be exported and shared.
- C10. Keyboard and screen-reader support for the step player; animations respect reduced-motion settings.

### AI upgrade (later, but design for it now)
- F19. Settings page to paste a Claude API key (stored only in the browser, never in code or the repo).
- F20. When enabled, send chapter text (not the whole book by default) to Claude to generate: better quizzes, real-world scenarios, and simpler explanations.
- F21. Show estimated cost before each AI action; keep a monthly usage limit.
- F22. Show AI output with a "generated by AI, check the source" label.

### Progress and settings (must have)
- F23. Save progress, notes, quiz results, and flashcard state in IndexedDB.
- F24. Export and import progress as a JSON file (the browser-only backup).
- F25. Delete a book and its data.

### Later (v2+)
- F26. Accounts (email login) and cloud sync (Supabase or Firebase).
- F27. Share a book's chapter map or quiz with a friend.
- F28. Mobile app wrapper (Capacitor) or native build.
- F29. Animated explainers beyond the v1 lesson types in C8 (for example, custom process animations).

## 5. Non-functional requirements
- N1. **Privacy:** PDFs stay in the browser in v1. Nothing is uploaded unless the user enables the AI feature, and then only the chapter text being processed is sent.
- N2. **Performance:** a 500-page PDF should index in under 60 seconds on a typical laptop; chapter pages render in under 1 second.
- N3. **Offline:** after first load, core features (view, quiz, flashcards, notes) work offline.
- N4. **Accessibility:** keyboard navigation, screen-reader labels, color is never the only signal (correct/wrong also uses text and icons), and text size control.
- N5. **Browsers:** latest Chrome, Edge, Firefox, Safari.
- N6. **Responsive:** usable on a phone-width screen (chapter list collapses to a menu).
- N7. **Security:** no secrets in the repo; API key stored only in browser storage; sanitize any text rendered from PDFs (no raw HTML injection).
- N8. **Code quality:** TypeScript, unit tests for chapter detection and quiz generation, and an ESLint/Prettier setup.

## 6. Suggested architecture (for Claude Code)
- **Frontend:** React + Vite + TypeScript.
- **PDF:** `pdfjs-dist` for text and rendering (worker loaded locally, not from a CDN).
- **Storage:** Dexie.js (IndexedDB wrapper) for books, chapters, progress, flashcards.
- **Diagrams/maps:** a graph library such as React Flow, or plain SVG for the concept map.
- **Charts:** Recharts or plain SVG bars.
- **Logic modules (pure functions, easy to test):**
  - `pdf/extract.ts`: text and outline extraction.
  - `pdf/chapters.ts`: chapter detection.
  - `learn/keywords.ts`: term frequency and key sentences.
  - `learn/quiz.ts`: question generation.
  - `learn/flashcards.ts`: spaced repetition.
  - `learn/scenarios.ts`: scenario templates.
  - `ai/claude.ts` (v1.1): Claude API client behind a feature flag.
- **Tests:** Vitest for logic modules; Playwright for the upload-to-quiz flow.

## 7. Milestones
1. **M1 (Foundation):** project setup, PDF upload, page text extraction, page rendering.
2. **M2 (Chapters):** outline and heading detection; manual chapter editing; chapter list.
3. **M3 (Visual learning):** concept map, key ideas, term highlighting, term chart.
4. **M4 (Practice):** offline quiz, flashcards with review, scenarios, notes, and the course player (C1–C4, C6).
   - Add the course map (C5) and animated diagrams (C3) here, since the player depends on them.
5. **M5 (Progress):** IndexedDB storage, progress dashboard, export/import, delete.
6. **M6 (Polish):** responsive layout, accessibility pass, large-PDF performance, tests.
7. **M7 (AI, optional):** Claude API settings, AI-generated quizzes and scenarios, cost guard.
8. **M8 (Later):** OCR for scanned PDFs, cloud sync, sharing, mobile wrapper.

## 8. Decisions on open questions
Status: decided by the builder (owner delegated these to the default choices). Revisit any of them before the milestone that depends on it.

1. **Concept map basis:** keyword co-occurrence is the main signal (F9). Headings and sections are used only to group nodes into clusters and to boost terms that appear in headings. *Decided for M3.*
2. **Flashcards:** offline in v1 (definitions come from the key-sentence rules). Claude API definitions are an optional upgrade in v1.1 (F20), behind the flag. *Decided.*
3. **Max file size:** target 100 MB. Above 100 MB, show a warning and still try to process it in chunks. *Decided.*
4. **Dark mode:** yes in v1. Colors are CSS tokens so both themes come from the same set. The reference site has a theme toggle, so this matches it. *Decided.*
5. **Language:** English only in v1. Keep UI strings in one file so translation is possible later. *Decided.*
6. **Parked:** the AI-upgrade question about keeping browser-held API keys and calling the Claude API directly from the browser (see the M7 note in section 7). Not decided; revisit at M7.
7. **Resolved:** lesson count scales with chapter size (C1).
8. **Resolved:** use PDF figures when they exist and adapt them for the site (C3a); generate from text when they don't; hand-author the first few books if needed (C9).
9. **Resolved:** a failed checkpoint shows a warning and does not block (C4).
10. **Resolved:** when a PDF figure is adapted, keep the original image too. The step player offers an "Original / Adapted" toggle so the learner can compare them (C3a).

**UI reference:** the course player should follow the layout of the reference "System Design — interactive course" (designed-to-scale.vercel.app). It has a lesson header with time, level, and step-count chips; a "Step N of M" player with Back/Next and keyboard hints; a "Key idea" card; a "You'll learn" checklist; an animated diagram area with play/replay controls; a bottom strip of numbered steps; and a theme toggle.

## 9. Out of scope for v1
- User accounts and cloud sync.
- OCR for scanned PDFs.
- Mobile apps.
- Editing or annotating the PDF itself.
- Payments.

## 10. Acceptance criteria for v1
- Upload a 22-chapter text PDF and see 22 chapters (or a clear fallback) within 60 seconds.
- Each chapter shows a concept map, at least 5 quiz questions, at least 3 flashcards, and 2 scenarios.
- Quiz answers show the source sentence and page number.
- Progress survives a browser refresh and can be exported and imported.
- Core features work offline after the first load.
