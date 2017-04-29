To take benefits from using `check` you should first install it. There are several ways to do that.

### 1. Using [Node Package Manager]

To install `check` as module using `npm` you simply install it as a dependency of your project.  
Remember that the name of the package is different – `checkjs` – from the name of this repository:

```batch
md my-project
cd my-project
npm init
```

```batch
npm install checkjs --save
```

Now you can safely use it in your `index.js`, `main.js` or whatever `.js` files you've got:

```javascript
const check = require("checkjs");
```

### 2. Using `<script>` tag

_This feature will be available in the nearest future_

[Node Package Manager]: https://npmjs.org/