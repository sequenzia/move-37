# TypeScript Modules Cheatsheet for Python Developers

A practical guide to TypeScript's module system, with Python comparisons to accelerate your learning.

## Core Concept: What is a Module?

In TypeScript, any file containing a top-level `import` or `export` is considered a **module**. Files without these are treated as global scripts.

| Python | TypeScript |
|--------|------------|
| Every `.py` file is a module automatically | Only files with `import`/`export` are modules |
| `__init__.py` makes a directory a package | No equivalent needed; use `index.ts` by convention |

---

## Variable Scopes

Understanding scope is essential for working with modules. TypeScript has several scope levels, and importantly, it has **block scope** which Python lacks.

### Scope Hierarchy Overview

| Scope | Description | Python Equivalent |
|-------|-------------|-------------------|
| Global | Available everywhere | Builtins, `import *` pollution |
| Module | Top-level in a module file | Module-level variables |
| Function | Declared with `var` inside a function | Function-level variables |
| Block | Declared with `let`/`const` inside `{}` | **No equivalent in Python** |
| Class | Class members | Instance/class attributes |

### 1. Global Scope

Variables accessible everywhere. In TypeScript, this happens when:
- A file has no `import`/`export` (treated as a script, not a module)
- You explicitly attach to `globalThis`

```typescript
// If this file has NO imports or exports, these are global
var globalVar = 'available everywhere';  // Dangerous!

// Explicit global (works in modules too)
globalThis.myGlobal = 'also global';
```

**Python equivalent:** Variables defined at module level that get imported with `from module import *`, or builtins.

### 2. Module Scope

Top-level declarations in a file that has `import` or `export`. Private to that file unless exported.

```typescript
// utils.ts
const moduleVar = 'only accessible in this file';
export const publicVar = 'importable by others';

function privateHelper() { }  // Cannot be imported
export function publicFunction() {
  privateHelper();  // But can be used internally
}
```

**Python comparison:** Module-level variables work similarly, but Python doesn't enforce privacy:

```python
# utils.py
_module_var = 'private by convention only'
public_var = 'importable'

# Other files CAN still do: from utils import _module_var
```

### 3. Function Scope

Variables declared with `var` are scoped to the entire function, regardless of blocks. This is similar to Python's behavior.

```typescript
function example() {
  if (true) {
    var functionScoped = 'hoisted to function level';
  }
  console.log(functionScoped);  // Works! var is function-scoped
}
```

**Python equivalent:**
```python
def example():
    if True:
        function_scoped = "accessible anywhere in function"
    print(function_scoped)  # Works in Python
```

### 4. Block Scope (Major Difference from Python!)

Variables declared with `let` or `const` are confined to the nearest `{}` block. **Python does not have block scope.**

```typescript
function example() {
  if (true) {
    let blockScoped = 'only in this if block';
    const alsoBlockScoped = 'same here';
  }
  console.log(blockScoped);  // Error: blockScoped is not defined
}

// Loop variables are also block-scoped with let
for (let i = 0; i < 10; i++) {
  // i exists here
}
console.log(i);  // Error: i is not defined

// Standalone blocks work too
{
  let x = 10;
}
console.log(x);  // Error: x is not defined
```

**Python comparison (important!):** Python does NOT have block scope:

```python
def example():
    if True:
        block_var = "python has no block scope"
    print(block_var)  # Works in Python!

for i in range(10):
    pass
print(i)  # Works! i is still 9
```

This is one of the biggest gotchas for Python developers. In TypeScript, using `let` and `const` gives you tighter control over variable lifetimes.

### 5. Class Scope

Class members have their own visibility modifiers.

```typescript
class Example {
  public name: string;           // Accessible anywhere
  private secret: string;        // Only within this class
  protected inherited: string;   // This class + subclasses
  readonly id: number;           // Can't be modified after construction
  
  constructor() {
    this.secret = 'hidden';
  }
  
  method() {
    console.log(this.secret);    // OK - same class
  }
}

const e = new Example();
e.name;      // OK
e.secret;    // Error: private
e.inherited; // Error: protected
```

