# Рубежка №2 — билет 28

## Теоретический вопрос 1

> libuv Thread Pool: зачем он нужен и чем отличается от Worker Threads?

### Подробный ответ

libuv Thread Pool выполняет некоторые native операции, когда системный ввод-вывод не подходит для простого неблокирующего ожидания. Лекция 11 приводит файловые операции, часть DNS/crypto/zlib API; механизм зависит от конкретного метода. После завершения Node исполняет JS callback в основном Event Loop.

Worker Threads — явное исполнение пользовательского JavaScript в дополнительных потоках, обычно для CPU-bound кода. Это не один и тот же пул. Насыщенный libuv pool ставит новые задачи в очередь; увеличение размера повышает затраты. Источник — лекция 11.

## Теоретический вопрос 2

> React Server Components и Client Components: что выполняется на сервере и в браузере?

### Подробный ответ

Server Component выполняется на серверной стороне модели React Server Components. Его JS не отправляется браузеру как компонентный bundle; он не использует useState/обработчики/DOM API, зато может загрузить данные и передать результат клиентскому компоненту.

Client Component помечается директивой "use client". Он нужен для состояния, событий и browser API, а его код отправляется браузеру. Это не исключает первоначальный HTML. Props через границу должны сериализоваться; секреты нельзя передавать клиенту. Это React/Next.js модель, а не универсальное название SSR в Nuxt. Дополнение к лекции 10: [React Server Components](https://react.dev/reference/rsc/server-components).

## Практическое задание

> Напишите два связанных компонента в выбранном метафреймворке: серверная страница загружает имя студента и передаёт его клиентскому компоненту, а клиентский компонент показывает имя и переключает видимость заметки по нажатию кнопки.

### Решение и подробный разбор

~~~tsx
// app/students/[id]/page.tsx
import NoteToggle from "./NoteToggle";

export default async function StudentPage({ params }) {
  const { id } = await params;
  const response = await fetch("https://api.example.test/students/" + id);
  if (response.status === 404) return <p>Студент не найден</p>;
  if (!response.ok) throw new Error("Ошибка загрузки");
  const student = await response.json();
  return <main><h1>{student.name}</h1><NoteToggle name={student.name} /></main>;
}
~~~

~~~tsx
// NoteToggle.tsx
"use client";
import { useState } from "react";

export default function NoteToggle({ name }) {
  const [visible, setVisible] = useState(false);
  return (
    <section>
      <p>{name}</p>
      <button onClick={() => setVisible(value => !value)}>
        {visible ? "Скрыть заметку" : "Показать заметку"}
      </button>
      {visible && <p>Заметка</p>}
    </section>
  );
}
~~~

Серверная страница извлекает id, получает запись и передаёт сериализуемое имя в клиентский компонент. Клиент отмечен директивой use client, потому что использует useState и обработчик. visible хранит boolean, setVisible инвертирует его; условные выражения меняют текст и видимость заметки. Секреты не отправляются клиенту. React-specific дополнение к лекции 10: [React Server Components](https://react.dev/reference/rsc/server-components).
