# @nuka9510/simple-cookie - Wiki

- simple cookie util for web front-end

---

## Install

```shell
npm i @nuka9510/simple-cookie
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/simple-cookie/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/simple-cookie@latest/dist/js/index.min.js"> </script>
```

```html
<script src="https://cdn.jsdelivr.net/npm/@nuka9510/simple-cookie@<specific-version>/dist/js/index.min.js"> </script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/simple-cookie": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-cookie/dist/esm/index.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/simple-cookie": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-cookie@latest/dist/esm/index.mjs" }
  }
</script>
```

```html
<script type="importmap">
  {
    "imports": { "@nuka9510/simple-cookie": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-cookie@<specific-version>/dist/esm/index.mjs" }
  }
</script>
```

---

## Usage

- js

```js
const cookie = new simpleCookie.Cookie("key", "value");

simpleCookie.Cookie.setCookie(cookie);
```

- mjs

```js
import { Cookie } from "@nuka9510/simple-cookie";

const cookie = new Cookie("key", "value");

Cookie.setCookie(cookie);
```

- cjs

```js
const simpleCookie = require('@nuka9510/simple-cookie'),
cookie = new simpleCookie.Cookie("key", "value");

simpleCookie.Cookie.setCookie(cookie);
```

---

## [Types](https://github.com/nuka9510/simple-cookie/wiki/Types)
* `@nuka9510/simple-cookie`에서 사용되는 `type`들의 정의

---

## [Classes](https://github.com/nuka9510/simple-cookie/wiki/Classes)

> ### [Cookie](https://github.com/nuka9510/simple-cookie/wiki/Classes#cookie)
> * `cookie`관리를 위해 사용할 객체
>> #### [Constructor](https://github.com/nuka9510/simple-cookie/wiki/Classes#constructor)
>> #### [Instance properties](https://github.com/nuka9510/simple-cookie/wiki/Classes#instance-properties)
>> #### [Instance methods](https://github.com/nuka9510/simple-cookie/wiki/Classes#instance-methods)
>> #### [Static methods](https://github.com/nuka9510/simple-cookie/wiki/Classes#static-methods)

---

## Example

```
┌── js
│  └── index.mjs
└── view
   └── index.html
```

* js/index.mjs

```js
import { Util } from "@nuka9510/js-util";
import { Cookie } from "@nuka9510/simple-cookie";

class Index {
  constructor() {
    this.onSetCookieClick = this.onSetCookieClick.bind(this);
    this.onPopCookieClick = this.onPopCookieClick.bind(this);

    this.init();
  }

  init() {
    document.querySelectorAll('[data-action="set-cookie-click"]')
            .forEach((...arg) => { arg[0].addEventListener('click', this.onSetCookieClick); });
    document.querySelectorAll('[data-action="pop-cookie-click"]')
            .forEach((...arg) => { arg[0].addEventListener('click', this.onPopCookieClick); });
  }

  onSetCookieClick(ev) {
    const name = document.querySelector('[data-name="name"]'),
    value = document.querySelector('[data-name="value"]'),
    expires = document.querySelector('[data-name="expires"]');

    if (
      !Util.empty(name.value) &&
      !Util.empty(value.value)
    ) {
      const cookie = new Cookie(name.value, value.value),
      result = document.querySelector('[data-name="result"]');

      if (!Util.empty(expires.value)) { cookie.setExpires(new Date(expires.value)); }

      Cookie.setCookie(cookie);

      result.innerHTML = document.cookie;
    } else { alert(`'name' 또는 'value'를 입력 해주세요.`); }
  }

  onPopCookieClick(ev) {
    const name = document.querySelector('[data-name="name"]');

    if (!Util.empty(name.value)) {
      const cookie = Cookie.getCookie(name.value),
      result = document.querySelector('[data-name="result"]');

      Cookie.popCookie(cookie);

      result.innerHTML = document.cookie;
    } else { alert(`'name'을 입력 해주세요.`); }
  }

}

new Index();
```

* view/index.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Document</title>
</head>
<body>
  <div style="display: flex; flex-direction: column;">
    <div data-name="result"></div>
    <input type="text" data-name="name" placeholder="name">
    <input type="text" data-name="value" placeholder="value">
    <input type="datetime-local" data-name="expires" placeholder="expires">
    <div style="display: flex;">
      <button type="button" data-action="set-cookie-click">set-cookie</button>
      <button type="button" data-action="pop-cookie-click">pop-cookie</button>
    </div>
  </div>
</body>
<script type="importmap">
  {
    "imports": {
      "@nuka9510/js-util": "https://cdn.jsdelivr.net/npm/@nuka9510/js-util/dist/esm/index.min.mjs",
      "@nuka9510/simple-cookie": "https://cdn.jsdelivr.net/npm/@nuka9510/simple-cookie/dist/esm/index.min.mjs"
    }
  }
</script>
<script type="module" src="../js/index.mjs"></script>
</html>
```