**Python equivalent:**

```python
class Example:
    def __init__(self):
        self.name = "public"           # Public
        self._protected = "protected"  # Protected by convention (single underscore)
        self.__private = "private"     # Name-mangled (double underscore)

e = Example()
e.name        # Works
e._protected  # Works! Convention only, not enforced
e.__private   # AttributeError (but e._Example__private works)
```

**Key difference:** TypeScript enforces access modifiers at compile time. Python relies on conventions.

### Variable Declaration: `var` vs `let` vs `const`

| Keyword | Scope | Reassignable | Hoisted | Recommended |
|---------|-------|--------------|---------|-------------|
| `var` | Function | Yes | Yes (as `undefined`) | No |
| `let` | Block | Yes | No (temporal dead zone) | When reassigning |
| `const` | Block | No | No (temporal dead zone) | Default choice |

```typescript
function hoistingDemo() {
  console.log(a);  // undefined (hoisted but not initialized)
  console.log(b);  // Error: Cannot access 'b' before initialization
  
  var a = 1;
  let b = 2;
}
```

**Temporal Dead Zone (TDZ):** The period between entering a block and the `let`/`const` declaration where the variable cannot be accessed.

```typescript
{
  // TDZ for myVar starts here
  console.log(myVar);  // Error: Cannot access before initialization
  let myVar = 'hello'; // TDZ ends here
  console.log(myVar);  // OK: 'hello'
}
```

### Practical Advice: Always Use `const` and `let`

```typescript
// GOOD: Modern TypeScript
const API_URL = 'https://api.example.com';  // Won't change
let count = 0;                               // Will be reassigned

for (const item of items) {  // const works in for-of loops
  count++;
}

// AVOID: Legacy pattern
var oldStyle = 'function-scoped, hoisted, problematic';
```

**Why avoid `var`?**
- Hoisting causes confusing behavior
- Function scope is too broad, leading to accidental overwrites
- No temporal dead zone means silent bugs

### Scope Quick Reference

```typescript
// All scope levels in one example
globalThis.globalVar = 'global';

const moduleVar = 'module-scoped';
export const exportedVar = 'module-scoped but public';

function outer() {
  var functionVar = 'function-scoped';
  
  if (true) {
    let blockVar = 'block-scoped';
    const alsoBlock = 'block-scoped';
    var stillFunction = 'function-scoped despite being in block';
  }
  
  console.log(functionVar);    // OK
  console.log(stillFunction);  // OK (var ignores block)
  console.log(blockVar);       // Error
}

class MyClass {
  private classVar = 'class-scoped';
}
```

---

## Exports

### Named Exports

The most common pattern. Similar to Python's default behavior where everything defined in a module is accessible.

```typescript
// utils.ts
export const PI = 3.14159;
export function add(a: number, b: number): number {
  return a + b;
}
export class Calculator {
  // ...
}
```

**Python equivalent:**
```python
# utils.py
PI = 3.14159
def add(a: int, b: int) -> int:
    return a + b
class Calculator:
    ...
```

You can also export after declaration:

```typescript
// utils.ts
const PI = 3.14159;
function add(a: number, b: number): number {
  return a + b;
}

export { PI, add };
```

**Python equivalent:**
```python
# utils.py
PI = 3.14159
def add(a, b):
    return a + b

__all__ = ['PI', 'add']  # Similar intent, but not enforced the same way
```

### Renaming Exports

```typescript
// utils.ts
const internalName = 42;
export { internalName as publicName };
```

**Python equivalent:**
```python
# No direct equivalent, but you could do:
_internal_name = 42
public_name = _internal_name
__all__ = ['public_name']
```

### Default Exports

TypeScript allows one default export per module. This is a major difference from Python.

```typescript
// Calculator.ts
export default class Calculator {
  add(a: number, b: number): number {
    return a + b;
  }
}
```

```typescript
// config.ts
export default {
  apiUrl: 'https://api.example.com',
  timeout: 5000
};
```

