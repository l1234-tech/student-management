# Рубежка №2 — билет 24

## Теоретический вопрос 1

> Revalidation и Stale-While-Revalidate. Как обновляется устаревшая страница?

### Подробный ответ

**Revalidation** проверяет актуальность кешированных данных и при необходимости получает новую версию. Запуск может быть временным (TTL) или по событию, например после редактирования студента.

При **Stale-While-Revalidate (SWR)** сначала отдают сохранённую старую копию, а обновление запускают параллельно. После успеха кеш заменяется; следующая загрузка получает новое значение. Текущий пользователь может на короткое время видеть старое. При ошибке обновления полезно оставить старые данные и зарегистрировать сбой. Кеш личных данных должен учитывать пользователя либо не быть общим. Лекция 10 описывает SWR/revalidation и обновление кеша.

## Теоретический вопрос 2

> Streaming SSR: зачем отправлять HTML частями?

### Подробный ответ

Streaming SSR передаёт HTML по готовности блоков, не ожидая всю страницу. Сначала можно отправить shell и заголовок, затем медленную статистику; для ожидающей секции показывается fallback. Это позволяет раньше начать разбор документа и отображать независимые части по готовности.

Streaming не ускоряет API-запрос. Если сервер ждёт все данные перед отправкой первой части, выигрыша нет. Ошибка после начала потока требует fallback/error boundary, поскольку поменять уже отправленный HTTP-статус нельзя. Источник — лекция 10, раздел Streaming SSR/Suspense.

## Практическое задание

> Напишите обработчик Node.js для маршрутов /about и /profile. Для /about установите Cache-Control: public, max-age=60, а для /profile — Cache-Control: private, no-store. Верните разные JSON-ответы и обработайте неизвестный путь статусом 404.

### Решение и подробный разбор

~~~js
const http = require("node:http");
const server = http.createServer((req, res) => {
  if (req.method !== "GET") {
    res.writeHead(405);
    return res.end();
  }
  if (req.url === "/about") {
    res.writeHead(200, {
      "Content-Type": "application/json",
      "Cache-Control": "public, max-age=60"
    });
    return res.end(JSON.stringify({ page: "about" }));
  }
  if (req.url === "/profile") {
    res.writeHead(200, {
      "Content-Type": "application/json",
      "Cache-Control": "private, no-store"
    });
    return res.end(JSON.stringify({ page: "profile" }));
  }
  res.writeHead(404, { "Content-Type": "application/json" });
  res.end(JSON.stringify({ error: "Not Found" }));
});
server.listen(3000);
~~~

about разрешает публичному кешу хранить ответ 60 секунд. private запрещает shared cache использовать персональный профиль; no-store запрещает его сохранять. Обработчик сначала проверяет метод, затем путь. writeHead задаёт HTTP-статус и headers; end посылает тело и завершает ответ. Персональный ответ нельзя кешировать публично. Кеширование и Cache-Control описаны в лекции 10.
