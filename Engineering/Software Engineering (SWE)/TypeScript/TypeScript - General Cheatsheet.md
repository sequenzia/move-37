# TypeScript for Python Developers

A comprehensive reference guide mapping Python mental models to TypeScript, focusing on the type system, idioms, and patterns that matter most.

---

## Core Philosophy Differences

| Aspect | Python | TypeScript |
|--------|--------|------------|
| Type checking | Runtime (duck typing) | Compile-time (structural typing) |
| Type annotations | Optional, via `typing` module | First-class language feature |
| Null handling | `None` is a value | `null` and `undefined` are distinct |
| Compilation | Interpreted directly | Transpiled to JavaScript |
| Module system | File-based with `__init__.py` | ES Modules or CommonJS |

TypeScript uses **structural typing** (like Python's duck typing, but checked at compile time). If it has the right shape, it fits.

---

## Type System Fundamentals

### Basic Types

```typescript
// Primitives
let name: string = "alice";
let age: number = 30;           // No int/float distinction
let active: boolean = true;
let big: bigint = 100n;         // Arbitrary precision integers

// Arrays (two equivalent syntaxes)
let nums: number[] = [1, 2, 3];
let strs: Array<string> = ["a", "b"];

// Tuples (fixed-length, typed positions)
let pair: [string, number] = ["age", 30];
let triple: [string, number, boolean] = ["active", 1, true];

// Objects (inline type annotation)
let user: { name: string; age: number } = { name: "alice", age: 30 };
```

**Python equivalent thinking:**
```python
# Python
name: str = "alice"
nums: list[int] = [1, 2, 3]
pair: tuple[str, int] = ("age", 30)
user: TypedDict  # closest equivalent for typed objects
```

### The `any`, `unknown`, and `never` Types

```typescript
// any: Escape hatch, disables type checking (avoid when possible)
let flexible: any = "hello";
flexible = 42;  // No error, but you lose all type safety

// unknown: Type-safe any (must narrow before use)
let input: unknown = getUserInput();
if (typeof input === "string") {
    console.log(input.toUpperCase());  // OK, narrowed to string
}

// never: Represents impossible values (exhaustiveness checking)
function fail(msg: string): never {
    throw new Error(msg);
}
```

**Mental model:** `unknown` is like accepting `object` in Python and using `isinstance()` before operating on it. `any` is like removing all type hints entirely.

---

## Type Aliases and Interfaces

### Type Aliases

```typescript
// Simple alias
type UserId = string;

// Object type
type User = {
    id: UserId;
    name: string;
    email: string;
};

// Union types (like Python's Union or | syntax)
type Result = Success | Failure;
type StringOrNumber = string | number;

// Intersection types (combines types)
type Employee = User & { department: string; salary: number };
```

### Interfaces

```typescript
interface User {
    id: string;
    name: string;
    email: string;
}

// Extension (like class inheritance for types)
interface Employee extends User {
    department: string;
    salary: number;
}

// Declaration merging (interfaces can be extended across files)
interface User {
    createdAt: Date;  // Adds to existing User interface
}
```

**When to use which:**
- Use `type` for unions, intersections, mapped types, and primitives
- Use `interface` for object shapes you expect to extend or implement
- In practice, they're largely interchangeable for object types

---

## Functions

### Basic Function Types

```typescript
// Named function with types
function greet(name: string): string {
    return `Hello, ${name}`;
}

// Arrow function (lambda equivalent)
const greet = (name: string): string => `Hello, ${name}`;

// Function type alias
type Greeter = (name: string) => string;

// Optional parameters (like Python default of None)
function greet(name: string, title?: string): string {
    return title ? `Hello, ${title} ${name}` : `Hello, ${name}`;
}

// Default parameters
function greet(name: string, title: string = "Mr."): string {
    return `Hello, ${title} ${name}`;
}

// Rest parameters (like *args)
function sum(...numbers: number[]): number {
    return numbers.reduce((a, b) => a + b, 0);
}
```

### Generic Functions

```typescript
// Generic function (like Python's TypeVar)
function identity<T>(value: T): T {
    return value;
}

// Usage (type inference usually handles this)
const num = identity(42);        // T inferred as number
const str = identity("hello");   // T inferred as string

// Multiple type parameters
function pair<T, U>(first: T, second: U): [T, U] {
    return [first, second];
}

// Constrained generics (like Python's bound TypeVar)
function getLength<T extends { length: number }>(item: T): number {
    return item.length;
}
```

**Python equivalent:**
```python
from typing import TypeVar
T = TypeVar('T')
def identity(value: T) -> T:
    return value
```

---

## Union Types and Type Narrowing

### Union Types

```typescript
type Result<T> = 
    | { success: true; data: T }
    | { success: false; error: string };

function processResult(result: Result<number>) {
    if (result.success) {
        // TypeScript knows result.data exists here
        console.log(result.data * 2);
    } else {
        // TypeScript knows result.error exists here
        console.log(result.error);
    }
}
```

### Discriminated Unions (Tagged Unions)

This is one of TypeScript's most powerful patterns, analogous to Python's match statement with dataclasses:

```typescript
type Shape =
    | { kind: "circle"; radius: number }
    | { kind: "rectangle"; width: number; height: number }
    | { kind: "triangle"; base: number; height: number };

function area(shape: Shape): number {
    switch (shape.kind) {
        case "circle":
            return Math.PI * shape.radius ** 2;
        case "rectangle":
            return shape.width * shape.height;
        case "triangle":
            return (shape.base * shape.height) / 2;
    }
}
```

**Python equivalent:**
```python
@dataclass
class Circle:
    radius: float

@dataclass  
class Rectangle:
    width: float
    height: float

Shape = Circle | Rectangle

def area(shape: Shape) -> float:
    match shape:
        case Circle(radius=r):
            return math.pi * r ** 2
        case Rectangle(width=w, height=h):
            return w * h
```

### Type Guards

```typescript
// typeof guard (for primitives)
function process(value: string | number) {
    if (typeof value === "string") {
        return value.toUpperCase();
    }
    return value * 2;
}

// instanceof guard (for classes)
function handle(error: Error | string) {
    if (error instanceof Error) {
        return error.message;
    }
    return error;
}

// Custom type guard (like Python's TypeGuard)
function isUser(obj: unknown): obj is User {
    return typeof obj === "object" 
        && obj !== null 
        && "id" in obj 
        && "name" in obj;
}

// Usage
function process(data: unknown) {
    if (isUser(data)) {
        console.log(data.name);  // TypeScript knows it's User
    }
}
```

---

## Classes

```typescript
class User {
    // Property declarations with visibility
    private id: string;
    public name: string;
    protected email: string;
    readonly createdAt: Date;  // Like Python's @property without setter

    // Parameter properties (shorthand for declare + assign)
    constructor(
        private id: string,
        public name: string,
        protected email: string
    ) {
        this.createdAt = new Date();
    }

    // Methods
    greet(): string {
        return `Hello, ${this.name}`;
    }

    // Getters and setters
    get displayName(): string {
        return this.name.toUpperCase();
    }

    set displayName(value: string) {
        this.name = value.toLowerCase();
    }

    // Static members
    static fromJSON(json: string): User {
        const data = JSON.parse(json);
        return new User(data.id, data.name, data.email);
    }
}

// Abstract classes
abstract class Animal {
    abstract speak(): string;
    
    move(): void {
        console.log("Moving...");
    }
}
```

**Key differences from Python:**
- Explicit visibility modifiers (`private`, `protected`, `public`)
- No `self` parameter needed
- Constructor is always named `constructor`
- Parameter properties reduce boilerplate

---

## Generics In Depth

### Generic Classes

```typescript
class Container<T> {
    private items: T[] = [];

    add(item: T): void {
        this.items.push(item);
    }

    get(index: number): T | undefined {
        return this.items[index];
    }
}

const strings = new Container<string>();
strings.add("hello");
```

### Generic Constraints

```typescript
// Constrain to types with specific properties
interface HasId {
    id: string;
}

function findById<T extends HasId>(items: T[], id: string): T | undefined {
    return items.find(item => item.id === id);
}

// Constrain using keyof
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
    return obj[key];
}

const user = { name: "alice", age: 30 };
const name = getProperty(user, "name");  // Type is string
const age = getProperty(user, "age");    // Type is number
```

### Generic Defaults

```typescript
interface ApiResponse<T = unknown> {
    data: T;
    status: number;
}

// Can omit type parameter
const response: ApiResponse = { data: {}, status: 200 };
```

---

## Utility Types

TypeScript provides built-in type transformations (like Python's typing utilities but more powerful):

```typescript
interface User {
    id: string;
    name: string;
    email: string;
    age: number;
}

// Partial<T>: All properties optional
type PartialUser = Partial<User>;
// { id?: string; name?: string; email?: string; age?: number }

// Required<T>: All properties required
type RequiredUser = Required<PartialUser>;

// Readonly<T>: All properties readonly
type ReadonlyUser = Readonly<User>;

// Pick<T, K>: Select specific properties
type UserPreview = Pick<User, "id" | "name">;
// { id: string; name: string }

// Omit<T, K>: Exclude specific properties
type UserWithoutEmail = Omit<User, "email">;
// { id: string; name: string; age: number }

// Record<K, T>: Object with keys K and values T
type UserRoles = Record<string, "admin" | "user" | "guest">;
// { [key: string]: "admin" | "user" | "guest" }

// ReturnType<T>: Extract function return type
type GreetReturn = ReturnType<typeof greet>;  // string

// Parameters<T>: Extract function parameters as tuple
type GreetParams = Parameters<typeof greet>;  // [string]

// NonNullable<T>: Remove null and undefined
type DefinitelyString = NonNullable<string | null | undefined>;  // string

// Awaited<T>: Unwrap Promise type
type ResolvedData = Awaited<Promise<User>>;  // User
```

---

## Mapped Types and Conditional Types

### Mapped Types

```typescript
// Create new types by transforming properties
type Optional<T> = {
    [K in keyof T]?: T[K];
};

type Nullable<T> = {
    [K in keyof T]: T[K] | null;
};

// With key remapping
type Getters<T> = {
    [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type UserGetters = Getters<User>;
// { getId: () => string; getName: () => string; ... }
```

### Conditional Types

```typescript
// T extends U ? X : Y
type IsString<T> = T extends string ? true : false;

type A = IsString<"hello">;  // true
type B = IsString<42>;       // false

// Extract and Exclude
type T1 = Extract<"a" | "b" | "c", "a" | "f">;  // "a"
type T2 = Exclude<"a" | "b" | "c", "a">;        // "b" | "c"

// Infer keyword (pattern matching for types)
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;

type A = UnwrapPromise<Promise<string>>;  // string
type B = UnwrapPromise<number>;           // number

// Extracting array element type
type ElementType<T> = T extends (infer E)[] ? E : never;
type A = ElementType<string[]>;  // string
```

---

## Null Handling

### Strict Null Checks

```typescript
// With strictNullChecks enabled (recommended)
let name: string = "alice";
name = null;      // Error!
name = undefined; // Error!

// Explicitly allow null
let name: string | null = "alice";
name = null;  // OK

// Optional chaining (like Python's proposed ?. or getattr with default)
const len = user?.address?.street?.length;

// Nullish coalescing (like Python's `or` but only for null/undefined)
const name = user.name ?? "Anonymous";

// Non-null assertion (use sparingly, tells compiler "trust me")
const name = user.name!;  // Assert that name is not null/undefined
```

**Key difference from Python:** In Python, `None` is a single concept. TypeScript has both `null` (explicit absence) and `undefined` (uninitialized or missing). In practice, prefer `undefined` for optional values and `null` when you need to explicitly represent "no value."

---

## Async/Await

```typescript
// Async function (returns Promise)
async function fetchUser(id: string): Promise<User> {
    const response = await fetch(`/api/users/${id}`);
    return response.json();
}

// Error handling
async function fetchUserSafe(id: string): Promise<User | null> {
    try {
        const response = await fetch(`/api/users/${id}`);
        if (!response.ok) return null;
        return response.json();
    } catch {
        return null;
    }
}

// Parallel execution (like asyncio.gather)
async function fetchAll(ids: string[]): Promise<User[]> {
    const promises = ids.map(id => fetchUser(id));
    return Promise.all(promises);
}

// Promise utilities
Promise.all([p1, p2]);        // All must succeed
Promise.allSettled([p1, p2]); // Get all results, success or failure
Promise.race([p1, p2]);       // First to complete
Promise.any([p1, p2]);        // First to succeed
```

---

## Modules and Imports

```typescript
// Named exports
export function greet(name: string): string {
    return `Hello, ${name}`;
}

export interface User {
    id: string;
    name: string;
}

// Default export
export default class UserService { }

// Named imports
import { greet, User } from "./utils";

// Default import
import UserService from "./user-service";

// Namespace import (like Python's import module)
import * as utils from "./utils";
utils.greet("alice");

// Type-only imports (erased at runtime, good for interfaces)
import type { User } from "./types";

// Re-exports
export { greet } from "./utils";
export * from "./types";
```

---

## Common Patterns

### Builder Pattern

```typescript
class RequestBuilder {
    private url: string = "";
    private method: string = "GET";
    private headers: Record<string, string> = {};

    setUrl(url: string): this {
        this.url = url;
        return this;
    }

    setMethod(method: string): this {
        this.method = method;
        return this;
    }

    addHeader(key: string, value: string): this {
        this.headers[key] = value;
        return this;
    }

    build(): Request {
        return new Request(this.url, {
            method: this.method,
            headers: this.headers,
        });
    }
}

// Fluent usage
const request = new RequestBuilder()
    .setUrl("/api/users")
    .setMethod("POST")
    .addHeader("Content-Type", "application/json")
    .build();
```

### Result Type Pattern

```typescript
type Result<T, E = Error> =
    | { ok: true; value: T }
    | { ok: false; error: E };

function ok<T>(value: T): Result<T, never> {
    return { ok: true, value };
}

function err<E>(error: E): Result<never, E> {
    return { ok: false, error };
}

async function fetchUser(id: string): Promise<Result<User, string>> {
    try {
        const response = await fetch(`/api/users/${id}`);
        if (!response.ok) {
            return err(`HTTP ${response.status}`);
        }
        return ok(await response.json());
    } catch (e) {
        return err("Network error");
    }
}

// Usage with narrowing
const result = await fetchUser("123");
if (result.ok) {
    console.log(result.value.name);
} else {
    console.error(result.error);
}
```

### Exhaustiveness Checking

```typescript
type Status = "pending" | "approved" | "rejected";

function handleStatus(status: Status): string {
    switch (status) {
        case "pending":
            return "Waiting...";
        case "approved":
            return "Approved!";
        case "rejected":
            return "Rejected.";
        default:
            // This ensures all cases are handled
            const _exhaustive: never = status;
            return _exhaustive;
    }
}
```

---

## tsconfig.json Essentials

```json
{
    "compilerOptions": {
        // Strict mode (highly recommended)
        "strict": true,
        
        // Target JavaScript version
        "target": "ES2022",
        
        // Module system
        "module": "NodeNext",
        "moduleResolution": "NodeNext",
        
        // Output directory
        "outDir": "./dist",
        
        // Source maps for debugging
        "sourceMap": true,
        
        // Allow JSON imports
        "resolveJsonModule": true,
        
        // Ensure consistent casing
        "forceConsistentCasingInFileNames": true,
        
        // Skip type checking node_modules
        "skipLibCheck": true,
        
        // Additional strict checks worth enabling
        "noUncheckedIndexedAccess": true,
        "noImplicitReturns": true,
        "noFallthroughCasesInSwitch": true
    },
    "include": ["src/**/*"],
    "exclude": ["node_modules", "dist"]
}
```

---

## Quick Reference: Python to TypeScript

| Python | TypeScript |
|--------|------------|
| `str` | `string` |
| `int`, `float` | `number` |
| `bool` | `boolean` |
| `list[T]` | `T[]` or `Array<T>` |
| `dict[K, V]` | `Record<K, V>` or `Map<K, V>` |
| `tuple[A, B]` | `[A, B]` |
| `set[T]` | `Set<T>` |
| `None` | `null` or `undefined` |
| `Any` | `any` (avoid) or `unknown` |
| `Union[A, B]` or `A \| B` | `A \| B` |
| `Optional[T]` | `T \| undefined` or `T?` |
| `Callable[[A], R]` | `(a: A) => R` |
| `TypeVar('T')` | `<T>` |
| `TypedDict` | `interface` or `type` |
| `@dataclass` | `interface` + object literal |
| `Protocol` | `interface` |
| `Literal['a', 'b']` | `'a' \| 'b'` |
| `isinstance(x, T)` | `typeof` / `instanceof` / type guards |
| `cast(T, x)` | `x as T` |
| `# type: ignore` | `// @ts-ignore` or `// @ts-expect-error` |
| `*args` | `...args: T[]` |
| `**kwargs` | Destructured object parameter |

---

## Tips for Python Developers

1. **Embrace structural typing.** If it has the right shape, it fits. You don't need explicit inheritance.

2. **Let TypeScript infer.** You rarely need to annotate local variables. Focus on function signatures and exports.

3. **Use `unknown` over `any`.** It's the type-safe equivalent that forces you to narrow before use.

4. **Discriminated unions are your friend.** They replace many uses of class hierarchies with simpler, more type-safe patterns.

5. **Enable strict mode from day one.** It catches so many bugs that you'll wonder how you lived without it.

6. **Objects are not dicts.** In TypeScript, object property access is typed. Use `Record<string, T>` or `Map` when you need dynamic keys.

7. **`null` vs `undefined`:** Convention is to use `undefined` for optional values. Reserve `null` for explicit "no value" semantics.

8. **Readonly is cheap.** Use `readonly` and `Readonly<T>` liberally to prevent accidental mutations.

9. **Type assertions are code smells.** If you're using `as` frequently, your types probably need refinement.

10. **The compiler is your pair programmer.** If it's complaining, it's usually right. Fight the urge to `any` your way out.
