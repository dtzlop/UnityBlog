# TypeScript 游戏开发常用语法总结（含点击跳转目录）

---

## 目录

1. [类型注解（Type Annotation）](#1-类型注解类型-annotation)  
2. [接口（Interface）](#2-接口interface)  
3. [联合类型（Union Types）](#3-联合类型union-types)  
4. [枚举（Enum）](#4-枚举enum)  
5. [泛型（Generics）](#5-泛型generics)  
6. [类型别名（Type Aliases）](#6-类型别名type-aliases)  
7. [可选属性（Optional Properties）](#7-可选属性optional-properties)  
8. [交叉类型（Intersection Types）](#8-交叉类型intersection-types)  
9. [类型断言（Type Assertion）](#9-类型断言type-assertion)  
10. [函数重载（Function Overloads）](#10-函数重载function-overloads)  
11. [元组类型（Tuple Types）](#11-元组类型tuple-types)  
12. [类型守卫（Type Guards）](#12-类型守卫type-guards)  
13. [索引签名（Index Signatures）](#13-索引签名index-signatures)  
14. [抽象类（Abstract Classes）](#14-抽象类abstract-classes)  
15. [Promise 和异步（Promise & Async/Await）](#15-promise-和异步promise--asyncawait)  
16. [只读属性（Readonly）](#16-只读属性readonly)  
17. [装饰器（Decorators）](#17-装饰器decorators)  
18. [非空断言操作符（Non-null Assertion Operator）](#18-非空断言操作符non-null-assertion-operator)  
19. [映射类型（Mapped Types）](#19-映射类型mapped-types)  
20. [条件类型（Conditional Types）](#20-条件类型conditional-types)  

---

## 1. 类型注解（Type Annotation）

```typescript
let health: number = 100;
function damage(amount: number): void {
  health -= amount;
}
```

---

## 2. 接口（Interface）

```typescript
interface Vector2 {
  x: number;
  y: number;
}

function move(position: Vector2, delta: Vector2): Vector2 {
  return { x: position.x + delta.x, y: position.y + delta.y };
}
```

---

## 3. 联合类型（Union Types）

```typescript
type Input = "up" | "down" | "left" | "right";

function handleInput(key: Input) {
  // 根据输入处理
}
```

---

## 4. 枚举（Enum）

```typescript
enum GameState {
  Loading,
  Playing,
  Paused,
  GameOver
}

let state: GameState = GameState.Loading;
```

---

## 5. 泛型（Generics）

```typescript
class Pool<T> {
  private items: T[] = [];

  add(item: T) {
    this.items.push(item);
  }

  get(): T | undefined {
    return this.items.pop();
  }
}

const bulletPool = new Pool<Bullet>();
```

---

## 6. 类型别名（Type Aliases）

```typescript
type Position = { x: number; y: number };

function spawnEnemy(pos: Position) {
  // 生成敌人
}
```

---

## 7. 可选属性（Optional Properties）

```typescript
interface PlayerConfig {
  name: string;
  level?: number;  // 可选等级
}
```

---

## 8. 交叉类型（Intersection Types）

```typescript
interface Renderable {
  render(): void;
}

interface Updatable {
  update(deltaTime: number): void;
}

type Entity = Renderable & Updatable;
```

---

## 9. 类型断言（Type Assertion）

```typescript
let element = document.getElementById("gameCanvas") as HTMLCanvasElement;
```

---

## 10. 函数重载（Function Overloads）

```typescript
function createEntity(name: string): Entity;
function createEntity(name: string, id: number): Entity;

function createEntity(name: string, id?: number): Entity {
  // 实现
  return {} as Entity;
}
```

---

## 11. 元组类型（Tuple Types）

```typescript
type ColorRGBA = [number, number, number, number];

const red: ColorRGBA = [255, 0, 0, 1];
```

---

## 12. 类型守卫（Type Guards）

```typescript
function isPlayer(entity: Entity): entity is Player {
  return (entity as Player).score !== undefined;
}
```

---

## 13. 索引签名（Index Signatures）

```typescript
interface InputState {
  [key: string]: boolean;
}

const keysPressed: InputState = {
  "ArrowUp": false,
  "ArrowDown": true,
};
```

---

## 14. 抽象类（Abstract Classes）

```typescript
abstract class GameObject {
  abstract update(deltaTime: number): void;
  abstract render(): void;
}
```

---

## 15. Promise 和异步（Promise & Async/Await）

```typescript
async function loadAsset(url: string): Promise<Image> {
  return new Promise((resolve, reject) => {
    const img = new Image();
    img.onload = () => resolve(img);
    img.onerror = () => reject();
    img.src = url;
  });
}
```

---

## 16. 只读属性（Readonly）

```typescript
interface Config {
  readonly maxPlayers: number;
}
```

---

## 17. 装饰器（Decorators）

```typescript
function logMethod(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = function(...args: any[]) {
    console.log(`Calling ${propertyKey} with`, args);
    return original.apply(this, args);
  }
}

class Player {
  @logMethod
  move(x: number, y: number) {
    // 移动玩家
  }
}
```

---

## 18. 非空断言操作符（Non-null Assertion Operator）

```typescript
const gameCanvas = document.getElementById("gameCanvas")! as HTMLCanvasElement;
```

---

## 19. 映射类型（Mapped Types）

```typescript
type Partial<T> = {
  [P in keyof T]?: T[P];
};

interface Enemy {
  health: number;
  speed: number;
}

const partialEnemy: Partial<Enemy> = { health: 50 };
```

---

## 20. 条件类型（Conditional Types）

```typescript
type IsFunction<T> = T extends (...args: any[]) => any ? true : false;

type Check = IsFunction<() => void>; // true
type Check2 = IsFunction<number>;   // false
```

---

复制后去掉标题前的反斜杠``即可恢复正常 Markdown，并且目录链接能跳转。
