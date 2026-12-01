# Рубежка №2 — билет 5

## Теоретический вопрос 1

> Reconciliation и key при рендеринге списков. Почему индекс массива может быть плохим ключом?

### Подробный ответ

Reconciliation — сопоставление предыдущего описания интерфейса с новым после изменения данных. Фреймворк решает, какие элементы сохранить, обновить, переместить или удалить. `key` помогает связать компонент списка с конкретной записью между рендерами.

```jsx
students.map(student => <StudentRow key={student.id} student={student} />)
```

Индекс массива — плохой ключ для списка, который сортируется, фильтруется или меняет состав. После удаления первой записи индексы сдвигаются, и фреймворк может связать введённый текст, фокус или локальное состояние строки с другой записью. Ключ должен быть уникальным среди соседей и стабильным во времени; обычно это постоянный ID данных. Не создавайте `Math.random()` при каждом рендере.

**Опора на лекцию:** компонентный рендеринг и идентичность элементов. **Дополнение:** правила `key` — [официальная документация React](https://react.dev/learn/rendering-lists).

## Теоретический вопрос 2

> Props и события компонентов. Передача данных между родителем и потомком.

### Подробный ответ

Props передают входные данные от родителя к ребёнку; ребёнок рассматривает их как вход и не должен мутировать. Событие или callback сообщает родителю о действии: пользователь изменил значение, выбрал запись или запросил сохранение. Родитель владеет состоянием и решает, как его обновить.

```vue
<!-- StudentName.vue -->
<script setup>
defineProps({ name: String });
const emit = defineEmits(['rename']);
</script>
<template>
  <button @click="emit('rename', 'Анна')">Переименовать {{ name }}</button>
</template>
```

```jsx
<StudentName name={student.name} onRename={name => setStudent({ ...student, name })} />
```

Props задают направление вниз, события/колбэки — уведомление вверх. Если одна и та же информация проходит через много промежуточных компонентов, это может быть prop drilling; сначала проверьте, не стоит ли изменить границы компонентов или поднять общий state.

**Опора на лекцию:** лекция 9, props и callback props. **Дополнение:** синтаксис см. в [Vue component events](https://vuejs.org/guide/components/events.html) и [React props](https://react.dev/learn/passing-props-to-a-component).

## Практическое задание

> Напишите код разбиения StudentPage на StudentToolbar, StudentList и StudentCard: StudentToolbar вызывает callback смены фильтра, StudentList получает массив студентов, StudentCard получает одного студента и вызывает onEdit(isuId). Покажите использование компонентов в StudentPage.

### Решение и подробный разбор

~~~vue
<!-- StudentPage.vue -->
<script setup>
import { ref } from "vue";
const students = ref([]);
const groupFilter = ref("");

function setGroup(group) {
  groupFilter.value = group;
}
function editStudent(isuId) {
  console.log("Редактировать", isuId);
}
</script>
<template>
  <StudentToolbar :group="groupFilter" @change-group="setGroup" />
  <StudentList :students="students" @edit="editStudent" />
</template>
~~~

~~~vue
<!-- StudentToolbar.vue -->
<script setup>
defineProps({ group: String });
defineEmits(["change-group"]);
</script>
<template>
  <select :value="group" @change="$emit('change-group', $event.target.value)">
    <option value="">Все группы</option>
    <option value="M3201">M3201</option>
    <option value="M3202">M3202</option>
  </select>
</template>
~~~

~~~vue
<!-- StudentList.vue -->
<script setup>
defineProps({ students: { type: Array, default: () => [] } });
defineEmits(["edit"]);
</script>
<template>
  <StudentCard
    v-for="student in students"
    :key="student.isuId"
    :student="student"
    @edit="$emit('edit', $event)"
  />
</template>
~~~

~~~vue
<!-- StudentCard.vue -->
<script setup>
defineProps({ student: { type: Object, required: true } });
defineEmits(["edit"]);
</script>
<template>
  <article>
    <h2>{{ student.name }}</h2>
    <p>{{ student.group }}</p>
    <button @click="$emit('edit', student.isuId)">Редактировать</button>
  </article>
</template>
~~~

StudentPage владеет общими данными и groupFilter. StudentToolbar получает группу через prop, а событие change-group несёт выбранное значение; setGroup обновляет состояние родителя. StudentList получает массив, создаёт карточку для каждой записи и использует isuId как стабильный key. StudentCard показывает одного студента, а событие edit передаёт вверх его isuId; List пробрасывает это событие родителю, где editStudent открывает форму редактирования. В цепочке данные идут вниз через props, события — вверх. Это контракт компонентов из лекции 9.
