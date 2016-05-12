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

Все, кто интересовался модулями JavaScript знает, что импортирование и эспортирование возможно только на верхнем уровне модуля (файла с кодом), и при неправильном использовании, возвращает одну из ошибок:

```javascript
Exception: SyntaxError: import declarations may only appear at top level of a module
Exception: SyntaxError: export declarations may only appear at top level of a module
```

В CommonJS, которая используется в node.js, импортирование через `require` возможна в любом месте файла - это является одних из существенных отличий эти модульных систем.

Проблема, которая расстривается в этой статье и береться из этого отличия.

## Анализирование

Для проверки работоспособности веб-сервера используется великолепная утилита от Apache - **[ab](https://httpd.apache.org/docs/2.4/programs/ab.html)**. Если вы еще с ней не знакомы, то настоятельно рекомендую.

### 1. Пропускная способность

В большинстве задач для которых используется node.js - это проксирующий или основной веб-сервер, поэтому относительно высокая нагрузка явление частое. Пропуская способность вашего веб-сервера должны быть максимальная.

Код веб-сервера одинаков за исключением обработчиков (контроллеров). Полный пример кода можете найти [тут](будет_ссылка).

#### Импортирование непостредственно в обработчик запроса

**Код:**

```javascript
const app = require('ifnode')();
const RequireTestingController = app.Controller({
    root: '/',
    map: {
        'GET /not_imported': 'notImportedAction'
    }
});

RequireTestingController.notImportedAction = function(request, response, next) {
    const data = {
        message: 'test internal and external require'
    };

    const _defaults = require('lodash/object/defaults');
    const _assign = require('lodash/object/assign');
    const _clone = require('lodash/lang/clone');

    response.ok({
        _defaults: _defaults(data, {
            lodash: 'defaults'
        }),
        _assign: _assign(data, {
            lodash: 'assign'
        }),
        _clone: _clone(data)
    });
};
```

**Результат:**

```
$ ab -n 15000 -c 30 -q "http://localhost:8080/not_imported"

Server Hostname:        localhost
Server Port:            8080

Document Path:          /not_imported
Document Length:        233 bytes

Concurrency Level:      30
Time taken for tests:   4.006 seconds
Complete requests:      15000
Failed requests:        0
Total transferred:      6195000 bytes
HTML transferred:       3495000 bytes
Requests per second:    3744.32 [#/sec] (mean)
Time per request:       8.012 [ms] (mean)
Time per request:       0.267 [ms] (mean, across all concurrent requests)
Transfer rate:          1510.16 [Kbytes/sec] received

Percentage of the requests served within a certain time (ms)
  50%      6
  66%      7
  75%      8
  80%      8
  90%     10
  95%     15
  98%     17
  99%     20
 100%    289 (longest request)
```

#### Импортирование вначале файла

**Код:**

```javascript
const app = require('ifnode')();

const _defaults = require('lodash/object/defaults');
const _assign = require('lodash/object/assign');
const _clone = require('lodash/lang/clone');

const RequireTestingController = app.Controller({
    root: '/',
    map: {
        'GET /already_imported': 'alreadyImportedAction'
    }
});

RequireTestingController.alreadyImportedAction = function(request, response, next) {
    const data = {
        message: 'test internal and external require'
    };

    response.ok({
        _defaults: _defaults(data, {
            lodash: 'defaults'
        }),
        _assign: _assign(data, {
            lodash: 'assign'
        }),
        _clone: _clone(data)
    });
};
```

Результат:

```
$ ab -n 15000 -c 30 -q "http://localhost:8080/already_imported"

Server Hostname:        localhost
Server Port:            8080

Document Path:          /already_imported
Document Length:        233 bytes

Concurrency Level:      30
Time taken for tests:   3.241 seconds
Complete requests:      15000
Failed requests:        0
Total transferred:      6195000 bytes
HTML transferred:       3495000 bytes
Requests per second:    4628.64 [#/sec] (mean)
Time per request:       6.481 [ms] (mean)
Time per request:       0.216 [ms] (mean, across all concurrent requests)
Transfer rate:          1866.83 [Kbytes/sec] received

Percentage of the requests served within a certain time (ms)
  50%      5
  66%      6
  75%      6
  80%      7
  90%      8
  95%     14
  98%     17
  99%     20
 100%     38 (longest request)
```

#### Выводы
