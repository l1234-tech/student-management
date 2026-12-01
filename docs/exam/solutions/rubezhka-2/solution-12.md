# Рубежка №2 — билет 12

## Теоретический вопрос 1

> Клиентская навигация в SPA. Как изменяются URL и содержимое страницы без полной перезагрузки HTML-документа?

### Подробный ответ

Router перехватывает внутреннюю навигацию, сопоставляет URL с маршрутом, обновляет историю браузера и отображает нужную страницу или компонент. Данные для страницы могут быть загружены отдельно через API. При обычном переходе внутри приложения браузер не получает новый HTML-документ целиком.

History API позволяет вызвать `history.pushState()`/`replaceState()` и обработать переходы назад/вперёд через `popstate`; router связывает эти события с маршрутом. При прямом открытии `/students/42` сервер должен вернуть приложение или обработать URL маршрута, иначе пользователь получит 404 ещё до запуска JavaScript. Ссылки должны сохранять доступность и базовое поведение, а не быть только кликабельными `div`.

**Опора на лекцию:** лекция 8, SPA и навигация. **Дополнение:** [History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API/Working_with_the_History_API).

## Теоретический вопрос 2

> Lazy Loading и Code Splitting. Как они влияют на загрузку SPA?

### Подробный ответ

Code splitting делит JavaScript на чанки, которые можно загружать отдельно. Lazy loading откладывает загрузку части кода до момента, когда она потребуется, например при открытии страницы отчётов. Это уменьшает начальный объём JavaScript для пользователя, который эту страницу не открывает.

```js
const ReportsPage = () => import('./pages/ReportsPage.vue');
```

У разделения есть издержки: дополнительный запрос/ожидание при первом открытии чанка, необходимость показывать состояние загрузки и корректно обрабатывать сбой. Важно делить по маршрутам или крупным возможностям, а не превращать каждый мелкий компонент в отдельную загрузку. Оптимизация проверяется по фактическому размеру и метрикам загрузки.

**Опора на лекцию:** SPA и организация клиентского кода. **Дополнение:** техника зависит от сборщика и router проекта.

## Практическое задание

> Напишите код маршрута /students/:id и компонента страницы студента на выбранном SPA-фреймворке. Получите id из URL, загрузите GET /api/students/{id}, покажите состояние загрузки, карточку либо сообщение «Не найдено» при 404.

### Решение и подробный разбор

~~~ts
import { createRouter, createWebHistory } from "vue-router";
import StudentPage from "./StudentPage.vue";

export const router = createRouter({
  history: createWebHistory(),
  routes: [{ path: "/students/:id", component: StudentPage }]
});
~~~

~~~vue
<script setup>
import { onMounted, ref } from "vue";
import { useRoute } from "vue-router";

const route = useRoute();
const student = ref(null);
const loading = ref(true);
const notFound = ref(false);
const error = ref("");

onMounted(async () => {
  try {
    const response = await fetch(
      "/api/students/" + encodeURIComponent(route.params.id)
    );
    if (response.status === 404) {
      notFound.value = true;
      return;
    }
    if (!response.ok) throw new Error("HTTP " + response.status);
    student.value = await response.json();
  } catch {
    error.value = "Не удалось загрузить студента";
  } finally {
    loading.value = false;
  }
});
</script>
<template>
  <p v-if="loading">Загрузка...</p>
  <p v-else-if="notFound">Не найдено</p>
  <p v-else-if="error">{{ error }}</p>
  <article v-else-if="student">{{ student.name }} — {{ student.group }}</article>
</template>
~~~

:id — параметр маршрута. useRoute читает URL; onMounted запускает GET в браузере. student хранит JSON, loading показывает ожидание, notFound отличает HTTP 404, error — другие сбои. finally выполняется в любом исходе. Это CSR-экран Not Found; при SSR надо также выставить HTTP статус 404. Если id может быстро меняться, наблюдают за параметром и отменяют устаревший запрос.
