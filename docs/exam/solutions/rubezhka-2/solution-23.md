# Рубежка №2 — билет 23

## Теоретический вопрос 1

> Обработка HTTP-запроса в Node.js: от готовности сокета до JS callback.

### Подробный ответ

Node не создаёт JS-поток на каждое соединение. ОС отслеживает неблокирующий сетевой ввод-вывод (например, epoll, kqueue, IOCP). Когда сокет готов, libuv получает уведомление; Event Loop запускает callback HTTP-сервера. Код разбирает запрос, может начать асинхронный I/O, а завершение операции позднее приводит к следующему callback.

JS callback всё равно исполняется в основном потоке. Долгое вычисление в нём задерживает остальные запросы. Это разобрано в лекции 11: «Что ОС знает о сокете», «Два пути асинхронности», «Путь HTTP-запроса до callback».

## Теоретический вопрос 2

> Worker Threads и child_process в Node.js. Когда выбирать поток, а когда процесс?

### Подробный ответ

**Worker Threads** исполняют JavaScript в дополнительных потоках того же процесса; подходят для CPU-bound вычислений, чтобы не блокировать главный Event Loop. Данные передают сообщениями, копированием structured clone, transferable ArrayBuffer либо общей памятью SharedArrayBuffer с синхронизацией.

**child_process** запускает отдельный процесс с независимой памятью и жизненным циклом; подходит для запуска внешней программы, изоляции и независимого перезапуска. Межпроцессное взаимодействие обычно дороже. Не путать с libuv Thread Pool: он выполняет часть системных/native операций, а Worker Threads — пользовательский JS. Это центральное различие лекции 11.

## Практическое задание

> Напишите два JavaScript-модуля ES Modules: students.mjs экспортирует функцию findStudentById(students, id), а main.mjs импортирует её, вызывает для массива из двух студентов и выводит найденного студента. Используйте import и export.

### Решение и подробный разбор

~~~js
// students.mjs
export function findStudentById(students, id) {
  return students.find(student => student.id === id);
}
~~~

~~~js
// main.mjs
import { findStudentById } from "./students.mjs";
const students = [
  { id: 1, name: "Анна Иванова" },
  { id: 2, name: "Борис Петров" }
];
const found = findStudentById(students, 2);
console.log(found);
~~~

export публикует именованную функцию, фигурные скобки import выбирают это имя. findStudentById принимает массив и id; find возвращает совпавший объект либо undefined. students — тестовые записи, found — результат. .mjs включает режим ES Modules в Node. Запуск: node main.mjs.
