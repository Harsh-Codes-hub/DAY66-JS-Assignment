# Practice Tasks on Basics of JS Concepts

---

---

## 🟦 Topic 1 - JavaScript Basics

---

### 🟢 Basic

---

#### Q1.

**Explain difference between `var`, `let`, `const`**
**Also tell output:**

```JavaSCript
let a = 10;
a = 20;

const b = 30;
b = 40;

console.log(a,b);
```

##### Answer

- In `var` we can redeclare and initalize multiple times like var a = 23 then var a = "23".
- In `let` we can declare variable only one time but can change its value many times.
- In `const` both things are done only one time and at same time only.

**Output:**

```bash
Uncaught TypeError: Assignment to constant variable.
```

---

#### Q2.

**What are primitive and non-primitive data types?**
**Separate these:**

```JavaScript
"hello"
99
true
[1,2,3]
{name:"Alex"}
undefined
```

##### Answer

- Primitive Data types are the data types came with Javascript as built in data types. They are imputable and stored as or compared as value.
- Non-Primitive data types are user defined data types like functions, objects, array. They are mutable and stored as reference.

**Output:**

```Bash
// Primitive
"hello"
99
true
undefined

// Non-Primitive
[1, 2, 3]
{name: "Alex"}
```

---

#### Q3.

**Convert this `if-else` into ternary:**

```JavaScript
let marks = 75;

if(marks >= 40){
 console.log("Pass");
}else{
 console.log("Fail");
}
```

##### Answer

- Here is the converted version above `if-else` statement

**Converted Code:**

```JavaScript
let marks = 75

let result = marks >= 40 ? "pass" : "Fail"
console.log(result)
```

---

### 🟡 Intermediate

---

#### Q4.

**Print numbers from 1-20 but:**

- **if divisible by 3 → print "Fizz"**
- **if divisible by 5 → print "Buzz"**
- **if divisible by 3 → print "FizzBuzz"**

##### Answer

**Code:**

```JavaScript
for (let i = 1; i <= 20; i++) {
    if (i % 3 === 0 && i % 5 === 0) {
        console.log("FizzBuzz", i);
    } else if (i % 3 === 0) {
        console.log("Fizz", i);
    } else if (i % 5 === 0) {
        console.log("Buzz", i);
    }
}
```

**Output:**

```Bash
Fizz 3
Buzz 5
Fizz 6
Fizz 9
Buzz 10
Fizz 12
FizzBuzz 15
Fizz 18
Buzz 20
```

---

#### Q5.

**Find the mistake:**

```JavaScript
const userName;

userName = "John";

console.log(userName);
```

##### Answer

- Const value must be initialized at the same time when its declared.

**Output:**

```Bash
Uncaught SyntaxError: Missing initializer in const declaration
```

---

### 🔴 Advanced

---

#### Q6.

**Predict output:**

```JavaScript
console.log(Boolean(""));
console.log(Boolean("false"));
console.log(Boolean(0));
console.log(Boolean([]));
console.log(Boolean({}));
```

##### Answer

- Truthy values are those that give boolean value as true and falsy are those that give false as value.
- 0, null, undefined, "", window.all these five are falsy values and other then it are all truthy values.
- to check what is falsy what is truthy we can use `!!(variable_name)` to get its nature.

**Output:**

```bash
false
true
false
true
true
```

---

## 🟦 Topic 2 - Arrays & Objects

---

### 🟢 Basic

---

#### Q7.

**Given:**

```JavaScript
let nums = [10,20,30];
```

**Do:**

- **add 40 at end**
- **remove first value**
- **add 5 at start**
- **print length**

##### Answer

**Code:**

```JavaScript
let nums = [10, 20, 30];
console.log(`Array: ${nums} | Array Length: ${nums.length}`);

nums.push(40);
console.log("After Pushing 40");
console.log(`Array: ${nums} | Array Length: ${nums.length}`);

nums.shift();
console.log("After Shifting 10");
console.log(`Array: ${nums} | Array Length: ${nums.length}`);

nums.unshift(5);
console.log("After Unshifting 5");
console.log(`Array: ${nums} | Array Length: ${nums.length}`);
```

