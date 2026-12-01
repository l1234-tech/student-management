# Рубежка №2 — билет 16

## Теоретический вопрос 1

> Derived State и reducer. Чем вычисляемые данные отличаются от хранимых?

### Подробный ответ

Хранимый state содержит первичные данные, которые приложение должно помнить: список студентов, фильтр и выбранную запись. Derived State вычисляется из исходного state, например отфильтрованный список; его обычно не дублируют в хранилище, чтобы не получить две расходящиеся копии.

Reducer — чистая функция перехода состояния: `nextState = reducer(previousState, action)`. Она централизует правила изменения состояния и возвращает новый результат. Reducer не должен отправлять запросы или менять внешние объекты; эффекты выполняются отдельно.

```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'added': return [...state, action.student];
    case 'removed': return state.filter(s => s.id !== action.id);
    default: return state;
  }
}
```

`useReducer` полезен, когда несколько событий меняют связанные поля и переходы проще описать действиями. **Опора на лекцию:** лекция 9, реактивность и вычисляемые значения. **Дополнение:** reducer и `useReducer` раскрыты по [официальной документации React](https://react.dev/reference/react/useReducer).

## Теоретический вопрос 2

> Синхронная и асинхронная валидация формы в SPA.

### Подробный ответ

Синхронная проверка не ждёт внешнего ответа: обязательность, длина, формат, диапазон, совпадение полей. Асинхронная проверка обращается к серверу или внешнему источнику: например, доступен ли email или существует ли код группы. Синхронную проверку можно показать при вводе или blur; асинхронную следует ограничивать debounce и отменять/игнорировать устаревшие ответы.

Ошибку необходимо привязать к полю, сообщить её доступным образом и не полагаться только на цвет. Кнопку отправки можно блокировать при явно некорректных данных, но сервер должен повторно валидировать всё критичное: клиент легко обойти. Состояние асинхронной проверки должно различать `idle`, `checking`, `valid` и `error`.

**Опора на лекцию:** формы и проверка данных в клиентском приложении. **Дополнение:** конкретные правила предметной области определяет API.

## Практическое задание

> Напишите RxJS-код для поля поиска студентов: fromEvent(input, "input"), debounceTime(300), distinctUntilChanged() и switchMap для GET /api/students?q=... . Сделайте так, чтобы устаревший ответ не перезаписывал результаты последнего запроса.

### Решение и подробный разбор

~~~ts
import { fromEvent, from } from "rxjs";
import { debounceTime, distinctUntilChanged, map, switchMap } from "rxjs/operators";

const input = document.querySelector("#student-search");
const results$ = fromEvent(input, "input").pipe(
  map(() => input.value.trim()),
  debounceTime(300),
  distinctUntilChanged(),
  switchMap(query =>
    from(fetch("/api/students?q=" + encodeURIComponent(query))
      .then(response => {
        if (!response.ok) throw new Error("HTTP " + response.status);
        return response.json();
      }))
  )
);

const subscription = results$.subscribe({
  next: students => renderStudents(students),
  error: error => showError(error.message)
});
~~~

fromEvent создаёт поток событий; map получает строку. debounceTime ждёт 300 мс тишины, distinctUntilChanged пропускает только новое значение. switchMap отписывается от предыдущего внутреннего потока, поэтому устаревший ответ не попадёт в UI. from(Promise) не отменяет native fetch физически — он прекращает доставку результата в RxJS; для отмены сети применяют fromFetch/AbortController. renderStudents и showError — функции отображения.
