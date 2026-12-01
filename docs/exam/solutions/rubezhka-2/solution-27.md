# Рубежка №2 — билет 27

## Теоретический вопрос 1

> Кеширование в метафреймворках: что может кешироваться и когда кеш недопустим?

### Подробный ответ

Можно кешировать HTML, результаты data loading, API-ответы и статические ресурсы на уровнях браузера/CDN. **Cache Hit** — подходящее значение найдено; **Cache Miss** — его получают из источника. Кеши разных уровней имеют отдельные ключи и правила. Лекция 10 включает TTL, Cache-Control, ETag, revalidation и инвалидацию после CRUD.

Общий публичный кеш нельзя использовать для ответа, зависящего от пользователя/роли/сессии: возможна утечка данных. Ключ должен учитывать параметры ответа, а срок — допустимую свежесть. После изменения студента обновляют/инвалидируют связанные карточку и список.

## Теоретический вопрос 2

> Event Loop в Node.js: основные фазы и роль микрозадач.

### Подробный ответ

Основные фазы лекции 11: **timers** (setTimeout/setInterval), **pending callbacks**, **poll** (I/O), **check** (setImmediate), **close callbacks**. JS callbacks исполняются по очереди в основном потоке. Очереди process.nextTick и Promise microtasks — не фазы libuv; они обрабатываются между callback/фазами.

В CommonJS nextTick обычно идёт перед Promise microtask. С libuv 1.45/Node.js 20 timers выполняются после poll; порядок setTimeout(0) и setImmediate из главного скрипта не гарантирован. Таймер задаёт минимальный порог, не точное время. Источники: лекция 11 и [документация Node Event Loop](https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick).

## Практическое задание

> Напишите код динамического маршрута /students/[id] в выбранном метафреймворке. Получите id из параметров, загрузите данные студента на сервере, выведите ФИО и группу; при отсутствии студента верните страницу 404.

### Решение и подробный разбор

~~~vue
<!-- app/pages/students/[id].vue -->
<script setup>
const route = useRoute();
const id = computed(() => String(route.params.id));
const { data: student, error } = await useAsyncData(
  () => "student:" + id.value,
  () => $fetch("/api/students/" + encodeURIComponent(id.value))
);
if (error.value?.statusCode === 404) {
  throw createError({ statusCode: 404, statusMessage: "Студент не найден" });
}
const fullName = computed(() => student.value?.fullName ?? "");
const group = computed(() => student.value?.group ?? "");
</script>
<template>
  <main v-if="student">
    <h1>{{ fullName }}</h1>
    <p>Группа: {{ group }}</p>
  </main>
</template>
~~~

[ id ] в имени файла — динамический параметр; useRoute читает его, computed приводит к строке. Ключ useAsyncData зависит от id, чтобы данные разных студентов не смешивались. Загрузчик обращается к API на сервере при SSR и передаёт результат браузеру для hydration. Ошибка 404 превращается в корректный HTTP 404 через createError. fullName/group — вычисляемые поля. Другие ошибки нельзя выдавать за отсутствие записи. Источник: лекция 10, [Nuxt useAsyncData](https://nuxt.com/docs/api/composables/use-async-data).
