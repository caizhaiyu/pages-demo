# JavaScript 基础知识练习

## 变量定义

```javascript
let userName = "张三";
let age = 30;
const PI = 3.14;

// 统一日志输出函数
const log = (label, value) => console.log(`${label}: ${value}`);

log("姓名", userName);
log("年龄", age);
log("圆周率", PI);
```

**说明：**
- `let` — 声明可重新赋值的变量
- `const` — 声明常量，不可重新赋值
- `var` — 旧式声明，已不推荐使用（存在函数作用域提升问题）

---

## 数据类型

```javascript
// 基本类型
log("userName的类型", typeof userName);  // string
log("age的类型", typeof age);            // number
log("PI的类型", typeof PI);              // number

// 布尔值
let isStudent = true;
log("isStudent的类型", typeof isStudent); // boolean

// null 和 undefined
let score = null;
let undefinedVar;
log("score的类型", typeof score);         // object（历史遗留问题，null 的 typeof 返回 object）
log("undefinedVar的类型", typeof undefinedVar); // undefined
```

---

## 算术运算符

```javascript
const x = 5, y = 10;

log("x + y", x + y);  // 加法
log("x - y", x - y);  // 减法
log("x * y", x * y);  // 乘法
log("x / y", x / y);  // 除法
log("x % y", x % y);  // 取模（余数）
```

---

## 相等运算符

```javascript
log("x == y", x == y);   // 松散相等（会进行类型转换）
log("x === y", x === y); // 严格相等（推荐使用）
log("x != y", x != y);   // 松散不等
log("x !== y", x !== y); // 严格不等（推荐使用）
log("x > y", x > y);
log("x < y", x < y);
log("x >= y", x >= y);
log("x <= y", x <= y);
```

> **建议：** 优先使用 `===` 和 `!==`，避免隐式类型转换带来的意外结果。

---

## 赋值运算符

```javascript
let z = 15;

log("z 初始值", z);   // 15
log("z += 5", z += 5); // 20
log("z -= 5", z -= 5); // 15
log("z *= 2", z *= 2); // 30
log("z /= 2", z /= 2); // 15
log("z %= 2", z %= 2); // 1
```

---

## 逻辑运算符

```javascript
const a = true, b = false;

log("a && b（逻辑与）", a && b);  // false — 有假即假
log("a || b（逻辑或）", a || b);  // true — 有真即真
log("!a（逻辑非）", !a);           // false — 取反
```

---

## 输出结果

```
姓名: 张三
年龄: 30
圆周率: 3.14
userName的类型: string
age的类型: number
PI的类型: number
isStudent的类型: boolean
score的类型: object
undefinedVar的类型: undefined
x + y: 15
x - y: -5
x * y: 50
x / y: 0.5
x % y: 5
x == y: false
x === y: false
x != y: true
x !== y: true
x > y: false
x < y: true
x >= y: false
x <= y: true
z 初始值: 15
z += 5: 20
z -= 5: 15
z *= 2: 30
z /= 2: 15
z %= 2: 1
a && b（逻辑与）: false
a || b（逻辑或）: true
!a（逻辑非）: false
```