**Python comparison:** Python has no direct equivalent. The closest pattern is a module with a single primary class/function that matches the filename.

### Mixing Default and Named Exports

```typescript
// math.ts
export const PI = 3.14159;
export const E = 2.71828;

export default function calculate(x: number): number {
  return x * PI;
}
```

---

## Imports

### Named Imports

```typescript
// app.ts
import { PI, add } from './utils';
console.log(add(PI, 1));
```

**Python equivalent:**
```python
# app.py
from utils import PI, add
print(add(PI, 1))
```

### Renaming Imports

```typescript
import { add as sum } from './utils';
```

**Python equivalent:**
```python
from utils import add as sum
```

### Default Imports

```typescript
import Calculator from './Calculator';
const calc = new Calculator();
```

**Key difference from Python:** The name you give the default import is arbitrary:

```typescript
// These all work and import the same thing:
import Calculator from './Calculator';
import Calc from './Calculator';
import MyCalc from './Calculator';
```

### Combined Default and Named Imports

```typescript
import calculate, { PI, E } from './math';
```

### Namespace Imports (Import Everything)

```typescript
import * as utils from './utils';
console.log(utils.PI);
console.log(utils.add(1, 2));
```

**Python equivalent:**
```python
import utils
print(utils.PI)
print(utils.add(1, 2))
```

### Side-Effect Imports

Import a module only for its side effects (runs the module code but imports nothing).

```typescript
import './polyfills';
import './styles.css';  // Common in bundled environments
```

**Python equivalent:**
```python
import polyfills  # Module runs on import, even if you don't use anything from it
```

---

## Re-Exports (Barrel Files)

A common pattern is creating an `index.ts` that re-exports from multiple files. This is similar to Python's `__init__.py`.

```typescript
// models/User.ts
export class User { /* ... */ }

// models/Product.ts  
export class Product { /* ... */ }

// models/index.ts (barrel file)
export { User } from './User';
export { Product } from './Product';

// Or re-export everything:
export * from './User';
export * from './Product';
```

**Usage:**
```typescript
// Now you can import from the directory
import { User, Product } from './models';
```

**Python equivalent:**
```python
# models/__init__.py
from .user import User
from .product import Product

# Usage:
from models import User, Product
```

### Re-Export with Rename

```typescript
export { User as UserModel } from './User';
```

### Re-Export Default as Named

```typescript
export { default as User } from './User';
```

---

## Type-Only Imports and Exports

TypeScript-specific feature for importing types that get erased at runtime.

```typescript
// types.ts
export interface User {
  id: number;
  name: string;
}
export type UserId = number;
```

```typescript
// app.ts
import type { User, UserId } from './types';

// Or inline:
import { type User, type UserId } from './types';
```

**Why use this?**
- Clearer intent (this is only for type checking)
- Can prevent circular dependency issues
- Enables better tree-shaking in bundlers

**Python comparison:** Similar to `TYPE_CHECKING` pattern:
```python
from typing import TYPE_CHECKING
if TYPE_CHECKING:
    from models import User  # Only imported for type hints
```

---

## Dynamic Imports

Load modules at runtime (returns a Promise).

```typescript
async function loadModule() {
  const utils = await import('./utils');
  console.log(utils.add(1, 2));
}

// With default export:
async function loadCalculator() {
  const { default: Calculator } = await import('./Calculator');
  const calc = new Calculator();
}
```

**Python equivalent:**
```python
import importlib

def load_module():
    utils = importlib.import_module('utils')
    print(utils.add(1, 2))
```

---

## Module Resolution

### Relative Imports

```typescript
import { foo } from './utils';       // Same directory
import { bar } from '../lib/bar';    // Parent directory
import { baz } from './models/baz';  // Subdirectory
```

**Key difference from Python:** Always use `./` for relative imports. Without it, TypeScript looks for a package.

### Package/Absolute Imports

```typescript
import express from 'express';              // node_modules
import { useState } from 'react';           // node_modules
import { Button } from '@company/ui-kit';   // Scoped package
```

