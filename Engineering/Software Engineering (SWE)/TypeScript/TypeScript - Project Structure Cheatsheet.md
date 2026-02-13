# TypeScript for Python Developers: Project Structure Cheatsheet

A quick reference guide for Senior Python developers learning TypeScript.

---

## Core Concept Mapping

|Python|TypeScript|Purpose|
|---|---|---|
|`pyproject.toml`|`package.json`|Project metadata, dependencies, scripts|
|`pyrightconfig.json` / `mypy.ini`|`tsconfig.json`|Type checker configuration|
|`.venv/`|`node_modules/`|Installed dependencies|
|`pip`, `uv`, `poetry`|`npm`, `yarn`, `pnpm`|Package managers|
|`requirements.txt`|`package-lock.json`|Dependency lockfile|
|PyPI|npm registry|Package repository|
|`__init__.py`|`index.ts`|Module entry point|
|`if __name__ == "__main__"`|`package.json` scripts|Entry point execution|

---

## Project Structure Comparison

### Python Project (Modern)

```
my-python-project/
├── pyproject.toml          # Project config & dependencies
├── README.md
├── src/
│   └── my_package/
│       ├── __init__.py     # Package marker & exports
│       ├── main.py
│       ├── models.py
│       └── utils/
│           ├── __init__.py
│           └── helpers.py
├── tests/
│   ├── __init__.py
│   ├── test_main.py
│   └── conftest.py         # pytest fixtures
└── .venv/                  # Virtual environment
```

### TypeScript Project (Equivalent)

```
my-typescript-project/
├── package.json            # Project config & dependencies
├── tsconfig.json           # TypeScript compiler options
├── README.md
├── src/
│   ├── index.ts            # Package entry point & exports
│   ├── main.ts
│   ├── models.ts
│   └── utils/
│       ├── index.ts        # Re-exports from utils/
│       └── helpers.ts
├── tests/
│   ├── main.test.ts
│   └── setup.ts            # Test setup (like conftest.py)
├── dist/                   # Compiled JavaScript output
└── node_modules/           # Installed dependencies
```

---

## Configuration Files Deep Dive

### package.json (Python's pyproject.toml)

```json
{
  "name": "my-project",
  "version": "1.0.0",
  "description": "Project description",
  "main": "dist/index.js",        // Entry point for consumers
  "types": "dist/index.d.ts",     // Type definitions entry
  "scripts": {
    "build": "tsc",               // Like: python -m build
    "dev": "ts-node src/main.ts", // Like: python src/main.py
    "test": "jest",               // Like: pytest
    "lint": "eslint src/"         // Like: ruff check src/
  },
  "dependencies": {               // Like [project.dependencies]
    "express": "^4.18.0"
  },
  "devDependencies": {            // Like [project.optional-dependencies] dev
    "typescript": "^5.0.0",
    "@types/express": "^4.17.0",  // Type stubs (like types-* packages)
    "jest": "^29.0.0"
  }
}
```

### tsconfig.json (Python's pyrightconfig.json / mypy.ini)

```json
{
  "compilerOptions": {
    "target": "ES2022",           // JS version to compile to
    "module": "NodeNext",         // Module system
    "moduleResolution": "NodeNext",
    "strict": true,               // Like: strict = true in pyright
    "esModuleInterop": true,      // Import compatibility
    "outDir": "./dist",           // Build output directory
    "rootDir": "./src",           // Source directory
    "declaration": true,          // Generate .d.ts files (type stubs)
    "declarationMap": true,
    "sourceMap": true             // Debug mapping to TS source
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

---

## Module System Comparison

### Python Imports

```python
# Absolute import
from my_package.utils.helpers import format_string

# Relative import
from .utils.helpers import format_string
from ..models import User

# Import entire module
import my_package.utils.helpers as helpers

# Re-export in __init__.py
from .models import User, Product
from .utils import format_string

__all__ = ["User", "Product", "format_string"]
```

### TypeScript Imports

```typescript
// Absolute import (from node_modules or path alias)
import { formatString } from "my-package/utils/helpers";

// Relative import
import { formatString } from "./utils/helpers";
import { User } from "../models";

// Import entire module
import * as helpers from "./utils/helpers";

// Default import (no Python equivalent)
import express from "express";

// Re-export in index.ts
export { User, Product } from "./models";
export { formatString } from "./utils";

// Or re-export everything
export * from "./models";
```

### Path Aliases (Like Python's src layout)

```json
// tsconfig.json
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],           // import { x } from "@/utils"
      "@utils/*": ["src/utils/*"] // import { x } from "@utils/helpers"
    }
  }
}
```

---

## Type System Comparison

### Basic Types

|Python|TypeScript|
|---|---|
|`str`|`string`|
|`int`, `float`|`number`|
|`bool`|`boolean`|
|`None`|`null`, `undefined`, `void`|
|`list[str]`|`string[]` or `Array<string>`|
|`dict[str, int]`|`Record<string, number>` or `{ [key: string]: number }`|
|`tuple[str, int]`|`[string, number]`|
|`str \| None`|`string \| null`|
|`Any`|`any`|
|`object`|`object`|
|`Callable[[int], str]`|`(x: number) => string`|

### Type Definitions

```python
# Python
from typing import TypedDict, Protocol, Literal

