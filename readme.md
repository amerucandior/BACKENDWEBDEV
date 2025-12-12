```

```
# Learning Journal: Node.js Native Modules and JS Fundamentals

**Date:** December 12, 2025  
**Topic:** Backend development, Node.js FS module, and ES6 syntax

## Summary
- Practiced Node.js native file operations with `fs`.
- Debugged common callback and encoding pitfalls.
- Revisited template literals for string interpolation.
- Refreshed random integer generation with `Math.random` and `Math.floor`.

## Key Takeaways

### Node.js File System (`fs`)
- Import once per file: `const fs = require('node:fs');`
- Writing files: `fs.writeFile('message.txt', 'Hello', err => { if (err) throw err; });`
- Callback naming matters: the parameter name used in `(err) => { ... }` must match usages inside the function.
- Reading files returns a Buffer by default. Prefer the professional approach: pass an encoding to get a string.

```javascript
fs.readFile('message.txt', 'utf8', (err, data) => {
  if (err) throw err;
  console.log(data);
});
```

### Template Literals
- Single quotes create literal text; backticks enable interpolation.
- Correct pattern: ``console.log(`My name is ${name}.`);``

### Random Integer Logic
- `Math.random()` gives a float in [0, 1).
- `Math.floor()` rounds down to the nearest integer.
- Pattern for 1..n: `Math.floor(Math.random() * n) + 1;`

## Bugs Squashed
- ReferenceError from a typoed callback argument (`eer` vs `err`) — fixed by renaming the parameter.
- Raw Buffer output when reading files — fixed by passing `"utf8"` to `fs.readFile`.
- Literal string output (`My name is ${sillyName}`) — fixed by switching single quotes to backticks.
