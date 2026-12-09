# Node.js and npm

## Node.js

### 1. What is Node.js?

Node.js is a runtime that lets me run JavaScript outside a browser. For example, I can use it to build a web server or run a script from my terminal.

### 2. What is V8?

V8 is the JavaScript engine that Google Chrome also uses. Node.js uses it to turn JavaScript into machine code and run it quickly.

### 3. Non-blocking I/O

When Node.js starts reading a file asynchronously, it can handle other requests while it waits for the data. The event loop runs the callback when the data is ready. This lets one process handle thousands of requests without starting a separate thread for each one.

## Node.js and the browser

### 4. What can I use in each environment?

In a browser, I can use `document` to change the page and `window` to work with the browser window. In Node.js, I can use `node:fs` to read local files and `node:http` to start a web server.

### 5. New JavaScript features

I can choose the Node.js version on my server and use the features it supports. On a website, some visitors may still use older browsers that do not support those features.

## npm

### 6. Installing packages

`npm install` reads `package.json` and installs the project's packages in `node_modules/`. It also installs any other packages they need.

### 7. Dependencies and devDependencies

`dependencies` are packages the app needs to run, like Express. I can use `npm install express --save-prod` or leave out the flag because npm saves regular dependencies by default. For tools I only need during development, I use `--save-dev`, as in `npm install eslint --save-dev`, to add them to `devDependencies`.

### 8. Running an npm script

An npm script is a command saved in the `scripts` section of `package.json`. This example starts `app.js` and restarts it when I change the file.

```json
{
  "scripts": {
    "dev": "node --watch app.js"
  }
}
```

I run it from the project folder with this command.

```bash
npm run dev
```

### 9. Version ranges

`^1.4.2` allows versions from `1.4.2` up to, but excluding, `2.0.0`. The range `~1.4.2` starts at the same version and stops before `1.5.0`. For example, both allow `1.4.3`, but only the first allows `1.5.0`.

### 10. What to commit

`package-lock.json` records the exact versions of the packages npm installed, including their dependencies. I should commit it so other people can install the same versions. I should add `node_modules/` to `.gitignore` because npm can recreate that folder.

## CommonJS and ES modules

### 11. Exporting and importing the same function

Both examples share an `add` function between two files and print `5`.

**CommonJS**

```js
// math.cjs
function add(a, b) {
  return a + b
}

module.exports = { add }
```

```js
// app.cjs
const { add } = require('./math.cjs')
console.log(add(2, 3))
```

**ES modules (ESM)**

```js
// math.mjs
export function add(a, b) {
  return a + b
}
```

```js
// app.mjs
import { add } from './math.mjs'
console.log(add(2, 3))
```

### 12. How Node.js recognizes an ES module

I can save the file with the `.mjs` extension. I can also keep the `.js` extension and set `"type": "module"` in the nearest `package.json`.

### 13. Two differences between CommonJS and ESM

Modern browsers can run ES modules directly, while CommonJS usually needs a tool such as a bundler to run in a browser. ES modules also let me use `await` at the top level of a file, while CommonJS requires it to be inside an async function.

### 14. Which one would I use?

I would choose ES modules for a new project because they are the standard way to share JavaScript code. I can use the same module system in my browser code and on my Node.js server.