**Output:**

```bash
Array: 10,20,30 | Array Length: 3
After Pushing 40
Array: 10,20,30,40 | Array Length: 4
After Shifting 10
Array: 20,30,40 | Array Length: 3
After Unshifting 5
Array: 5,20,30,40 | Array Length: 4
```

---

#### Q8.

**use `forEach`:**

**Print every name:**

```JavaScript
let names = ["Sam","Alex","John"];
```

##### Answer

**Code:**

```JavaScript
let names = ["Sam","Alex","John"];

names.forEach(name => console.log(name));
```

**Output:**

```bash
Sam
Alex
John
```

---

#### Q9.

**Access name and age:**

```JavaScript
let user = {
 name:"Alex",
 age:22
};
```

**using both:**

- **dot notation**
- **bracket notation**

##### Answer

**Code:**

```JavaScript
let user = {
 name:"Alex",
 age:22
};

console.log('user.name, user.age =>', user.name, user.age);
console.log('user["name"], user["age"] =>', user["name"], user["age"]);
```

**Output:**

```Bash
user.name, user.age => Alex 22
user["name"], user["age"] => Alex 22
```

---

### 🟡 Intermediate

---

#### Q10.

**Use `map`.**
**Convert:**

```JavaScript
[1,2,3,4]
```

**Into:**

```bash
[2,4,6,8]
```

##### Answer

**Code:**

```JavaScript
let arr = [1,2,3,4]

let newArr = arr.map(e => e * 2)

console.log(newArr);
```

**Output:**

```bash
[2, 4, 6, 8]
```

---

#### Q11.

**Given:**

```JavaScript
let products = [
 {name:"phone", price:200},
 {name:"laptop", price:1000},
 {name:"mouse", price:50}
];
```

**Return products cheaper than 300.**

##### Answer

**Code:**

```JavaScript
let products = [
 {name:"phone", price:200},
 {name:"laptop", price:1000},
 {name:"mouse", price:50}
];

let filteredList = products.filter(e => e.price < 300)
console.log(filteredList);
```

**Output:**

```Bash
[ { name: 'phone', price: 200 }, { name: 'mouse', price: 50 } ]
```

---

### 🔴 Advanced

---

#### Q12.

**Using reduce:**

**Find total cart price.**

```JavaScript
let cart = [
 {item:"A", price:100},
 {item:"B", price:200},
 {item:"C", price:300}
];
```

**Expected:**

```bash
600
```

##### Answer

**Code:**

```JavaScript
let cart = [
  { item: "A", price: 100 },
  { item: "B", price: 200 },
  { item: "C", price: 300 },
];

let total = cart.reduce((sum, n) => sum + n.price, 0);
console.log(total);
```

**Output:**

```bash
600
```

---

## 🟦 Topic 3 - Destructuring / Spread / Rest

---

### 🟢 Basic

---

#### Q13.

**Destructure:**

```JavaScript
let arr = ["React","Node"];
```

**into:**

```JavaScript
fronted
backend
```

##### Answer

**Code:**

```JavaScript
let arr = ["React","Node"];
let [frontend, backend] = arr
console.log(`frontend: ${frontend}\nbackend: ${backend}`);
```

**Output:**

```Bash
frontend: React
backend: Node
```

---

#### Q.

**qes**

```JavaScript

```

##### Answer

**Code:**

```JavaScript

```

**Output:**

```Bash

```

---

#### Q.

**qes**

```JavaScript

```

##### Answer

**Code:**

```JavaScript

```

**Output:**

```Bash

```

---

#### Q.

**qes**

```JavaScript

```

##### Answer

**Code:**

```JavaScript

```

**Output:**

```Bash

```

---
