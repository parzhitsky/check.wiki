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

Now you can safely use it in your `index.js`, `main.js` or whatever `.js` file you've got:

```javascript
let check = require("checkjs");
```

### 2. Using `<script>` tag

_This feature will be available in the nearest future_

To include `check` as a global variable on your HTML page, <kbd>Ctrl</kbd>+<kbd>C</kbd> and <kbd>Ctrl</kbd>+<kbd>V</kbd> the root folder of `check` in your preferred folder.  
Now you just simply add the following `<script>` tag to the `<head>` of the document template:

```html
<script src="path/to/check/index.js"></script>
```

Voila! You can access the global `check` variable from all of your document!

[Node Package Manager]: https://npmjs.org/