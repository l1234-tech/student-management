# Рубежка №2 — билет 21

## Теоретический вопрос 1

> Метрики загрузки первого экрана: TTFB, FCP и LCP. Что они измеряют и как задержка серверного рендеринга влияет на эти показатели?

### Подробный ответ

**TTFB (Time to First Byte)** — время от начала запроса навигации до первого байта ответа. Влияют сеть, очередь на сервере, SSR, получение данных и прокси. **FCP (First Contentful Paint)** — время появления первого содержимого: текста, изображения или SVG. **LCP (Largest Contentful Paint)** — время отображения крупнейшего видимого элемента основного содержимого.

Медленный SSR может увеличить TTFB, а за ним задержать FCP/LCP: сервер ждёт данные или долго формирует HTML. Однако SSR не гарантирует улучшения. Если backend медленный, он задержит HTML; streaming может раньше отправить оболочку, но не сам крупный блок. Лекция 10 отмечает, что SSR не ускоряет базу данных/API.

## Теоретический вопрос 2

> Next.js, Nuxt, SvelteKit и AnalogJS: что у них общего?

### Подробный ответ

Это метафреймворки поверх UI-фреймворков: Next.js — React, Nuxt — Vue, SvelteKit — Svelte, AnalogJS — Angular. Они добавляют инфраструктуру приложения: файловую маршрутизацию, layouts, SSR/SSG, загрузку данных, middleware, кеширование, обработку ошибок и сборку.

Концепции похожи, но соглашения и API различаются. React Server Components — термин модели React/Next, не общее название SSR в Nuxt. Метафреймворк может работать вместе с отдельным backend: в лабораторной Nuxt отвечает за frontend, а Spring Boot — за бизнес-логику и данные.

## Практическое задание

> Напишите минимальный HTTP-сервер на Node.js (node:http), который для GET /students/42 возвращает JSON-объект студента со статусом 200, для неизвестного id — 404, для неподдерживаемого метода — 405.

### Решение и подробный разбор

~~~js
const http = require("node:http");
const student = { id: 42, name: "Анна Иванова", group: "M3201" };

const server = http.createServer((request, response) => {
  if (request.method !== "GET") {
    response.writeHead(405, { "Content-Type": "application/json" });
    response.end(JSON.stringify({ error: "Method Not Allowed" }));
    return;
  }
  if (request.url === "/students/42") {
    response.writeHead(200, { "Content-Type": "application/json" });
    response.end(JSON.stringify(student));
    return;
  }
  response.writeHead(404, { "Content-Type": "application/json" });
  response.end(JSON.stringify({ error: "Not Found" }));
});
server.listen(3000, () => console.log("Listening on 3000"));
~~~

http — встроенный модуль Node. createServer принимает обработчик каждого запроса. request содержит method и url; response задаёт статус/заголовки и завершает тело. Не-GET получает 405. Известный URL получает JSON студента и 200, прочие — 404. writeHead задаёт статус, end закрывает ответ, JSON.stringify сериализует объект. listen открывает порт 3000. Обработчик должен оставаться коротким, чтобы не блокировать Event Loop (лекция 11).
