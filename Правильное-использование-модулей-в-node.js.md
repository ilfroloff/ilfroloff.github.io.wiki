## Предислование
Не так давно проект, на которой я работаю в данный момент, начал использовать модульную систему ES6. Я не буду заострять внимание на этой новой возможности JavaScript, т.е статья совсем не об этом, но именно модули сподвигли меня к одной мысли, котроая вылилась в данную статью.

Как многие знают, ES6 Modules представляют собой импортирование/эспортирование скриптов крайне схожее по синтаксису с python и многими другими языками программирования. Пример:

```javascript
// Helper.js
export function includes(array, variable) {
    return array.indexOf(variable) !== -1;
}

// main.js
import {includes} from 'Helper';

assets(includes([1,2,3], 2), true);
```

Всем кто интересовался модулями JavaScript знает, что импортирование и эспортирование возможно только на верхнем уровне модуля, т.е код возвращает ошибку:

```javascript
Exception: SyntaxError: import/export declarations may only appear at top level of a module
```