class UserDict(TypedDict):
    name: str
    age: int

class Printable(Protocol):
    def print(self) -> None: ...

Status = Literal["active", "inactive"]
```

```typescript
// TypeScript
interface UserDict {
  name: string;
  age: number;
}

// Or using type
type UserType = {
  name: string;
  age: number;
};

interface Printable {
  print(): void;
}

type Status = "active" | "inactive";
```

### Generics

```python
# Python
from typing import TypeVar, Generic

T = TypeVar("T")

class Container(Generic[T]):
    def __init__(self, value: T) -> None:
        self.value = value
```

```typescript
// TypeScript
class Container<T> {
  constructor(public value: T) {}
}

// Generic functions
function identity<T>(value: T): T {
  return value;
}
```

---

## Common Patterns

### Classes

```python
# Python
from dataclasses import dataclass

@dataclass
class User:
    name: str
    age: int
    email: str | None = None

    def greet(self) -> str:
        return f"Hello, {self.name}"
```

```typescript
// TypeScript
class User {
  constructor(
    public name: string,
    public age: number,
    public email: string | null = null
  ) {}

  greet(): string {
    return `Hello, ${this.name}`;
  }
}

// Or use interfaces for data structures
interface User {
  name: string;
  age: number;
  email?: string;  // Optional property
}
```

### Async/Await

```python
# Python
import asyncio

async def fetch_data(url: str) -> dict:
    # async operation
    return {"data": "value"}

async def main():
    result = await fetch_data("https://api.example.com")
    print(result)

asyncio.run(main())
```

```typescript
// TypeScript
async function fetchData(url: string): Promise<Record<string, string>> {
  // async operation
  return { data: "value" };
}

async function main(): Promise<void> {
  const result = await fetchData("https://api.example.com");
  console.log(result);
}

main();
```

---

## Development Workflow

### Package Management Commands

|Task|Python (uv)|TypeScript (npm)|
|---|---|---|
|Initialize project|`uv init`|`npm init`|
|Install all deps|`uv sync`|`npm install`|
|Add dependency|`uv add requests`|`npm install axios`|
|Add dev dependency|`uv add --dev pytest`|`npm install -D jest`|
|Remove dependency|`uv remove requests`|`npm uninstall axios`|
|Run script|`uv run python main.py`|`npm run dev`|
|Update deps|`uv lock --upgrade`|`npm update`|

### Type Checking

```bash
# Python
pyright src/
mypy src/

# TypeScript (type checking happens during compilation)
tsc --noEmit        # Check without emitting JS
```

### Linting and Formatting

```bash
# Python
ruff check src/     # Linting
ruff format src/    # Formatting

# TypeScript
eslint src/         # Linting
prettier --write src/  # Formatting
```

---

## Key Differences to Remember

1. **Compilation Required**: TypeScript must be compiled to JavaScript before execution. Python runs directly.
    
2. **node_modules is Local**: Unlike Python's global site-packages (without venv), node_modules is always project-local.
    
3. **No Runtime Types**: TypeScript types are erased at runtime. Use runtime validation libraries (zod, io-ts) if needed.
    
4. **index.ts Convention**: The `index.ts` file in a directory allows importing from the directory path directly, similar to `__init__.py`.
    
5. **Declaration Files (.d.ts)**: Type definitions for JavaScript libraries. Similar to Python type stubs (.pyi files).
    
6. **CommonJS vs ESM**: Two module systems exist in JS/TS. Modern projects use ESM (`import/export`). Python only has one module system.
    
7. **Semicolons Optional**: TypeScript/JavaScript have automatic semicolon insertion. Style choice, but be consistent.
    
8. **Null vs Undefined**: TypeScript has both `null` (explicit absence) and `undefined` (uninitialized). Python only has `None`.
    

---

## Quick Reference: File Extensions

|Extension|Purpose|
|---|---|
|`.ts`|TypeScript source file|
|`.tsx`|TypeScript with JSX (React)|
|`.js`|JavaScript source file|
|`.jsx`|JavaScript with JSX|
|`.mjs`|ES Module JavaScript|
|`.cjs`|CommonJS JavaScript|
|`.d.ts`|Type declaration file (like .pyi)|
|`.json`|JSON config/data files|

---

## Recommended First Steps

1. Install Node.js (includes npm)
2. Install TypeScript globally: `npm install -g typescript`
3. Create a new project: `npm init -y`
4. Initialize TypeScript: `npx tsc --init`
5. Install ts-node for development: `npm install -D ts-node @types/node`
6. Run TypeScript directly: `npx ts-node src/main.ts`

---

## Further Reading

- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [TypeScript for Java/C# Programmers](https://www.typescriptlang.org/docs/handbook/typescript-in-5-minutes-oop.html)
- [Node.js ES Modules](https://nodejs.org/api/esm.html)
- [DefinitelyTyped](https://github.com/DefinitelyTyped/DefinitelyTyped) - Type definitions repository