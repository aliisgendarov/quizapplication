# Quiz Application

A quiz app built with React. Users can solve ready-made quizzes or create their own.

## Features

- 3 built-in quizzes: English, C#, Math (5 questions each)
- Navigation with Prev/Next and a question number panel
- Answered questions are shown in blue, unanswered ones in red
- Animated score after submitting, with correct answers and explanations
- Custom quiz creation with Zod validation
- Created quizzes are saved in `localStorage`

## Tech Stack

- React
- react-hook-form
- Zod 4 and @hookform/resolvers
- CSS

## Getting Started

```bash
npm install
npm install zod@4 react-hook-form @hookform/resolvers
npm start
```

If you use Vite, run `npm run dev` instead of `npm start`.

## Project Structure

```text
src/
├── App.js                 # switches between pages
├── App.css
├── data/quizzes.js        # built-in quizzes
├── schemas/quizSchema.js  # validation rules
└── components/
    ├── Home/              # start screen
    ├── QuizList/          # quiz selection
    ├── Quiz/              # solving a quiz
    ├── QuestionCard/      # question text
    ├── Options/           # answer options
    ├── Navigator/         # question numbers
    ├── Result/            # score and review
    ├── CreateQuiz/        # quiz creation form
    └── QuestionForm/      # form for a single question
```

## Validation Rules

| Field | Rule |
|---|---|
| Quiz title | 3-50 characters |
| Number of questions | 3-20 |
| Question text | 10-300 characters, no duplicates |
| Options | exactly 4, each 1-100 characters, all different |
| Correct answer | required |
| Explanation | optional, up to 300 characters |