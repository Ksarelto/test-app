# quiz-cli

An interactive command-line quiz game for learning JavaScript.

## Description

`quiz-cli` is a Node.js terminal app that lets you test your knowledge with multiple-choice questions. It includes category selection, configurable quiz length, score tracking, progress display, and answer explanations.

This project is designed for quick, interactive practice in the terminal and demonstrates ES modules, async input handling, and simple quiz game logic.

## Features

- Interactive CLI experience with colored output
- Category selection before each quiz
- Choose how many questions to answer
- Randomized question order
- Score tracking and progress feedback
- Correct/incorrect answer review with explanations
- Built with Node.js built-in modules only

## Quiz Categories

The quiz bank currently includes three categories:

- JavaScript Basics
- Node.js Fundamentals
- General Programming

Each category contains 5 multiple-choice questions with explanations.

## Prerequisites

- [Node.js](https://nodejs.org/) `>=18.0.0`
- npm

## Installation

Clone the repository and install dependencies:

```bash
git clone https://github.com/Ksarelto/test-app.git
cd test-app
npm install
```

> The project does not rely on external npm packages, but running `npm install` keeps the project setup consistent and ready for future changes.

## Usage

Start the quiz:

```bash
npm start
```

Or run the entrypoint directly:

```bash
node index.js
```

When the app starts, it will:

1. Show a welcome banner
2. Prompt you to choose a category
3. Prompt you to choose how many questions to answer
4. Present each question one at a time
5. Show your final score and review any incorrect answers
6. Offer to play again

## Scripts

| Command | Description |
| --- | --- |
| `npm start` | Runs the quiz CLI (`node index.js`) |
| `npm test` | Runs the Node.js test runner (`node --test`) |

## Project Structure

```text
.
├── README.md
├── data/
│   └── questions.json
├── index.js
├── package.json
└── src/
    ├── colors.js
    ├── input.js
    └── quiz.js
```

### Key files

- `index.js` — CLI entrypoint and application flow
- `src/input.js` — async wrappers around `readline`
- `src/colors.js` — ANSI terminal color helpers
- `src/quiz.js` — quiz logic, scoring, progress, and results
- `data/questions.json` — quiz questions and explanations

## License

MIT