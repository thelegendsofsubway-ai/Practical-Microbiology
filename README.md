# ZNU Microbiology Practical – Batch 3

A static, responsive practical MCQ mock exam for ZNU Medicine Batch 3.

## Features
- Randomized question order and answer order on each attempt
- 40 MCQs based on the uploaded `PRACTICAL REVISION ZNU 2027` file
- Instant answer correction with explanations
- Final score, percentage, correct/incorrect counts
- Review of incorrect answers
- Responsive layout for mobile and desktop
- No backend or database required

## Run locally
Open `index.html` in a browser.

## Publish with GitHub Pages
1. Create a new public repository on GitHub, for example `znu-microbiology-b3`.
2. Upload `index.html`, `style.css`, `script.js`, `questions.js`, and this `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then press **Save**.
6. Wait for GitHub Pages to publish the site. The URL will appear in the Pages settings.

## Edit the questions
Edit `questions.js`. Each question has:
- `q`: question text
- `options`: four options
- `answer`: zero-based index of the correct option
- `explanation`: explanation shown after submission

## Content note
The question bank follows the uploaded ZNU practical revision PDF. It is a study aid and should be checked against the current course material and instructors' corrections.
