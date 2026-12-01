# Рубежка №2 — билет 7

## Теоретический вопрос 1

> Slots, children и композиция компонентов. Зачем родителю передавать содержимое?

### Подробный ответ

Slot/`children` позволяет компоненту-контейнеру определить общую оболочку, а родителю передать внутреннее содержимое. Контейнер знает оформление и расположение, но не обязан знать конкретную разметку содержимого. Это даёт композицию вместо множества специальных props для каждого варианта.

```vue
<!-- Card.vue -->
<template><section class="card"><slot /></section></template>

<!-- Родитель -->
<Card><h2>Студент</h2><p>Группа P3222</p></Card>
```

В React похожую роль играет `children`: `<Card><StudentDetails /></Card>`. Именованные slots подходят, когда у компонента несколько областей, например `header`, `default` и `actions`. Slot не является механизмом управления произвольным состоянием; он задаёт точку композиции содержимого.

**Опора на лекцию:** лекция 9 рассматривает slots и композицию. **Дополнение:** конкретный синтаксис — [Vue slots](https://vuejs.org/guide/components/slots.html) и [React children](https://react.dev/learn/passing-props-to-a-component).

## Теоретический вопрос 2

> Глобальный store: зачем он нужен и как организован на примере Pinia или аналога?

### Подробный ответ

Store нужен для состояния, которым пользуются разные несоседние компоненты или которое должно переживать переходы между страницами: текущая сессия, список студентов, настройки фильтра. Он централизует данные и операции. Локальное состояние формы или раскрытой подсказки обычно лучше оставить рядом с компонентом.

В Pinia store обычно описывает **state** (хранимые данные), **getters** (производные значения) и **actions** (операции изменения/асинхронная логика). Компоненты получают store и вызывают его действия; UI обновляется реактивно.

```js
export const useStudentsStore = defineStore('students', {
  state: () => ({ items: [], status: 'idle' }),
  getters: { count: state => state.items.length },
  actions: {
    async load() {
      this.status = 'loading';
      try { this.items = await api.list(); this.status = 'success'; }
      catch { this.status = 'error'; }
    }
  }
});
```

**Опора на лекцию:** state management и глобальное состояние. **Дополнение:** Pinia `state`, `getters` и `actions` — [официальное руководство](https://pinia.vuejs.org/core-concepts/).

## Практическое задание

> Напишите минимальный глобальный auth-store для user и role с операциями login(user, role) и logout(). Покажите два независимых компонента, которые читают это состояние и обновляют отображение после login/logout (любой изученный фреймворк).

### Решение и подробный разбор

~~~ts
import { defineStore } from "pinia";

export const useAuthStore = defineStore("auth", {
  state: () => ({
    user: null as null | { name: string },
    role: null as null | string
  }),
  actions: {
    login(user, role) {
      this.user = user;
      this.role = role;
    },
    logout() {
      this.user = null;
      this.role = null;
    }
  }
});
~~~

~~~vue
<!-- UserBadge.vue -->
<script setup>
import { useAuthStore } from "@/stores/auth";
const auth = useAuthStore();
</script>
<template>{{ auth.user?.name ?? "Гость" }}</template>
~~~

~~~vue
<!-- RoleBadge.vue -->
<script setup>
import { useAuthStore } from "@/stores/auth";
const auth = useAuthStore();
</script>
<template>{{ auth.role ?? "Нет роли" }}</template>
~~~

auth — store с id auth. state содержит user/role; login записывает значения, logout очищает. Оба компонента получают один реактивный store, поэтому изменяются после login/logout без передачи props через промежуточные элементы. Это предотвращает props drilling (лекция 9). Store не заменяет server authorization: backend сам проверяет JWT и права.
