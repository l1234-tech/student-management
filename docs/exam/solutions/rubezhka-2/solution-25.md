# Рубежка №2 — билет 25

## Теоретический вопрос 1

> Node.js как backend-платформа: преимущества, ограничения и типовые задачи.

### Подробный ответ

Node.js — runtime: V8 исполняет JavaScript, Node Core даёт API, libuv — асинхронный ввод-вывод. Один Event Loop обслуживает множество соединений, пока они преимущественно ждут сеть/диск. Типовые применения — REST API, BFF/proxy, real-time соединения и SSR.

Преимущества: общий язык с frontend, большая экосистема, удобство I/O-bound задач. Ограничение: длинный синхронный callback или CPU-heavy вычисление блокирует Event Loop и ухудшает задержку всем запросам. Тяжёлый JS нужно вынести в Worker Threads/процесс. Источник — лекция 11.

## Теоретический вопрос 2

> Middleware в метафреймворках: проверки и перенаправления до рендеринга.

### Подробный ответ

Middleware — функция-посредник перед обработкой маршрута или HTTP-запроса. Она может проверить сессию/роль, остановить обработку, перенаправить или изменить внутренний путь. В Nuxt route middleware связано с навигацией, server middleware — с обработкой серверного HTTP запроса.

Redirect меняет URL в браузере; rewrite меняет внутренний обработчик, сохраняя URL. Клиентская проверка улучшает UX, но не защищает API: backend должен самостоятельно проверять JWT/сессию и права на каждую операцию. Источник — лекция 10 и контекст лабораторной №5.

## Практическое задание

> Напишите небольшой HTTP-обработчик Node.js: с помощью node:fs/promises асинхронно прочитайте students.json, преобразуйте массив студентов методом map и верните JSON-ответ. Добавьте обработку ошибки чтения; в комментариях отметьте операции JavaScript и API Node.js.

### Решение и подробный разбор

~~~js
const http = require("node:http");
const { readFile } = require("node:fs/promises");

const server = http.createServer(async (req, res) => {
  try {
    const text = await readFile("./students.json", "utf8"); // Node async file API
    const students = JSON.parse(text);                      // JavaScript parse
    const result = students.map(student => ({               // JavaScript transform
      id: student.id,
      displayName: student.name + " — " + student.group
    }));
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify(result));                        // Node response + JS serialization
  } catch (error) {
    console.error(error);
    res.writeHead(500, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ error: "Не удалось прочитать файл" }));
  }
});
server.listen(3000);
~~~

readFile — Node API, асинхронно читает диск; await ожидает Promise, не занимая поток синхронным ожиданием. JSON.parse — JavaScript преобразование строки в структуру данных. map строит новый массив представлений, исходный не меняет. writeHead/end — HTTP API Node; JSON.stringify сериализует данные. catch обрабатывает ошибку чтения или JSON и возвращает 500. В production стоит проверять URL и форму данных.
