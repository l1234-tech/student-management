# Рубежка №2 — билет 13

## Теоретический вопрос 1

> Path- и query-параметры URL как часть состояния интерфейса.

### Подробный ответ

Path-параметры обычно идентифицируют ресурс или маршрут: `/students/42` означает страницу студента с ID 42. Query-параметры обычно задают необязательные параметры представления/выборки: `/students?group=P3222&page=2&sort=name`.

URL удобен для состояния, которое пользователь должен сохранить, скопировать или восстановить через Back/Forward: выбранный раздел, поиск, фильтр и пагинация. Секреты и токены в URL помещать нельзя: URL может попасть в историю, журналы и заголовок Referer. Разбирайте и валидируйте параметры — текст из URL является внешним вводом.

**Опора на лекцию:** навигация SPA и REST-маршруты. **Дополнение:** синтаксис path/query определяется router и серверным API.

## Теоретический вопрос 2

> Формы в SPA: controlled и uncontrolled inputs, обработка отправки.

### Подробный ответ

Controlled input хранит значение в state: отображаемое значение задаётся приложением, а `onChange` обновляет state. Это удобно для мгновенной валидации, форматирования и синхронизации нескольких полей. Uncontrolled input хранит значение в DOM; приложение читает его при отправке через `FormData` или ref. Такой вариант проще для небольших форм, но хуже подходит для логики, зависящей от каждого изменения.

```jsx
function NameForm() {
  const [name, setName] = useState('');
  return <input value={name} onChange={e => setName(e.target.value)} />;
}
```

При submit остановите стандартную перезагрузку, проверьте данные, покажите loading, отправьте запрос и отобразите успех или ошибку. Серверная проверка всё равно обязательна: клиентскую валидацию можно обойти.

**Опора на лекцию:** формы и состояние компонентов. **Дополнение:** controlled/uncontrolled различие см. в [React sharing state](https://react.dev/learn/sharing-state-between-components).

## Практическое задание

> Напишите код родительской страницы с общим фильтром группы для StudentFilter и StudentList. Состояние фильтра храните в родителе, состояние открытой модалки — локально в StudentList, а текущего пользователя получите из глобального auth-store.

### Решение и подробный разбор

~~~vue
<!-- StudentPage.vue -->
<script setup>
import { computed, ref } from "vue";
import { useAuthStore } from "@/stores/auth";
const auth = useAuthStore();
const groupFilter = ref("");
const students = ref([
  { isuId: 101, name: "Анна", group: "M3201" },
  { isuId: 102, name: "Борис", group: "M3202" }
]);
const filtered = computed(() =>
  groupFilter.value
    ? students.value.filter(s => s.group === groupFilter.value)
    : students.value
);
</script>
<template>
  <p>{{ auth.user?.name ?? "Гость" }}</p>
  <StudentFilter v-model:group="groupFilter" />
  <StudentList :students="filtered" />
</template>
~~~

~~~vue
<!-- StudentList.vue -->
<script setup>
import { ref } from "vue";
defineProps({ students: Array });
const openedId = ref(null);
</script>
<template>
  <StudentCard
    v-for="student in students"
    :key="student.isuId"
    :student="student"
    @edit="openedId = $event"
  />
  <StudentModal v-if="openedId !== null" :isu-id="openedId"
    @close="openedId = null" />
</template>
~~~

groupFilter принадлежит родителю, так как фильтрует и управляет двумя дочерними блоками. filtered — computed список. auth.user берётся из глобального store. openedId — локальное состояние StudentList для выбора/открытия модалки; событие edit передаёт id. Состояние не помещается в глобальный store без необходимости. Это разделение local/shared state из лекции 9.
