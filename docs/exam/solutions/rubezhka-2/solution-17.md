# Рубежка №2 — билет 17

## Теоретический вопрос 1

> RxJS: Observable и Observer. Отличие потока событий от Promise.

### Подробный ответ

Observable описывает поток уведомлений, а Observer задаёт обработчики `next`, `error` и `complete`. Поток может выдать ноль, одно или много значений во времени. Подписка запускает или подключает обработку; `unsubscribe()` позволяет прекратить участие и освободить ресурс.

Promise представляет один будущий результат: он завершается одним значением или ошибкой. У Promise нет встроенного метода отмены, тогда как Observable по контракту подписки можно отписать; реально ли это остановит сетевую операцию — зависит от источника и адаптера. Observable поддерживает операторы преобразования и комбинирования последовательностей, поэтому подходит для событий ввода и длительных потоков.

```ts
const observer = {
  next: value => console.log(value),
  error: error => console.error(error),
  complete: () => console.log('готово')
};
const subscription = stream$.subscribe(observer);
subscription.unsubscribe();
```

**Опора на лекцию:** RxJS. **Дополнение:** [RxJS Subscription](https://rxjs.dev/guide/subscription) и API Observables.

## Теоретический вопрос 2

> Hash Routing и History API. Отличия и требования к серверу.

### Подробный ответ

Hash routing хранит маршрут после `#`, например `/#/students/42`. Фрагмент не отправляется серверу как часть HTTP-пути, поэтому простая статическая раздача часто работает без настройки серверных маршрутов. URL выглядит менее чисто, а часть браузерных функций фрагмента уже занята.

History API позволяет использовать обычный путь `/students/42`; router меняет историю через `pushState`/`replaceState` и обрабатывает `popstate`. Но при прямом запросе такого URL сервер должен вернуть SPA shell (или обработать маршрут на сервере). Без fallback перезагрузка страницы может дать 404. Оба варианта требуют, чтобы router корректно восстанавливал состояние при Back/Forward.

**Опора на лекцию:** навигация SPA и маршрутизация. **Дополнение:** [MDN History API](https://developer.mozilla.org/en-US/docs/Web/API/History_API) и [hash routing](https://developer.mozilla.org/en-US/docs/Glossary/Hash_routing).

## Практическое задание

> Напишите два фрагмента RxJS-кода: (а) combineLatest для реактивной фильтрации students$ по значению groupFilter$; (б) forkJoin для одновременного получения профиля и настроек через два одноразовых HTTP-запроса.

### Решение и подробный разбор

~~~ts
import { combineLatest, forkJoin, from } from "rxjs";
import { map } from "rxjs/operators";

const filteredStudents$ = combineLatest([students$, groupFilter$]).pipe(
  map(([students, group]) =>
    group ? students.filter(student => student.group === group) : students
  )
);

const dashboard$ = forkJoin({
  profile: from(fetch("/api/profile").then(r => r.json())),
  settings: from(fetch("/api/settings").then(r => r.json()))
});
~~~

combineLatest ждёт по первому значению каждого потока, затем при любом обновлении пересчитывает. students$ — массив, groupFilter$ — критерий; map возвращает отфильтрованный список. forkJoin ждёт завершения всех конечных Observable и выдаёт один объект с последними значениями. from превращает Promise fetch в Observable. Ошибка любого источника завершит forkJoin ошибкой, если её не обработать. Источник — лекция 9 и [RxJS forkJoin](https://rxjs.dev/api/index/function/forkJoin).
