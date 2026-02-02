# Question Card Component Library

## Overview

This project is a React-based question card component library designed for educational platforms, quizzes, or assessment systems. It provides a modular and reusable solution for displaying interactive questions with multiple-choice answers, explanations, and rich text content.

## Project Structure

```
gg/
├── README.md
├── .git/
└── question-card/
    ├── AnswerList.tsx
    ├── Explanation.tsx
    ├── Question.tsx
    ├── QuestionAction.tsx
    ├── QuestionCard.tsx
    └── QuestionTipTap.tsx
```

### Components

#### 1. QuestionCard.tsx (Main Component)

The main container component that orchestrates all other components. It manages the state and handles form submission for question interactions.

**Props:**
- `questionTipTap`: String containing the question content in TipTap format
- `answerList`: Array of answer objects with `id` and `text` properties
- `onSubmit`: Form event handler for submission
- `onSelectAnswer`: Callback function for answer selection
- `selectedAnswer`: Array of selected answer IDs
- `disabled`: Boolean to disable interactions
- `isChecked`: Boolean indicating if the question has been checked/submitted

#### 2. QuestionTipTap.tsx

Displays the question content using TipTap editor capabilities. This component supports rich text formatting and complex content structures.

**Props:**
- `questionTipTap`: String containing the question content

#### 3. AnswerList.tsx

Renders a list of checkboxes representing possible answers. Users can select one or multiple answers depending on the question type.

**Props:**
- `answerList`: Array of answer objects with `id` and `text` properties
- `onSelectAnswer`: Callback function triggered when an answer is selected
- `selectedAnswer`: Array of currently selected answer IDs
- `disabled`: Boolean to disable answer selection

#### 4. Explanation.tsx

Displays the explanation for the question after it has been answered and checked.

**Props:**
- `explanation`: String containing the explanation text

#### 5. QuestionAction.tsx

Provides the action button for submitting answers or navigating to the next question.

**Props:**
- `disabled`: Boolean to disable the button
- `isChecked`: Boolean indicating if the question has been checked

## Functionality

### Question Flow

1. **Display**: The question is displayed using the TipTap editor component
2. **Selection**: Users can select one or multiple answers from the answer list
3. **Submission**: Users click the "Проверить" (Check) button to submit their answers
4. **Feedback**: After submission, the explanation is revealed and the button text changes to "Дальше" (Next)

### State Management

The component manages several states:
- Selected answers
- Submission status
- Interaction enable/disable state
- Answer checking status

### Rich Content Support

The QuestionTipTap component leverages TipTap technology to support:
- Rich text formatting
- Images
- Tables
- Code blocks
- Mathematical expressions
- And other advanced content types

## Principles

### Modularity

Each component has a single responsibility and can be reused independently:
- `QuestionTipTap` handles content display
- `AnswerList` manages answer selection
- `Explanation` shows feedback
- `QuestionAction` controls navigation

### Accessibility

The components follow accessibility best practices:
- Proper labeling of form elements
- Keyboard navigation support
- Semantic HTML structure

### Flexibility

The component design allows for:
- Multiple answer selection
- Different question types
- Customizable content display
- Integration with different state management solutions

## Usage Example

```jsx
import { QuestionCard } from './question-card/QuestionCard';

const MyQuizApp = () => {
  const [selectedAnswers, setSelectedAnswers] = useState([]);
  
  const handleSelectAnswer = (id) => {
    // Handle answer selection logic
  };
  
  const handleSubmit = (event) => {
    event.preventDefault();
    // Handle form submission
  };

  return (
    <QuestionCard
      questionTipTap={"What is the capital of France?"}
      answerList={[
        { id: 1, text: "London" },
        { id: 2, text: "Paris" },
        { id: 3, text: "Berlin" },
        { id: 4, text: "Madrid" }
      ]}
      onSubmit={handleSubmit}
      onSelectAnswer={handleSelectAnswer}
      selectedAnswer={selectedAnswers}
      disabled={false}
      isChecked={false}
    />
  );
};
```

## Internationalization

The interface is currently in Russian, with button labels like:
- "Проверить" (Check)
- "Дальше" (Next)

The component structure allows for easy internationalization by parameterizing these strings.

## Dependencies

This project assumes the use of:
- React for component architecture
- TipTap for rich text editing capabilities
- TypeScript for type safety