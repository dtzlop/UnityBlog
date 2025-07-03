# TypeScript 10个重点语法知识总结

---

### 1. 类型注解（Type Annotation）

```typescript
let username: string = "Alice";

function greet(name: string): void {
  console.log("Hello, " + name);
}
```

---

### 2. 接口（Interface）

```typescript
interface Person {
  name: string;
  age: number;
  greet(): void;
}

const user: Person = {
  name: "Bob",
  age: 30,
  greet() {
    console.log("Hi, I'm " + this.name);
  }
};
```

---

### 3. 联合类型（Union Types）

```typescript
let value: string | number;

value = "hello";
value = 123;
```

---

### 4. 交叉类型（Intersection Types）

```typescript
interface A {
  a: string;
}
interface B {
  b: number;
}

type C = A & B;

const obj: C = {
  a: "foo",
  b: 42
};
```

---

### 5. 泛型（Generics）

```typescript
function identity<T>(arg: T): T {
  return arg;
}

let output = identity<string>("myString");
```

---

### 6. 类型别名（Type Aliases）

```typescript
type ID = string | number;

let userId: ID = 123;
userId = "abc123";
```

---

### 7. 枚举（Enum）

```typescript
enum Direction {
  Up,
  Down,
  Left,
  Right
}

let dir: Direction = Direction.Up;
```

---

### 8. 类型断言（Type Assertion）

```typescript
let someValue: any = "this is a string";

let strLength: number = (someValue as string).length;
```

---

### 9. 可选属性（Optional Properties）

```typescript
interface SquareConfig {
  color?: string;
  width?: number;
}

function createSquare(config: SquareConfig): {color: string; area: number} {
  let newSquare = {color: "white", area: 100};
  if (config.color) {
    newSquare.color = config.color;
  }
  if (config.width) {
    newSquare.area = config.width * config.width;
  }
  return newSquare;
}
```

---

### 10. 函数重载（Function Overloads）

```typescript
function pickCard(x: {suit: string; card: number}[]): number;
function pickCard(x: number): {suit: string; card: number};

function pickCard(x: any): any {
  if (typeof x === "object") {
    let pickedCard = Math.floor(Math.random() * x.length);
    return pickedCard;
  } else if (typeof x === "number") {
    let suits = ["hearts", "spades", "clubs", "diamonds"];
    return {suit: suits[Math.floor(x / 13)], card: x % 13};
  }
}
```

---
