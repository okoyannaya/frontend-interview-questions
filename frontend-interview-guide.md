# Frontend Interview Guide: JavaScript, TypeScript, React, Next.js, Node.js, Build Tools

Практический конспект для подготовки к собеседованиям по frontend-разработке.  
Фокус: **React, TypeScript, JavaScript, немного Next.js, Node.js, сборщики и темы вокруг frontend**.

## Оглавление

1. [JavaScript Core](#1-javascript-core)
2. [JavaScript: строки](#2-javascript-строки)
3. [JavaScript: числа](#3-javascript-числа)
4. [JavaScript: массивы](#4-javascript-массивы)
5. [JavaScript: объекты](#5-javascript-объекты)
6. [Set, Map, WeakMap, WeakSet](#6-set-map-weakmap-weakset)
7. [Асинхронный JavaScript](#7-асинхронный-javascript)
8. [DOM и Browser API](#8-dom-и-browser-api)
9. [HTML](#9-html)
10. [CSS](#10-css)
11. [TypeScript](#11-typescript)
12. [React: база](#12-react-база)
13. [React Hooks](#13-react-hooks)
14. [React: продвинутые темы](#14-react-продвинутые-темы)
15. [React + TypeScript](#15-react--typescript)
16. [State Management](#16-state-management)
17. [Работа с API](#17-работа-с-api)
18. [Next.js](#18-nextjs)
19. [Почему Next.js используется без Webpack/Vite напрямую](#19-почему-nextjs-используется-без-webpackvite-напрямую)
20. [Сборщики и инструменты](#20-сборщики-и-инструменты)
21. [Node.js](#21-nodejs)
22. [npm и пакетные менеджеры](#22-npm-и-пакетные-менеджеры)
23. [Архитектура frontend-приложений](#23-архитектура-frontend-приложений)
24. [Формы](#24-формы)
25. [Роутинг](#25-роутинг)
26. [Производительность](#26-производительность)
27. [Безопасность во frontend](#27-безопасность-во-frontend)
28. [Тестирование](#28-тестирование)
29. [Git](#29-git)
30. [Browser Rendering](#30-browser-rendering)
31. [Accessibility](#31-accessibility)
32. [SEO](#32-seo)
33. [Алгоритмические темы для frontend](#33-алгоритмические-темы-для-frontend)
34. [Практические задачи](#34-практические-задачи)
35. [Вопросы уровня Middle](#35-вопросы-уровня-middle)
36. [Порядок повторения](#36-порядок-повторения)

---

## 1. JavaScript Core

[↑ к оглавлению](#оглавление)

JavaScript - динамический, интерпретируемый язык с прототипным наследованием, first-class functions и однопоточной моделью выполнения в основном потоке. На собеседованиях чаще всего проверяют не синтаксис, а понимание **типов, областей видимости, замыканий, контекста `this`, прототипов и асинхронной модели**.

### Переменные

`var`, `let`, `const` отличаются областью видимости, hoisting и возможностью повторного объявления.

- `var` имеет function scope, всплывает и инициализируется как `undefined`.
- `let` имеет block scope, всплывает, но находится в TDZ до объявления.
- `const` имеет block scope, требует инициализации сразу, запрещает переприсваивание идентификатора.

Важно: `const` не делает объект неизменяемым.

```js
const user = { name: "Ann" };
user.name = "Kate"; // можно
user = {}; // нельзя
```

### Типы данных

Примитивы:

- `string`
- `number`
- `bigint`
- `boolean`
- `undefined`
- `symbol`
- `null`

Объектный тип:

- `object`

Особенность: `typeof null === "object"` - историческая ошибка языка.

```js
typeof null; // "object"
typeof []; // "object"
typeof function () {}; // "function"
```

### Примитивы и объекты

Примитивы сравниваются по значению. Объекты сравниваются по ссылке.

```js
1 === 1; // true
{} === {}; // false
[] === []; // false
```

При вызове методов у примитивов JS временно оборачивает значение в объект-обертку:

```js
"hello".toUpperCase(); // "HELLO"
```

### Приведение типов

`==` сравнивает с приведением типов. `===` сравнивает без неявного приведения.

```js
0 == false; // true
0 === false; // false
null == undefined; // true
null === undefined; // false
```

На практике почти всегда используют `===`, потому что оно предсказуемее.

### Truthy и falsy

Falsy-значения:

- `false`
- `0`
- `-0`
- `0n`
- `""`
- `null`
- `undefined`
- `NaN`

Все остальные значения truthy, включая:

- `[]`
- `{}`
- `"0"`
- `"false"`

### Области видимости

JS использует lexical scope: функция запоминает область видимости, в которой была создана.

```js
function outer() {
  const value = 10;

  return function inner() {
    return value;
  };
}
```

`inner` имеет доступ к `value`, даже когда `outer` уже завершилась. Это замыкание.

### Hoisting и TDZ

Hoisting - механизм, при котором объявления переменных и функций обрабатываются до выполнения кода.

```js
console.log(a); // undefined
var a = 1;
```

С `let` и `const` переменная тоже поднимается, но до строки объявления находится в Temporal Dead Zone.

```js
console.log(a); // ReferenceError
let a = 1;
```

### Функции

Функции в JS - first-class citizens. Их можно передавать как аргументы, возвращать из других функций, хранить в переменных и объектах.

Виды функций:

- function declaration
- function expression
- arrow function
- method
- constructor function
- async function
- generator function

Arrow function не имеет собственного `this`, `arguments`, `super` и не может использоваться как constructor.

### `this`

`this` определяется способом вызова функции, а не местом объявления, кроме arrow functions.

```js
const user = {
  name: "Ann",
  say() {
    return this.name;
  },
};

user.say(); // "Ann"
```

Потеря контекста:

```js
const say = user.say;
say(); // this уже не user
```

Фиксация контекста:

- `bind` возвращает новую функцию с привязанным `this`
- `call` вызывает функцию сразу с указанным `this`
- `apply` как `call`, но аргументы передаются массивом

### Прототипы

В JS наследование реализовано через prototype chain. Если свойства нет у объекта, поиск идет в его прототип.

```js
const user = { name: "Ann" };
user.toString; // найдено в Object.prototype
```

Классы в JS - синтаксическая оболочка над прототипным наследованием.

### Модули

ES Modules:

```js
export const value = 1;
import { value } from "./file.js";
```

CommonJS:

```js
module.exports = value;
const value = require("./file");
```

В frontend-коде чаще используются ES Modules.

---

## 2. JavaScript: строки

[↑ к оглавлению](#оглавление)

Строки в JavaScript immutable: метод строки не меняет исходную строку, а возвращает новую.

```js
const text = "hello";
text.toUpperCase(); // "HELLO"
text; // "hello"
```

### Создание строк

```js
const a = "text";
const b = 'text';
const c = `text ${a}`;
```

Шаблонные строки позволяют делать интерполяцию и многострочный текст.

### Индексы и длина

```js
const str = "hello";
str[0]; // "h"
str.length; // 5
```

`length` считает UTF-16 code units, а не всегда видимые символы. Emoji могут занимать больше одной позиции.

### Основные методы

Поиск:

- `includes(value)` - есть ли подстрока
- `startsWith(value)` - начинается ли строка с подстроки
- `endsWith(value)` - заканчивается ли строка подстрокой
- `indexOf(value)` - индекс первого вхождения или `-1`
- `lastIndexOf(value)` - индекс последнего вхождения

Получение части строки:

- `slice(start, end)`
- `substring(start, end)`
- `at(index)`
- `charAt(index)`

Изменение регистра и пробелов:

- `toLowerCase()`
- `toUpperCase()`
- `trim()`
- `trimStart()`
- `trimEnd()`

Преобразование:

- `split(separator)` - строка в массив
- `replace(search, replacement)` - заменить первое совпадение
- `replaceAll(search, replacement)` - заменить все совпадения
- `concat(value)` - объединить строки
- `padStart(length, filler)`
- `padEnd(length, filler)`
- `repeat(count)`

Регулярные выражения:

- `match(regexp)`
- `matchAll(regexp)`
- `search(regexp)`
- `replace(regexp, replacement)`

### `slice` vs `substring`

`slice` поддерживает отрицательные индексы.

```js
"hello".slice(-2); // "lo"
```

`substring` отрицательные значения приводит к `0`.

```js
"hello".substring(-2); // "hello"
```

### Частые задачи

- проверить наличие подстроки
- обрезать пробелы
- привести к нижнему регистру перед сравнением
- разбить строку на слова
- собрать строку из массива
- заменить символы или слова
- распарсить query-like строки

---

## 3. JavaScript: числа

[↑ к оглавлению](#оглавление)

В JavaScript основной числовой тип - `number`. Он хранится как 64-битное число с плавающей точкой по стандарту IEEE 754.

### Особенности `number`

```js
typeof 1; // "number"
typeof NaN; // "number"
typeof Infinity; // "number"
```

`NaN` означает Not-a-Number, но сам имеет тип `number`.

```js
NaN === NaN; // false
Number.isNaN(NaN); // true
```

### Проблема точности

```js
0.1 + 0.2; // 0.30000000000000004
```

Для денег нельзя бездумно использовать дробные числа. Частый подход - хранить сумму в минимальных единицах: копейках, центах.

### `BigInt`

`bigint` нужен для целых чисел больше безопасного диапазона `number`.

```js
const value = 9007199254740993n;
typeof value; // "bigint"
```

`number` и `bigint` нельзя смешивать в арифметике без явного преобразования.

### Парсинг

```js
Number("123"); // 123
parseInt("123px", 10); // 123
parseFloat("12.5px"); // 12.5
```

`Number("123px")` вернет `NaN`, а `parseInt("123px", 10)` вернет `123`.

### Проверки

- `Number.isNaN(value)`
- `Number.isFinite(value)`
- `Number.isInteger(value)`
- `Number.isSafeInteger(value)`

### Округление

- `Math.round(1.5)` - до ближайшего
- `Math.floor(1.9)` - вниз
- `Math.ceil(1.1)` - вверх
- `Math.trunc(1.9)` - отбросить дробную часть
- `toFixed(2)` - строка с фиксированным числом знаков

```js
(12.345).toFixed(2); // "12.35"
```

### Math API

- `Math.max`
- `Math.min`
- `Math.abs`
- `Math.pow`
- `Math.sqrt`
- `Math.random`

Для случайного целого в диапазоне:

```js
function randomInt(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}
```

---

## 4. JavaScript: массивы

[↑ к оглавлению](#оглавление)

Массив - объект с числовыми индексами и свойством `length`. Методы массивов делятся на **мутабельные** и **немутабельные**.

### Создание

```js
const list = [1, 2, 3];
const empty = new Array(3); // массив с 3 пустыми слотами
```

Пустые слоты отличаются от `undefined` и могут пропускаться некоторыми методами.

### Базовые операции

Мутабельные:

- `push` - добавить в конец
- `pop` - удалить с конца
- `shift` - удалить с начала
- `unshift` - добавить в начало
- `splice` - удалить/вставить по индексу
- `sort` - сортирует исходный массив
- `reverse` - разворачивает исходный массив
- `fill` - заполняет исходный массив

Немутабельные:

- `slice` - копия части массива
- `concat` - объединение
- `map` - преобразование
- `filter` - фильтрация
- `reduce` - свертка
- `toSorted` - новая отсортированная копия
- `toReversed` - новая развернутая копия
- `toSpliced` - новая копия с изменениями

### Перебор

`forEach` выполняет действие для каждого элемента и ничего полезного не возвращает.

```js
items.forEach((item) => console.log(item));
```

`map` возвращает новый массив такой же длины.

```js
const names = users.map((user) => user.name);
```

`filter` возвращает новый массив с элементами, прошедшими проверку.

```js
const activeUsers = users.filter((user) => user.active);
```

`find` возвращает первый найденный элемент или `undefined`.

```js
const user = users.find((user) => user.id === id);
```

`some` проверяет, есть ли хотя бы один подходящий элемент.  
`every` проверяет, подходят ли все элементы.

### `reduce`

`reduce` используется для получения одного результата из массива: суммы, объекта, Map, сгруппированных данных.

```js
const sum = numbers.reduce((acc, number) => acc + number, 0);
```

Группировка:

```js
const byRole = users.reduce((acc, user) => {
  acc[user.role] ??= [];
  acc[user.role].push(user);
  return acc;
}, {});
```

### Сортировка

По умолчанию `sort` сортирует элементы как строки.

```js
[10, 2, 1].sort(); // [1, 10, 2]
```

Правильно для чисел:

```js
[10, 2, 1].sort((a, b) => a - b); // [1, 2, 10]
```

### Частые ошибки

- использовать `map` ради side effects вместо `forEach`
- забыть `return` внутри callback
- мутировать массив в React state
- сортировать state напрямую через `sort`
- путать `slice` и `splice`

---

## 5. JavaScript: объекты

[↑ к оглавлению](#оглавление)

Объект - структура пар ключ-значение. Ключи обычного объекта являются строками или символами. Даже если ключ записан как число, он приводится к строке.

### Создание и доступ

```js
const user = {
  name: "Ann",
  age: 25,
};

user.name;
user["name"];
```

Скобочная нотация нужна для динамических ключей:

```js
const key = "name";
user[key];
```

### Копирование

Shallow copy:

```js
const copy = { ...user };
const copy2 = Object.assign({}, user);
```

Shallow copy копирует только верхний уровень. Вложенные объекты остаются теми же ссылками.

```js
const a = { profile: { name: "Ann" } };
const b = { ...a };
b.profile.name = "Kate";
console.log(a.profile.name); // "Kate"
```

Для deep clone можно использовать `structuredClone`, если данные поддерживаются этим алгоритмом.

```js
const copy = structuredClone(value);
```

### Object API

- `Object.keys(obj)` - массив ключей
- `Object.values(obj)` - массив значений
- `Object.entries(obj)` - массив пар `[key, value]`
- `Object.fromEntries(entries)` - объект из пар
- `Object.assign(target, source)` - копирование свойств
- `Object.freeze(obj)` - запретить изменение верхнего уровня
- `Object.seal(obj)` - запретить добавление/удаление свойств
- `Object.hasOwn(obj, key)` - проверить собственное свойство
- `Object.create(proto)` - создать объект с указанным прототипом

### `Object.freeze`

`freeze` не делает глубокую заморозку.

```js
const obj = Object.freeze({ nested: { value: 1 } });
obj.nested.value = 2; // можно
```

### Destructuring

```js
const { name, age } = user;
const { name: userName } = user;
```

С дефолтным значением:

```js
const { role = "user" } = user;
```

### Optional chaining

```js
user.profile?.avatar?.url;
```

Если часть цепочки `null` или `undefined`, выражение вернет `undefined`, а не упадет.

### Частые ошибки

- сравнивать объекты через `===`, ожидая сравнение по содержимому
- мутировать вложенные данные после shallow copy
- использовать объект как словарь, когда лучше подходит `Map`
- забывать, что порядок ключей имеет специальные правила для integer-like ключей

---

## 6. Set, Map, WeakMap, WeakSet

[↑ к оглавлению](#оглавление)

Эти структуры данных часто используют для уникальности, словарей, кешей и хранения метаданных.

### Set

`Set` хранит уникальные значения.

```js
const unique = new Set([1, 1, 2]);
Array.from(unique); // [1, 2]
```

Методы:

- `add`
- `has`
- `delete`
- `clear`
- `size`
- `values`
- `entries`

Удаление дублей:

```js
const uniqueValues = [...new Set(values)];
```

### Map

`Map` хранит пары ключ-значение. Ключом может быть любое значение, включая объект.

```js
const map = new Map();
const key = {};

map.set(key, "value");
map.get(key); // "value"
```

Методы:

- `set`
- `get`
- `has`
- `delete`
- `clear`
- `size`
- `keys`
- `values`
- `entries`

### Map vs Object

`Map` лучше, когда:

- ключи не только строки
- нужен частый add/delete
- нужен гарантированный удобный перебор
- структура используется именно как словарь

Объект лучше, когда:

- это модель данных
- нужны JSON-сериализация и обычные свойства
- ключи известны заранее

### WeakMap и WeakSet

`WeakMap` принимает только объекты в качестве ключей. Он не удерживает объект от garbage collection.

Использования:

- приватные данные, связанные с объектом
- кеши, которые не должны мешать сборке мусора
- метаданные для DOM-элементов

Ограничения:

- нельзя перебрать все элементы
- нет `size`

---

## 7. Асинхронный JavaScript

[↑ к оглавлению](#оглавление)

JavaScript выполняется в одном основном потоке, но асинхронность достигается через event loop, Web APIs/Node APIs, очереди задач и микрозадач.

### Callback

Callback - функция, переданная в другую функцию для вызова позже.

```js
setTimeout(() => {
  console.log("done");
}, 1000);
```

Проблема callback-подхода - вложенность, сложная обработка ошибок и трудное управление последовательностью.

### Promise

Promise имеет состояния:

- `pending`
- `fulfilled`
- `rejected`

```js
fetch("/api/users")
  .then((res) => res.json())
  .then((data) => console.log(data))
  .catch((error) => console.error(error))
  .finally(() => console.log("done"));
```

### async/await

`async` функция всегда возвращает Promise.  
`await` приостанавливает выполнение async-функции до завершения Promise.

```js
async function loadUsers() {
  try {
    const res = await fetch("/api/users");
    const data = await res.json();
    return data;
  } catch (error) {
    console.error(error);
  }
}
```

### Promise API

- `Promise.all` - ждет все, падает при первой ошибке
- `Promise.allSettled` - ждет все, возвращает статусы
- `Promise.race` - результат первого завершенного Promise
- `Promise.any` - первый успешно выполненный Promise
- `Promise.resolve`
- `Promise.reject`

### Event loop

Упрощенная модель:

1. Выполняется синхронный код в call stack.
2. Завершенные Promise callbacks попадают в microtask queue.
3. `setTimeout`, события, I/O callbacks попадают в task/macrotask queue.
4. После завершения текущего синхронного кода сначала выполняются microtasks.
5. Потом берется следующая macrotask.

Пример:

```js
console.log("A");

setTimeout(() => console.log("B"), 0);

Promise.resolve().then(() => console.log("C"));

console.log("D");
```

Порядок:

```text
A
D
C
B
```

### Fetch

`fetch` не считает HTTP 404/500 сетевой ошибкой. Promise отклоняется при сетевой ошибке, а не при любом плохом статусе.

```js
const res = await fetch("/api");

if (!res.ok) {
  throw new Error(`HTTP error: ${res.status}`);
}
```

### AbortController

Используется для отмены запроса.

```js
const controller = new AbortController();

fetch("/api", { signal: controller.signal });

controller.abort();
```

---

## 8. DOM и Browser API

[↑ к оглавлению](#оглавление)

DOM - объектная модель HTML-документа. Браузер представляет страницу как дерево узлов, с которыми можно работать через JavaScript.

### Поиск элементов

```js
document.querySelector(".button");
document.querySelectorAll(".item");
document.getElementById("root");
```

`querySelectorAll` возвращает статический `NodeList`, а не живую коллекцию.

### Изменение DOM

```js
const el = document.createElement("div");
el.textContent = "Hello";
document.body.append(el);
```

В React прямые изменения DOM обычно не делают, потому что React сам управляет DOM на основе состояния.

### События

Событие проходит фазы:

- capturing
- target
- bubbling

```js
button.addEventListener("click", (event) => {
  event.preventDefault();
  event.stopPropagation();
});
```

`preventDefault` отменяет поведение браузера.  
`stopPropagation` останавливает дальнейшее распространение события.

### Event delegation

Делегирование - обработчик ставится на родителя, а не на каждый дочерний элемент.

```js
list.addEventListener("click", (event) => {
  const item = event.target.closest("[data-id]");
  if (!item) return;
});
```

Полезно для списков и динамически добавляемых элементов.

### Storage

`localStorage`:

- хранит строки
- переживает закрытие вкладки
- синхронный API
- доступен JavaScript

`sessionStorage`:

- живет в рамках вкладки

Cookies:

- отправляются на сервер с запросами
- могут быть `HttpOnly`
- могут иметь `Secure` и `SameSite`

### Observer API

- `IntersectionObserver` - отслеживает попадание элемента в viewport
- `ResizeObserver` - отслеживает изменение размера элемента
- `MutationObserver` - отслеживает изменения DOM

---

## 9. HTML

[↑ к оглавлению](#оглавление)

HTML описывает структуру документа. Хорошая frontend-разработка начинается с семантической разметки, потому что она влияет на доступность, SEO и поведение браузера.

### Семантика

Семантические теги:

- `header`
- `nav`
- `main`
- `section`
- `article`
- `aside`
- `footer`
- `button`
- `form`
- `label`

Не стоит делать кнопку через `div`, если нужна кнопка. `button` уже имеет клавиатурное поведение, focus и семантику.

### Формы

Ключевые элементы:

- `form`
- `input`
- `textarea`
- `select`
- `option`
- `label`
- `fieldset`
- `legend`
- `button`

`label` должен быть связан с полем:

```html
<label for="email">Email</label>
<input id="email" name="email" type="email" />
```

### Скрипты

Обычный `script` блокирует парсинг HTML.  
`defer` загружает скрипт параллельно и выполняет после парсинга HTML.  
`async` загружает параллельно и выполняет сразу после загрузки.

Для приложений чаще используют `defer` или сборщик сам вставляет оптимальный вариант.

### Meta

Важные meta-теги:

- `charset`
- `viewport`
- `title`
- `description`
- Open Graph теги

```html
<meta name="viewport" content="width=device-width, initial-scale=1" />
```

---

## 10. CSS

[↑ к оглавлению](#оглавление)

CSS отвечает за визуальное представление. На собеседовании важно понимать каскад, специфичность, layout-модели, адаптивность и причины визуальных багов.

### Каскад и специфичность

При конфликте правил учитываются:

1. важность: `!important`
2. origin
3. специфичность
4. порядок объявления

Специфичность условно:

- inline style
- id
- class/attribute/pseudo-class
- tag/pseudo-element

### Box model

Размер элемента складывается из:

- content
- padding
- border
- margin

Обычно используют:

```css
* {
  box-sizing: border-box;
}
```

Так `width` включает content, padding и border.

### Display

- `block` - занимает всю строку
- `inline` - идет в строке, не принимает width/height как block
- `inline-block` - inline-поток плюс размеры
- `flex` - одномерный layout
- `grid` - двумерный layout
- `none` - элемент не участвует в layout

### Position

- `static` - обычное поведение
- `relative` - сдвиг относительно себя, создает контекст для absolute-потомков
- `absolute` - позиционирование относительно ближайшего positioned ancestor
- `fixed` - относительно viewport
- `sticky` - гибрид relative/fixed

### Flexbox

Главные понятия:

- main axis
- cross axis
- `justify-content`
- `align-items`
- `align-content`
- `flex-direction`
- `flex-wrap`
- `gap`
- `flex-grow`
- `flex-shrink`
- `flex-basis`

Flex удобен для строк, колонок, выравнивания и распределения пространства по одной оси.

### Grid

Grid удобен для двумерных сеток.

```css
.grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}
```

Важные темы:

- `fr`
- `minmax`
- `auto-fit`
- `auto-fill`
- named areas

### Адаптивность

Инструменты:

- media queries
- fluid layout
- flexible units
- responsive images
- container queries

Единицы:

- `px` - фиксированные пиксели
- `%` - процент от родителя
- `em` - относительно font-size текущего элемента
- `rem` - относительно root font-size
- `vh`, `vw` - от viewport
- `fr` - доля свободного пространства в grid

### Z-index и stacking context

`z-index` работает только в рамках stacking context. Новый stacking context создают, например:

- positioned element с `z-index`
- `opacity < 1`
- `transform`
- `filter`
- `isolation: isolate`

Многие баги с перекрытием возникают не из-за маленького `z-index`, а из-за разных stacking context.

---

## 11. TypeScript

[↑ к оглавлению](#оглавление)

TypeScript добавляет статическую типизацию поверх JavaScript. Он не меняет runtime-поведение JS, а помогает находить ошибки до запуска.

### Базовая типизация

```ts
const name: string = "Ann";
const age: number = 25;
const isActive: boolean = true;
```

Обычно TypeScript сам выводит тип, поэтому явная аннотация нужна не всегда.

### `type` vs `interface`

`interface` удобно использовать для описания формы объекта и расширения.

```ts
interface User {
  id: string;
  name: string;
}
```

`type` универсальнее: union, intersection, mapped types, aliases.

```ts
type Status = "idle" | "loading" | "success" | "error";
```

Для props компонентов можно использовать и `type`, и `interface`. Важно быть консистентным в проекте.

### Union и narrowing

```ts
type Result = string | null;

function print(value: Result) {
  if (value !== null) {
    value.toUpperCase();
  }
}
```

TypeScript сужает тип внутри проверок.

### Generics

Generics позволяют описывать связь между входом и выходом.

```ts
function identity<T>(value: T): T {
  return value;
}
```

Пример с API:

```ts
async function request<T>(url: string): Promise<T> {
  const res = await fetch(url);
  return res.json();
}
```

### Utility types

- `Partial<T>` - все поля optional
- `Required<T>` - все поля required
- `Pick<T, K>` - выбрать поля
- `Omit<T, K>` - исключить поля
- `Record<K, T>` - объект с ключами K и значениями T
- `ReturnType<T>` - тип возвращаемого значения функции
- `Parameters<T>` - тип параметров функции
- `Readonly<T>` - readonly-поля
- `NonNullable<T>` - убрать `null` и `undefined`

### `any`, `unknown`, `never`, `void`

`any` отключает проверки и должен использоваться редко.

`unknown` безопаснее `any`: перед использованием нужно сузить тип.

```ts
function handle(value: unknown) {
  if (typeof value === "string") {
    value.toUpperCase();
  }
}
```

`never` означает невозможное значение, часто используется для exhaustive checks.

```ts
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${value}`);
}
```

`void` означает, что функция не возвращает значимое значение.

### Discriminated unions

Полезны для UI-состояний.

```ts
type State =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: User[] }
  | { status: "error"; error: string };
```

Так TypeScript понимает, какие поля доступны при конкретном `status`.

---

## 12. React: база

[↑ к оглавлению](#оглавление)

React - библиотека для построения UI на основе компонентов и состояния. UI описывается декларативно: разработчик описывает, каким должен быть интерфейс при текущих данных, а React обновляет DOM.

### JSX

JSX - синтаксис, похожий на HTML, но это JavaScript-выражения.

```tsx
function Button() {
  return <button type="button">Save</button>;
}
```

В JSX:

- `className` вместо `class`
- `htmlFor` вместо `for`
- события в camelCase: `onClick`
- выражения внутри `{}`

### Компоненты

Компонент - функция, возвращающая React elements.

```tsx
function UserCard({ name }: { name: string }) {
  return <article>{name}</article>;
}
```

Компонент должен быть чистым относительно render: не делать сетевые запросы, не менять внешние переменные и не вызывать side effects прямо в теле рендера.

### Props

Props - входные данные компонента. Они должны рассматриваться как readonly.

```tsx
function Title({ text }: { text: string }) {
  return <h1>{text}</h1>;
}
```

### State

State - данные, изменение которых вызывает rerender.

```tsx
const [count, setCount] = useState(0);
```

State нельзя мутировать напрямую.

```tsx
setItems((items) => [...items, newItem]);
```

### Conditional rendering

```tsx
{isLoading && <Spinner />}
{error ? <ErrorMessage /> : <Content />}
```

Осторожно:

```tsx
{count && <Badge />}
```

Если `count` равен `0`, React отрендерит `0`.

### Lists and keys

`key` помогает React сопоставлять элементы между рендерами.

```tsx
items.map((item) => <Item key={item.id} item={item} />);
```

Индекс массива как key плох, если список может сортироваться, фильтроваться или изменяться.

### Controlled и uncontrolled components

Controlled input:

```tsx
const [value, setValue] = useState("");

<input value={value} onChange={(event) => setValue(event.target.value)} />;
```

Uncontrolled input хранит значение в DOM, доступ обычно через ref.

### Reconciliation

React сравнивает новое дерево элементов со старым и минимально обновляет DOM. Важны:

- тип компонента
- position в дереве
- `key`

Изменение `key` заставляет React размонтировать старый компонент и создать новый.

---

## 13. React Hooks

[↑ к оглавлению](#оглавление)

Hooks позволяют использовать state, effects, refs, context и другие возможности React в функциональных компонентах.

### Правила хуков

Хуки вызываются:

- только на верхнем уровне компонента или custom hook
- не внутри условий, циклов, вложенных функций
- только в React function components или custom hooks

React связывает состояние хуков с порядком их вызова.

### `useState`

```tsx
const [value, setValue] = useState("");
```

Если новое значение зависит от предыдущего, используют functional update:

```tsx
setCount((count) => count + 1);
```

### `useEffect`

`useEffect` используется для side effects:

- запросы
- подписки
- timers
- синхронизация с внешними системами

```tsx
useEffect(() => {
  const id = setInterval(tick, 1000);

  return () => clearInterval(id);
}, []);
```

Cleanup вызывается перед следующим запуском effect и при unmount.

### Dependency array

```tsx
useEffect(() => {
  loadUser(userId);
}, [userId]);
```

В dependencies должны быть значения из внешней области, используемые внутри effect. Иначе возможны stale closures.

### `useRef`

`useRef` хранит mutable-значение между рендерами и не вызывает rerender при изменении.

```tsx
const inputRef = useRef<HTMLInputElement | null>(null);
```

Использования:

- доступ к DOM
- хранение timer id
- хранение предыдущего значения
- mutable cache

### `useMemo`

Мемоизирует результат вычисления.

```tsx
const filtered = useMemo(
  () => items.filter((item) => item.active),
  [items]
);
```

Нужен, когда вычисление дорогое или важна стабильная ссылка.

### `useCallback`

Мемоизирует функцию.

```tsx
const handleClick = useCallback(() => {
  onSelect(id);
}, [id, onSelect]);
```

Сам по себе не ускоряет приложение. Полезен, если функция передается в memoized child или используется как dependency.

### `useReducer`

Подходит для сложной логики состояния.

```tsx
function reducer(state, action) {
  switch (action.type) {
    case "increment":
      return { count: state.count + 1 };
    default:
      return state;
  }
}
```

### Custom hooks

Custom hook - функция, начинающаяся с `use`, которая переиспользует логику хуков.

```tsx
function useBoolean(initial = false) {
  const [value, setValue] = useState(initial);

  return {
    value,
    setTrue: () => setValue(true),
    setFalse: () => setValue(false),
    toggle: () => setValue((value) => !value),
  };
}
```

---

## 14. React: продвинутые темы

[↑ к оглавлению](#оглавление)

Продвинутые темы React обычно проверяют через вопросы о лишних ререндерах, структуре компонентов, производительности и архитектуре.

### Ререндер

Компонент ререндерится, когда:

- изменился его state
- ререндернулся родитель
- изменилось значение context, которое он читает

Ререндер не всегда означает реальное изменение DOM. React сначала пересчитывает дерево элементов, потом применяет изменения к DOM при необходимости.

### `React.memo`

`React.memo` пропускает ререндер компонента, если props поверхностно равны.

```tsx
const UserCard = memo(function UserCard({ user }) {
  return <article>{user.name}</article>;
});
```

Если prop - новый объект или новая функция на каждом рендере, memo не поможет без стабилизации ссылки.

### Lazy loading и code splitting

```tsx
const SettingsPage = lazy(() => import("./SettingsPage"));
```

`Suspense` показывает fallback, пока lazy-компонент загружается.

```tsx
<Suspense fallback={<Spinner />}>
  <SettingsPage />
</Suspense>
```

### Portals

Portal позволяет рендерить часть UI в другой DOM-узел.

Используется для:

- modal
- tooltip
- dropdown
- toast

### Error Boundaries

Error boundary ловит ошибки в render/lifecycle дочерних компонентов. Не ловит ошибки в async callbacks и event handlers.

В классическом React error boundary пишется class component. В фреймворках вроде Next.js часто есть файловые error boundaries.

### Context performance

Если значение context меняется, все потребители этого context могут ререндериться.

Проблемы:

- один большой context на все приложение
- value создается как новый объект каждый render
- часто меняющиеся данные лежат вместе с редко меняющимися

Решения:

- разделять contexts
- мемоизировать value
- не класть весь глобальный state в context
- использовать state manager или selector-based подход

### Patterns

Часто встречаются:

- composition
- compound components
- render props
- higher-order components
- controlled/uncontrolled pattern
- provider pattern
- container/presenter split

Главный критерий: паттерн должен упрощать код, а не добавлять слой ради слоя.

---

## 15. React + TypeScript

[↑ к оглавлению](#оглавление)

Основная задача TypeScript в React - типизировать props, state, events, refs, custom hooks и API-данные так, чтобы компонентные контракты были явными.

### Props

```tsx
type ButtonProps = {
  label: string;
  disabled?: boolean;
  onClick: () => void;
};

function Button({ label, disabled, onClick }: ButtonProps) {
  return (
    <button disabled={disabled} onClick={onClick}>
      {label}
    </button>
  );
}
```

### Children

```tsx
type LayoutProps = {
  children: React.ReactNode;
};
```

`ReactNode` подходит для всего, что React может отрендерить: строка, число, элемент, массив, `null`, `undefined`, boolean.

### Events

```tsx
function Form() {
  const handleSubmit = (event: React.FormEvent<HTMLFormElement>) => {
    event.preventDefault();
  };

  const handleChange = (event: React.ChangeEvent<HTMLInputElement>) => {
    console.log(event.target.value);
  };
}
```

Частые типы:

- `React.MouseEvent<HTMLButtonElement>`
- `React.ChangeEvent<HTMLInputElement>`
- `React.FormEvent<HTMLFormElement>`
- `React.KeyboardEvent<HTMLInputElement>`

### `useState`

Если начальное значение достаточно информативно, тип выводится сам.

```tsx
const [count, setCount] = useState(0);
```

Если начальное значение `null`, тип лучше указать.

```tsx
const [user, setUser] = useState<User | null>(null);
```

### `useRef`

```tsx
const inputRef = useRef<HTMLInputElement | null>(null);
```

Для timer id тип зависит от окружения. В универсальном коде можно использовать:

```tsx
const timerRef = useRef<ReturnType<typeof setTimeout> | null>(null);
```

### Generic components

```tsx
type SelectProps<T> = {
  items: T[];
  getLabel: (item: T) => string;
  onSelect: (item: T) => void;
};
```

Generics полезны для таблиц, селектов, списков и reusable UI.

---

## 16. State Management

[↑ к оглавлению](#оглавление)

State management - это не только Redux. Важно понимать, где должно жить состояние и какого оно типа.

### Виды состояния

Local state:

- открыта ли модалка
- значение input
- выбранная вкладка

Shared client state:

- тема
- авторизация на клиенте
- настройки интерфейса

Server state:

- данные из API
- кеш
- loading/error
- invalidation
- refetch

URL state:

- query params
- filters
- pagination
- selected tab, если состояние должно шариться ссылкой

### Derived state

Если значение можно вычислить из props/state, его обычно не надо хранить отдельно.

Плохо:

```tsx
const [fullName, setFullName] = useState(`${firstName} ${lastName}`);
```

Лучше:

```tsx
const fullName = `${firstName} ${lastName}`;
```

### Context

Context подходит для данных, которые нужны многим компонентам:

- theme
- locale
- auth user
- feature flags

Context не является полноценной заменой state manager для часто меняющихся больших данных.

### Redux Toolkit

Redux полезен, когда:

- много сложной клиентской логики
- важны предсказуемые transitions
- нужен devtools/debugging
- состояние разделяется между многими частями приложения

Redux Toolkit уменьшает boilerplate через `createSlice`, `configureStore`, `createAsyncThunk`.

### Zustand

Zustand легче Redux, использует store с hooks и selectors. Часто подходит для client state без тяжелой инфраструктуры.

### TanStack Query / React Query

Это инструмент для server state:

- кеширование
- refetch
- invalidation
- retries
- pagination
- optimistic updates
- синхронизация с сервером

Если данные пришли с backend, часто лучше React Query, а не Redux.

---

## 17. Работа с API

[↑ к оглавлению](#оглавление)

Frontend часто работает с backend через HTTP. Нужно понимать не только `fetch`, но и статусы, заголовки, авторизацию, CORS и состояния интерфейса.

### HTTP methods

- `GET` - получить данные
- `POST` - создать ресурс или выполнить действие
- `PUT` - полностью заменить ресурс
- `PATCH` - частично обновить ресурс
- `DELETE` - удалить ресурс

### Status codes

- `2xx` - успех
- `3xx` - редирект
- `4xx` - ошибка клиента
- `5xx` - ошибка сервера

Частые:

- `200 OK`
- `201 Created`
- `204 No Content`
- `400 Bad Request`
- `401 Unauthorized`
- `403 Forbidden`
- `404 Not Found`
- `409 Conflict`
- `422 Unprocessable Entity`
- `500 Internal Server Error`

### REST

REST обычно строит API вокруг ресурсов.

```text
GET /users
GET /users/:id
POST /users
PATCH /users/:id
DELETE /users/:id
```

### Loading/error/success

Для любого запроса UI должен учитывать:

- начальное состояние
- загрузку
- успешные данные
- пустое состояние
- ошибку
- retry

Типовая модель:

```ts
type RequestState<T> =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "success"; data: T }
  | { status: "error"; error: string };
```

### CORS

CORS - политика браузера, ограничивающая запросы между разными origin.  
Это браузерная защита. Сервер должен разрешить origin через headers.

Важно: CORS нельзя "починить" на frontend, если сервер не отдает нужные заголовки.

### Auth

Варианты:

- token в memory
- token в localStorage
- HttpOnly cookies

HttpOnly cookie защищает токен от чтения через JS, но требует защиты от CSRF.  
localStorage доступен JS, поэтому уязвим при XSS.

---

## 18. Next.js

[↑ к оглавлению](#оглавление)

Next.js - React-фреймворк, который добавляет маршрутизацию, server rendering, static generation, API routes/route handlers, оптимизацию изображений, metadata, кеширование и production-ready build.

### App Router

App Router использует папку `app`.

Ключевые файлы:

- `page.tsx` - страница
- `layout.tsx` - layout
- `loading.tsx` - loading UI
- `error.tsx` - error boundary
- `not-found.tsx` - 404
- `route.ts` - route handler

### Server Components

В App Router компоненты по умолчанию server components.

Server component:

- выполняется на сервере
- может напрямую обращаться к базе или backend-only коду
- не может использовать `useState`, `useEffect`, browser APIs
- не отправляет свой JS-код клиенту как interactive component

### Client Components

Client component помечается директивой:

```tsx
"use client";
```

Он нужен, если используются:

- `useState`
- `useEffect`
- event handlers
- browser APIs
- interactive UI

### SSR, SSG, ISR, CSR

SSR: HTML генерируется на сервере на каждый запрос или динамически.  
SSG: HTML генерируется заранее на build time.  
ISR: статическая страница переобновляется через revalidation.  
CSR: страница рендерится в браузере после загрузки JS.

### Hydration

Hydration - процесс, когда браузер получает HTML от сервера, загружает JS и React привязывает обработчики событий, делая UI интерактивным.

Hydration mismatch возникает, когда HTML на сервере отличается от первого клиентского рендера.

Причины:

- использование `Date.now()` в render
- случайные значения
- различия localStorage/server
- условный рендер по `window`

### Routing

Dynamic route:

```text
app/users/[id]/page.tsx
```

Route groups:

```text
app/(marketing)/page.tsx
app/(dashboard)/dashboard/page.tsx
```

Route groups не добавляют сегмент в URL.

### Route handlers

```ts
export async function GET() {
  return Response.json({ ok: true });
}
```

Используются для API-like endpoints внутри Next.js.

### Metadata

```ts
export const metadata = {
  title: "Users",
  description: "Users page",
};
```

Нужно для SEO и социальных превью.

### Кеширование

Next.js имеет собственную модель кеширования `fetch`, страниц и данных. Важно понимать:

- статический vs динамический rendering
- `cache: "no-store"`
- `next: { revalidate: 60 }`
- revalidation
- server-side cache может отличаться от browser cache

---

## 19. Почему Next.js используется без Webpack/Vite напрямую

[↑ к оглавлению](#оглавление)

Next.js уже включает build-систему. Разработчик обычно не выбирает и не настраивает Webpack/Vite напрямую, потому что Next.js сам управляет сборкой, dev server, SSR, code splitting, routing и оптимизациями.

### Что делает обычный сборщик

Webpack/Vite обычно отвечают за:

- обработку imports
- bundling
- transpilation
- CSS processing
- assets
- dev server
- HMR
- production build

### Что добавляет Next.js

Next.js делает больше:

- файловый routing
- server rendering
- static generation
- React Server Components
- route handlers
- metadata
- image optimization
- font optimization
- middleware
- streaming
- кеширование
- deployment conventions

### Что внутри

Исторически Next.js использовал Webpack.  
Также Next.js использует SWC для быстрой компиляции и минификации.  
В новых версиях активно развивается Turbopack, особенно для dev-сценариев.

Главная мысль для собеседования: **Next.js не "без сборщика"; он скрывает сборщик внутри фреймворка и управляет им сам**.

### Vite vs Next.js

Vite чаще выбирают для:

- SPA
- React-приложений без SSR
- админок
- виджетов
- библиотек или playground

Next.js чаще выбирают для:

- сайтов с SEO
- SSR/SSG
- fullstack React-приложений
- проектов на Vercel
- сложного routing
- server/client component архитектуры

---

## 20. Сборщики и инструменты

[↑ к оглавлению](#оглавление)

Сборщик превращает исходный код проекта в файлы, которые можно эффективно отдать браузеру.

### Bundling

Bundling - объединение модулей и зависимостей в один или несколько bundle-файлов.

Цели:

- разрешить imports
- убрать лишний код
- оптимизировать загрузку
- подготовить код под браузеры

### Transpilation

Transpilation - преобразование синтаксиса из одной версии/диалекта в другую:

- TypeScript в JavaScript
- JSX в JavaScript
- современный JS в более совместимый JS

### Webpack

Ключевые понятия:

- `entry` - точка входа
- `output` - куда писать результат
- `loaders` - обработка файлов
- `plugins` - расширение сборки
- `mode` - development/production
- `devServer`
- `code splitting`
- `tree shaking`

Webpack гибкий, но конфигурация может быть сложной.

### Vite

Vite в dev использует native ES Modules. Это ускоряет старт, потому что не нужно сразу собирать весь проект.

Production build обычно идет через Rollup.

Преимущества:

- быстрый dev server
- быстрый HMR
- простая конфигурация
- хорошая DX

### Rollup

Rollup часто используют для библиотек. Он хорошо работает с ESM и tree shaking.

### esbuild

esbuild написан на Go и очень быстрый. Используется для transpilation, bundling и minification. Иногда применяется внутри других инструментов.

### SWC

SWC написан на Rust. Используется в Next.js для компиляции и минификации. Быстрее классического Babel в типичных сценариях.

### Babel

Babel преобразует JS/JSX-синтаксис через plugins и presets.

Важно: Babel не делает type checking TypeScript. Он может стереть типы, но проверку типов делает `tsc`.

### Tree shaking

Tree shaking удаляет неиспользуемый код. Лучше работает с ES Modules, потому что они статически анализируемы.

### Code splitting

Code splitting разбивает приложение на chunks, чтобы не грузить весь JS сразу.

Примеры:

- lazy routes
- dynamic imports
- vendor chunks

---

## 21. Node.js

[↑ к оглавлению](#оглавление)

Node.js - runtime для выполнения JavaScript вне браузера. Он построен на V8 и предоставляет API для файловой системы, процессов, сети, потоков и серверной разработки.

### Node.js vs Browser

В браузере есть:

- DOM
- `window`
- `document`
- browser events
- Web APIs

В Node.js есть:

- `process`
- `fs`
- `path`
- `http`
- `Buffer`
- streams
- доступ к файловой системе

В Node.js нет DOM по умолчанию.

### Зачем Node.js frontend-разработчику

Node нужен для:

- dev server
- сборщиков
- npm scripts
- линтеров
- тестов
- SSR
- API routes
- CLI-инструментов
- backend-for-frontend

### Модули

CommonJS:

```js
const fs = require("fs");
module.exports = value;
```

ES Modules:

```js
import fs from "node:fs";
export default value;
```

В Node.js режим модулей зависит от расширения файла и поля `"type"` в `package.json`.

### Event loop в Node.js

Node.js тоже использует event loop, но имеет свои фазы: timers, pending callbacks, poll, check, close callbacks. Для frontend-собеседований обычно достаточно понимать, что I/O асинхронный, а тяжелые CPU-операции блокируют event loop.

### `process`

```js
process.env.NODE_ENV;
process.argv;
process.cwd();
```

Environment variables часто используются для конфигурации.

### `fs` и `path`

```js
import { readFile } from "node:fs/promises";
import path from "node:path";
```

`path.join` и `path.resolve` помогают строить пути к файлам кроссплатформенно.

---

## 22. npm и пакетные менеджеры

[↑ к оглавлению](#оглавление)

Пакетный менеджер устанавливает зависимости, запускает scripts и фиксирует версии через lock-файл.

### `package.json`

Содержит:

- имя пакета
- версию
- scripts
- dependencies
- devDependencies
- peerDependencies
- настройки инструментов

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "test": "vitest"
  }
}
```

### dependencies vs devDependencies

`dependencies` нужны приложению в runtime.  
`devDependencies` нужны для разработки, сборки и тестов.

Примеры dev-зависимостей:

- TypeScript
- ESLint
- Vitest
- build tools

### Lock-файлы

- `package-lock.json` для npm
- `yarn.lock` для Yarn
- `pnpm-lock.yaml` для pnpm

Lock-файл фиксирует конкретные версии зависимостей и делает установку воспроизводимой.

### Semver

Формат:

```text
major.minor.patch
```

Пример:

```text
2.4.1
```

Правила:

- patch - багфиксы
- minor - новая совместимая функциональность
- major - breaking changes

Диапазоны:

- `^1.2.3` - можно обновлять minor/patch до `<2.0.0`
- `~1.2.3` - можно обновлять patch до `<1.3.0`
- `1.2.3` - строго эта версия

### Peer dependencies

`peerDependencies` говорят: пакет ожидает, что зависимость будет установлена в проекте-потребителе.

Пример: библиотека React-компонентов указывает React как peer dependency, чтобы не принести вторую копию React.

---

## 23. Архитектура frontend-приложений

[↑ к оглавлению](#оглавление)

Архитектура нужна, чтобы проект оставался понятным при росте. Хорошая структура отвечает на вопрос: где лежит компонент, где запросы, где типы, где бизнес-логика.

### Типовые слои

- `app` - инициализация приложения, провайдеры, роутинг
- `pages` или routes - страницы
- `features` - пользовательские сценарии
- `entities` - бизнес-сущности
- `shared` - переиспользуемые компоненты, utils, config

Это похоже на Feature-Sliced Design, но не обязательно применять его догматично.

### API layer

Лучше не размазывать `fetch` по компонентам.

```ts
async function getUser(id: string): Promise<User> {
  const res = await fetch(`/api/users/${id}`);

  if (!res.ok) {
    throw new Error("Failed to load user");
  }

  return res.json();
}
```

Плюсы:

- единая обработка ошибок
- проще менять transport
- проще тестировать
- компоненты не знают деталей API

### UI и бизнес-логика

Компонент должен по возможности:

- получать данные через props/hooks
- отвечать за отображение
- не содержать тяжелую бизнес-логику

Логику удобно выносить в:

- custom hooks
- services
- pure functions
- state machines
- reducers

### Constants и utils

Не стоит делать огромную папку `utils`, куда складывается все подряд. Лучше группировать по смыслу:

- `date`
- `format`
- `validation`
- `api`
- `money`
- `permissions`

---

## 24. Формы

[↑ к оглавлению](#оглавление)

Формы сложнее, чем выглядят: значения, валидация, touched/dirty, submit, async errors, disabled state, accessibility.

### Controlled forms

React хранит значение в state.

```tsx
const [email, setEmail] = useState("");

<input
  value={email}
  onChange={(event) => setEmail(event.target.value)}
/>;
```

Плюсы:

- полный контроль
- легко делать conditional UI
- удобно валидировать на лету

Минусы:

- много state
- возможны лишние ререндеры в больших формах

### Uncontrolled forms

Значение хранится в DOM.

```tsx
const formData = new FormData(event.currentTarget);
const email = formData.get("email");
```

Подходит для простых форм и server actions.

### Валидация

Виды:

- required
- format
- min/max length
- business rules
- async validation
- server validation

Инструменты:

- React Hook Form
- Zod
- Yup

### Состояния поля

- value
- error
- touched
- dirty
- disabled
- validating

### Submit

При submit важно:

- предотвратить двойную отправку
- показать loading
- обработать server errors
- сохранить введенные данные при ошибке
- показать успех или перейти дальше

---

## 25. Роутинг

[↑ к оглавлению](#оглавление)

Роутинг связывает URL с экраном приложения. В SPA за него часто отвечает React Router, в Next.js - файловая маршрутизация.

### React Router

Темы:

- `BrowserRouter`
- `Routes`
- `Route`
- nested routes
- dynamic params
- query params
- redirects
- protected routes
- layouts
- loaders/actions в data routers

Dynamic route:

```tsx
<Route path="/users/:id" element={<UserPage />} />
```

Получение params:

```tsx
const { id } = useParams();
```

### Query params

Query params подходят для состояния, которое должно жить в URL:

- фильтры
- поиск
- сортировка
- страница пагинации
- selected tab

### Protected routes

Protected route проверяет доступ пользователя. Важно разделять:

- UI-защиту на клиенте
- настоящую защиту данных на сервере

Frontend-redirect не является security boundary.

---

## 26. Производительность

[↑ к оглавлению](#оглавление)

Производительность frontend - это загрузка, интерактивность, стабильность layout, размер JS, рендеринг и сеть.

### Core Web Vitals

LCP - скорость отображения главного контента.  
INP - отзывчивость интерфейса на действия пользователя.  
CLS - визуальная стабильность, отсутствие неожиданных сдвигов.

### Bundle size

Проблемы большого bundle:

- дольше скачать
- дольше распарсить
- дольше выполнить
- хуже TTI/INP

Оптимизации:

- code splitting
- lazy loading
- tree shaking
- удалить тяжелые зависимости
- импортировать только нужные части

### React performance

Причины лишних ререндеров:

- state слишком высоко
- context value меняется часто
- новые объекты/функции в props
- тяжелые вычисления в render
- большие списки без virtualization

Инструменты:

- React Profiler
- `memo`
- `useMemo`
- `useCallback`
- list virtualization

### Сеть

Оптимизации:

- кеширование
- prefetch
- preload critical assets
- debounce запросов
- pagination
- infinite scroll
- уменьшение payload
- gzip/brotli

### Изображения

Важно:

- правильный размер
- lazy loading
- современные форматы
- `srcset`
- width/height для предотвращения CLS
- CDN/image optimization

---

## 27. Безопасность во frontend

[↑ к оглавлению](#оглавление)

Frontend не является доверенной средой. Пользователь может изменить JS, localStorage, запросы и HTML. Настоящая защита данных должна быть на сервере.

### XSS

XSS - внедрение вредоносного JS на страницу.

Источники:

- пользовательский HTML
- небезопасный `dangerouslySetInnerHTML`
- markdown без sanitization
- небезопасные ссылки

React экранирует текст по умолчанию:

```tsx
<div>{userInput}</div>
```

Но `dangerouslySetInnerHTML` опасен, если HTML не очищен.

### CSRF

CSRF - атака, при которой браузер жертвы отправляет запрос с ее cookies на чужой сайт.

Защита:

- `SameSite` cookies
- CSRF tokens
- проверка origin/referer
- custom headers для API

### CORS

CORS не защищает сервер от запросов вообще. Он ограничивает чтение ответов браузером. Серверные клиенты и curl не ограничены CORS.

### Хранение токенов

localStorage:

- удобно
- доступно JS
- уязвимо при XSS

HttpOnly cookie:

- недоступно JS
- лучше против XSS-кражи токена
- требует защиты от CSRF

### CSP

Content Security Policy ограничивает, какие скрипты, стили и ресурсы можно загружать.

---

## 28. Тестирование

[↑ к оглавлению](#оглавление)

Тесты нужны для проверки поведения и защиты от регрессий. Хорошие frontend-тесты проверяют то, что важно пользователю или бизнес-логике.

### Unit tests

Проверяют маленькие чистые функции:

- formatters
- validators
- reducers
- utils

Инструменты:

- Jest
- Vitest

### Component tests

React Testing Library проверяет компонент через пользовательское поведение, а не внутреннюю реализацию.

```tsx
render(<Button onClick={handleClick}>Save</Button>);
await user.click(screen.getByRole("button", { name: /save/i }));
expect(handleClick).toHaveBeenCalled();
```

Предпочтительно искать элементы по accessibility queries:

- `getByRole`
- `getByLabelText`
- `getByText`

### E2E tests

E2E проверяют полный сценарий в браузере.

Инструменты:

- Playwright
- Cypress

Проверяют:

- login
- checkout
- form submission
- routing
- critical flows

### Mocking

Мокать можно:

- API
- timers
- modules
- browser APIs

Но избыток моков делает тесты оторванными от реального поведения.

---

## 29. Git

[↑ к оглавлению](#оглавление)

Git - система контроля версий. На собеседовании обычно проверяют базовые операции и понимание branch-based workflow.

### Основные команды

- `git status`
- `git add`
- `git commit`
- `git branch`
- `git checkout`
- `git switch`
- `git merge`
- `git rebase`
- `git pull`
- `git fetch`
- `git push`
- `git log`
- `git diff`

### Merge vs Rebase

`merge` создает merge commit и сохраняет историю ветвления.  
`rebase` переносит коммиты поверх другой базы и делает историю линейной.

Нельзя бездумно rebase-ить публичную ветку, если с ней работают другие люди.

### Reset vs Revert

`reset` двигает указатель ветки и может переписать историю.  
`revert` создает новый коммит, отменяющий изменения старого.

Для публичной истории безопаснее `revert`.

### Conflicts

Конфликт возникает, когда Git не может автоматически совместить изменения.

Процесс:

1. открыть конфликтующие файлы
2. выбрать правильное содержимое
3. удалить conflict markers
4. `git add`
5. продолжить merge/rebase

---

## 30. Browser Rendering

[↑ к оглавлению](#оглавление)

Браузер превращает HTML, CSS и JS в пиксели на экране. Понимание rendering pipeline помогает объяснять performance issues.

### Основные этапы

1. HTML parsing -> DOM
2. CSS parsing -> CSSOM
3. DOM + CSSOM -> render tree
4. layout
5. paint
6. composite

### Reflow/layout

Layout пересчитывает размеры и позиции элементов. Он дорогой, особенно на больших страницах.

Может вызываться изменениями:

- width/height
- margin/padding
- font-size
- DOM insert/remove
- чтение layout-свойств после записи

### Paint

Paint рисует пиксели: цвета, текст, тени, border.

### Composite

Composite объединяет слои. Свойства вроде `transform` и `opacity` часто можно анимировать дешевле, потому что они не требуют layout.

### Хорошие свойства для анимации

- `transform`
- `opacity`

Плохие для частой анимации:

- `width`
- `height`
- `top`
- `left`
- `margin`

### requestAnimationFrame

`requestAnimationFrame` планирует выполнение перед следующим repaint. Подходит для JS-анимаций.

---

## 31. Accessibility

[↑ к оглавлению](#оглавление)

Accessibility - доступность интерфейса для пользователей с разными способами взаимодействия: клавиатура, screen reader, zoom, high contrast, reduced motion.

### Семантика

Правильный HTML часто уже дает доступность:

- `button` для действий
- `a` для ссылок
- `label` для input
- заголовки в правильном порядке
- списки как `ul/ol`

### Keyboard navigation

Все интерактивные элементы должны быть доступны с клавиатуры.

Важно:

- видимый focus
- логичный tab order
- `Enter`/`Space` для кнопок
- Escape для закрытия modal/dropdown

### ARIA

ARIA дополняет семантику, но не заменяет HTML.

Правило: сначала использовать нативный элемент, потом ARIA, если нативной семантики недостаточно.

Примеры:

- `aria-label`
- `aria-labelledby`
- `aria-describedby`
- `aria-expanded`
- `aria-controls`
- `role="dialog"`

### Modal accessibility

Модалка должна:

- фокусироваться при открытии
- удерживать focus внутри
- закрываться по Escape
- возвращать focus на trigger после закрытия
- иметь accessible name

### Контраст и reduced motion

Текст должен иметь достаточный контраст.  
Для анимаций стоит учитывать:

```css
@media (prefers-reduced-motion: reduce) {
  * {
    animation-duration: 0.01ms;
    transition-duration: 0.01ms;
  }
}
```

---

## 32. SEO

[↑ к оглавлению](#оглавление)

SEO важно для публичных страниц, лендингов, медиа, e-commerce и контентных сайтов. Для закрытых админок оно обычно не критично.

### Базовые элементы

- уникальный `title`
- `meta description`
- один логичный `h1`
- правильная иерархия заголовков
- semantic HTML
- readable URLs
- canonical URL
- sitemap
- robots.txt

### Open Graph

Open Graph теги управляют превью в соцсетях и мессенджерах.

```html
<meta property="og:title" content="Page title" />
<meta property="og:description" content="Page description" />
<meta property="og:image" content="https://example.com/image.png" />
```

### SSR/SSG

Поисковым роботам проще индексировать страницы, где контент есть в HTML сразу. Поэтому SSR/SSG часто полезны для SEO.

CSR тоже может индексироваться, но зависит от робота, скорости, JS и качества реализации.

### Next.js Metadata API

В Next.js metadata можно описывать на уровне страницы/layout.

```ts
export const metadata = {
  title: "Product",
  description: "Product page",
};
```

---

## 33. Алгоритмические темы для frontend

[↑ к оглавлению](#оглавление)

Frontend-собеседования редко требуют тяжелых алгоритмов уровня олимпиад, но часто дают задачи на массивы, строки, объекты, асинхронность и реализацию стандартных утилит.

### Строки

Уметь:

- развернуть строку
- посчитать символы
- проверить палиндром
- найти подстроку
- нормализовать строку
- сгруппировать слова

### Массивы

Уметь:

- удалить дубли
- сгруппировать объекты
- отсортировать
- найти максимум/минимум
- сделать flatten
- сделать chunk
- сделать difference/intersection

### Объекты

Уметь:

- сделать shallow clone
- сделать deep clone с ограничениями
- сравнить объекты
- получить значение по path
- преобразовать entries в объект
- инвертировать словарь

### Асинхронность

Уметь:

- реализовать `delay`
- ограничить параллельность запросов
- написать retry
- реализовать debounce/throttle
- понять порядок `setTimeout` и Promise

### Рекурсия и деревья

Для frontend полезно:

- обход DOM-like дерева
- поиск node по id
- flatten tree
- построение дерева из плоского списка
- breadcrumbs из дерева

---

## 34. Практические задачи

[↑ к оглавлению](#оглавление)

Эти задачи часто встречаются в live coding или take-home.

### Debounce

Debounce откладывает вызов до тех пор, пока события не перестанут приходить.

```js
function debounce(fn, delay) {
  let timerId;

  return function (...args) {
    clearTimeout(timerId);
    timerId = setTimeout(() => {
      fn.apply(this, args);
    }, delay);
  };
}
```

Используется для поиска, resize, autosave.

### Throttle

Throttle ограничивает частоту вызова.

```js
function throttle(fn, delay) {
  let lastCall = 0;

  return function (...args) {
    const now = Date.now();

    if (now - lastCall >= delay) {
      lastCall = now;
      fn.apply(this, args);
    }
  };
}
```

Используется для scroll, mousemove, resize.

### Group by

```js
function groupBy(items, getKey) {
  return items.reduce((acc, item) => {
    const key = getKey(item);
    acc[key] ??= [];
    acc[key].push(item);
    return acc;
  }, {});
}
```

### Flatten array

```js
function flatten(items) {
  return items.reduce((acc, item) => {
    return acc.concat(Array.isArray(item) ? flatten(item) : item);
  }, []);
}
```

### Promise.all

```js
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let completed = 0;

    if (promises.length === 0) {
      resolve([]);
      return;
    }

    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then((value) => {
          results[index] = value;
          completed += 1;

          if (completed === promises.length) {
            resolve(results);
          }
        })
        .catch(reject);
    });
  });
}
```

### React-задачи

Частые:

- tabs
- modal
- dropdown
- autocomplete
- pagination
- infinite scroll
- todo list
- table with sorting/filtering
- form with validation
- search with debounce
- data fetching with loading/error

---

## 35. Вопросы уровня Middle

[↑ к оглавлению](#оглавление)

Middle-разработчика обычно проверяют не только на знание API, но и на способность объяснять trade-offs.

### JavaScript

Нужно уметь объяснить:

- почему `typeof null === "object"`
- чем `let` отличается от `var`
- что такое closure
- как работает `this`
- что такое prototype chain
- чем microtask отличается от macrotask
- почему `0.1 + 0.2 !== 0.3`
- почему объекты сравниваются по ссылке

### React

Нужно уметь объяснить:

- что вызывает rerender
- зачем нужны keys
- почему нельзя мутировать state
- когда нужен `useEffect`
- почему dependency array важен
- что такое stale closure
- когда нужен `useMemo`
- когда нужен `useCallback`
- почему context может быть проблемой производительности
- чем controlled input отличается от uncontrolled

### TypeScript

Нужно уметь объяснить:

- `type` vs `interface`
- `any` vs `unknown`
- union vs intersection
- generics
- utility types
- discriminated unions
- type narrowing
- как типизировать React events

### Next.js

Нужно уметь объяснить:

- SSR vs SSG vs ISR vs CSR
- server component vs client component
- зачем `"use client"`
- что такое hydration
- почему может быть hydration mismatch
- что делает `next/image`
- как работает routing
- где можно делать backend-only операции

### Build tools

Нужно уметь объяснить:

- что такое bundling
- что такое transpilation
- зачем Babel
- зачем TypeScript compiler
- почему Vite быстрый
- чем Webpack отличается от Vite
- что такое tree shaking
- что такое code splitting
- почему Next.js не требует ручной настройки Vite/Webpack

---

## 36. Порядок повторения

[↑ к оглавлению](#оглавление)

Оптимальный порядок подготовки - от языка к фреймворку, потом к инфраструктуре и практическим задачам.

### Этап 1. JavaScript

Повторить:

- типы
- приведение типов
- функции
- области видимости
- closure
- `this`
- объекты
- массивы
- строки
- числа
- async/event loop

Без этого React и TypeScript будут восприниматься как набор магии.

### Этап 2. TypeScript

Повторить:

- базовые типы
- union/intersection
- narrowing
- generics
- utility types
- React typing
- API response typing

### Этап 3. React

Повторить:

- JSX
- props/state
- rendering
- hooks
- forms
- effects
- memoization
- context
- performance

### Этап 4. Next.js

Повторить:

- routing
- layouts/pages
- server/client components
- SSR/SSG/ISR/CSR
- hydration
- route handlers
- metadata
- caching basics

### Этап 5. Инфраструктура

Повторить:

- Node.js
- npm
- package.json
- Webpack
- Vite
- Babel
- SWC
- bundling/transpilation

### Этап 6. Практика

Решать:

- задачи на массивы/объекты/строки
- debounce/throttle
- Promise-задачи
- React-компоненты
- формы
- запросы
- оптимизацию ререндеров

### Финальный чеклист

Перед собеседованием нужно уверенно отвечать:

- как работает event loop
- что такое closure
- как работает React render
- чем state отличается от props
- зачем keys
- как типизировать props/events
- чем SSR отличается от CSR
- почему Next.js не настраивают через Vite напрямую
- как работает npm install
- что делает сборщик
- как найти и исправить лишний rerender