### Path Aliases (tsconfig.json)

Configure shortcuts to avoid long relative paths:

```json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@models/*": ["src/models/*"]
    }
  }
}
```

```typescript
// Instead of:
import { User } from '../../../models/User';

// You can write:
import { User } from '@models/User';
```

**Python equivalent:** Similar to configuring `PYTHONPATH` or using `src` layout with editable installs.

---

## File Extensions

| Context | Extension Needed? |
|---------|-------------------|
| TypeScript source | Usually omit: `'./utils'` |
| With ESM (`"type": "module"`) | Required: `'./utils.js'` (yes, `.js` even for `.ts` files) |
| JSON imports | Required: `'./data.json'` |

---

## Common Patterns and Gotchas

### Gotcha 1: Default vs Named Export Confusion

```typescript
// WRONG: Trying to use named import syntax for default export
import { Calculator } from './Calculator';  // Error if Calculator is default export

// CORRECT:
import Calculator from './Calculator';
```

### Gotcha 2: Circular Dependencies

Both Python and TypeScript can have issues with circular imports. TypeScript handles them slightly better, but best to avoid.

```typescript
// user.ts
import { Order } from './order';  // order.ts imports from user.ts
export class User {
  orders: Order[];
}

// Fix: Use type-only imports or restructure
import type { Order } from './order';
```

### Gotcha 3: No `__name__ == '__main__'` Equivalent

TypeScript has no built-in way to detect if a file is the entry point. Common workarounds:

```typescript
// Check if running directly with ts-node or similar
if (require.main === module) {
  main();
}

// Or use a separate entry file
```

### Pattern: Exporting Types Alongside Runtime Code

```typescript
// api.ts
export interface ApiResponse<T> {
  data: T;
  status: number;
}

export async function fetchData<T>(url: string): Promise<ApiResponse<T>> {
  // ...
}
```

### Pattern: Constants File

```typescript
// constants.ts
export const API_URL = 'https://api.example.com';
export const MAX_RETRIES = 3;
export const TIMEOUT_MS = 5000;

// Usage
import { API_URL, MAX_RETRIES } from './constants';
```

---

## Quick Reference Table

| Task | TypeScript | Python |
|------|------------|--------|
| Export a function | `export function foo() {}` | Just define `def foo():` |
| Export after definition | `export { foo, bar };` | `__all__ = ['foo', 'bar']` |
| Default export | `export default class Foo {}` | No equivalent |
| Import specific items | `import { a, b } from './mod';` | `from mod import a, b` |
| Import all as namespace | `import * as mod from './mod';` | `import mod` |
| Import for side effects | `import './mod';` | `import mod` |
| Rename on import | `import { a as b } from './mod';` | `from mod import a as b` |
| Dynamic import | `await import('./mod')` | `importlib.import_module('mod')` |
| Type-only import | `import type { T } from './mod';` | `if TYPE_CHECKING:` |
| Block-scoped variable | `let x = 1;` or `const x = 1;` | No equivalent (use function scope) |
| Function-scoped variable | `var x = 1;` (avoid) | `x = 1` inside function |
| Private class member | `private x: number;` | `self.__x` (name mangling, not enforced) |
| Protected class member | `protected x: number;` | `self._x` (convention only) |
| Constant binding | `const x = 1;` | No equivalent (conventions only) |

---

## Summary

The biggest mental shifts from Python:

1. **Explicit exports required** - Nothing is public by default
2. **Default exports exist** - One special "main" export per module
3. **Block scope exists** - `let` and `const` are confined to `{}` blocks (Python has no block scope)
4. **Use `const` by default** - Avoid `var` entirely; it's legacy with confusing hoisting behavior
5. **Extensions usually omitted** - TypeScript resolves them automatically
6. **Type imports are separate** - Use `import type` for types
7. **Barrel files replace `__init__.py`** - Use `index.ts` to aggregate exports
8. **Access modifiers are enforced** - `private` and `protected` are compile-time enforced, unlike Python's conventions
