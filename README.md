# QuickQuiz — Project 05

An interactive multi-question quiz built with HTML, CSS and vanilla JavaScript. This project follows the **Quiz** option in the Project 05 learner guide.

## Features

- 10 questions stored in a JavaScript array of objects.
- Four answer options for every question.
- Dynamic question and answer rendering with DOM methods.
- Correct-answer checking and immediate feedback.
- Score tracking and progress indicator.
- Final summary screen showing the score and performance message.
- Restart option to take the quiz again.
- Best score saved in `localStorage` when browser storage is available.
- Responsive layout for desktop and mobile screens.

## How to run

1. Open the project folder in Visual Studio Code.
2. Open `index.html` with the Live Server extension, or open it directly in a modern browser.
3. Select one answer for each question and press **Next question**.
4. At the end, review the final score and choose **Try again** to restart.

No API key, installation, or external library is required.

## How scoring works

Each question has four options and a `correctAnswer` index in the `questions` array. When an option is selected, the program checks it against that index. A correct answer adds 1 point. The final score is displayed out of 10.

## Project files

- `index.html` — complete quiz interface, styling and JavaScript logic.
- `README.md` — project description and instructions.

## Submission checklist

- [ ] Test all 10 questions and answer options.
- [ ] Confirm correct and incorrect answers are highlighted.
- [ ] Confirm the score increases only for correct answers.
- [ ] Confirm the final result and restart button work.
- [ ] Test the page on a mobile screen width.
- [ ] Publish the project and submit the live app link and source-code repository link.
