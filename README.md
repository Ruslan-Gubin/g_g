# Компонент вопросов

## Структура

```
  question-card/
    ├── AnswerList.tsx
    ├── Explanation.tsx
    ├── Question.tsx
    ├── QuestionAction.tsx
    ├── QuestionCard.tsx
    └── QuestionTipTap.tsx
```

### Компоненты

#### 1. Question.tsx

Основной контейнерный компонент, который координирует все остальные компоненты. Он управляет состоянием и обрабатывает отправку формы для взаимодействия с вопросами.

Компонент управляет несколькими состояниями:
- Выбранные ответы (selectedAnswer)
- Статус отправки (isLoading)
- Состояние включения/отключения взаимодействия (disabled)
- Статус проверки ответов (isChecked)

- При смене questionId сбрасывает состояние selectedAnswer, isChecked, isLoading, isError.
- если пользователь кликает очень быстро - для этого состояние isLoading, пока ответ не получили пользователь не пройдет дальше.

#### 2. QuestionCard.tsx

Не содержит логики, отображает что получает из пропс.

#### 2. QuestionTipTap.tsx

Отображает содержание вопроса с использованием возможностей редактора TipTap. Этот компонент содержит текст и сложные структуры содержания.

#### 3. AnswerList.tsx

Отображает список представляющих возможные ответы. Пользователи могут выбрать один или несколько ответов в зависимости от типа вопроса.

#### 4. Explanation.tsx

Отображает объяснение к вопросу после того, как он был отвечен и проверен.

#### 5. QuestionAction.tsx

Обеспечивает кнопку действия для отправки ответов или перехода к следующему вопросу.


### Модульность

Каждый компонент имеет одну ответственность и может быть повторно использован независимо:
- `QuestionTipTap` обрабатывает отображение содержания
- `AnswerList` управляет выбором ответов
- `Explanation` показывает обратную связь
- `QuestionAction` контролирует навигацию


## Логика

```jsx
export const Question = () => {
  const [isLoading, setIsLoading] = useState<boolean>(false);
  const [isError, setIsError] = useState<boolean>(false);
  const [isChecked, setIsChecked] = useState<boolean>(false);
  const [selectedAnswer, setSelectedAnswer] = useState<number[]>([]);

  const fetchAnswer = (selectedAnswer: number[]) => {
    return new Promise((res) => {
      console.log(selectedAnswer);
      setTimeout(() => res("success"), 1000);
    });
  };

  const onCheckedAnswer = () => {
    // тут проверяем на правильность ответа, если правильно setIsChecked(true) или показываем ошибку
    setIsChecked(true);
  };

  const onSubmit: FormEventHandler = (e) => {
    e.preventDefault();

    if (!isChecked) {
      onCheckedAnswer();
      return;
    }

    setIsLoading(true);

    fetchAnswer(selectedAnswer)
      .then((response) => {
        if (response === "success") {
          // change next question
          setSelectedAnswer([]);
          setIsChecked(false);
          if (isError) {
            setIsError(false);
          }
        }
      })
      .catch((error) => {
        console.error(error);
        setIsError(true);
      })
      .finally(() => setIsLoading(false));
  };

  const onSelectAnswer = (id: number) => {
    if (!isChecked) {
      setSelectedAnswer((prev) =>
        selectedAnswer.includes(id)
          ? prev.filter((el) => el !== id)
          : [...prev, id],
      );
    }
  };

  return (
    <div>
      {isError && <div>Ошибка</div>}
      {isLoading && <div>Загрузка...</div>}
      <QuestionCard
        onSubmit={onSubmit}
        selectedAnswer={selectedAnswer}
        onSelectAnswer={onSelectAnswer}
        disabled={isLoading || !selectedAnswer.length}
        questionTipTap={questionTipTap}
        answerList={answerList}
        isChecked={isChecked}
      />
    </div>
  );
};
```

### Edge cases и UX

Ответь списком, что покажет UI, если:
- explanation отсутствует - Не показывать блок с объяснением, или показывать "Нет объяснения".
- в stem только формулы - Отобразить формулы KaTeX без текста, или добавить placeholder.
- в stem очень длинный текст - Сделать скролл внутри блока, или ограничить высоту.
- KaTeX упал с ошибкой - Показать сообщение об ошибке, предложить сообщить о проблеме.
- пользователь меняет ответ после check - после того как состояние isChecked список ответов сделать неактивными
- пользователь в demo режиме - Заблюрить или скрыть объяснение, показывать подсказки.
