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

#### Q14.

**Destructure:**

```JavaScript
let user = {
 username:"Frag",
 level:10
};
```

##### Answer

**Code:**

```JavaScript
let user = {
  username: "Frag",
  level: 10,
};

let { username, level } = user;
console.log(`username: ${username}, level: ${level}`);
```

**Output:**

```Bash
username: Frag, level: 10
```

---

#### Q15.

**Merge Arrays**

```JavaScript
let a=[1,2];
let b=[3,4];
```

**using spread.**

##### Answer

**Code:**

```JavaScript
let a=[1,2];
let b=[3,4];

let c = [...a, ...b]
console.log(c);
```

**Output:**

```Bash
[1, 2, 3, 4]
```

---

### 🟡 Intermediate

---

#### Q16.

**Copy object and add new property.**

**Given Code:**

```JavaScript
let user={
 name:"Alex"
}
```

**Expected Output:**

```bash
{
  name:"Alex",
  role:"developer"
}
```

##### Answer

**Code:**

```JavaScript
let user = {
  name: "Alex",
};

let userByJSON = JSON.parse(JSON.stringify(user));
let userBySpread = { ...user };

function deepCopy(obj) {
  if (typeof obj !== "object" || obj === null) {
    return obj;
  }
  let copy = Array.isArray(obj) ? [] : {};
  let keys = Object.keys(obj);

  for (var i = 0; i < keys.length; i++) {
    copy[keys[i]] = deepCopy(obj[keys[i]]);
  }

  return copy;
}

let userDeepCopy = deepCopy(user);

console.log(userByJSON);
console.log(userBySpread);
console.log(userDeepCopy);

let users = [userByJSON, userBySpread, userDeepCopy];

users.forEach((e) => (e.role = "developer"));

console.log(userByJSON);
console.log(userBySpread);
console.log(userDeepCopy);
```

**Output:**

```Bash
{ name: 'Alex' }
{ name: 'Alex' }
{ name: 'Alex' }
{ name: 'Alex', role: 'developer' }
{ name: 'Alex', role: 'developer' }
{ name: 'Alex', role: 'developer' }
```

---

#### Q17.

**Make function using rest operator:**

```JavaScript
sum(1,2,3,4,5)
```

**should return:**

```bash
15
```

##### Answer

**Code:**

```JavaScript
const sum = (...num) => num.reduce((sum, n) => sum + n, 0)

console.log(sum(1, 2, 3, 4, 5));
```

**Output:**

```Bash
15
```

---

### 🔴 Advanced

---

#### Q18.

**Explain difference between these two:**

```JavaScript
let arr2 = [...arr1];

function test(...values){

}
```

**Why both use ... but are different?**

##### Answer

- In first line `let arr2 = [...arr1];` Spread operator `...` is used to copy contents of arr1 to arr2.
- In second line `function test(...values){}` the `...` is used as Rest Operator to tell function in input there can be n numbers of input. rest operator store those inputs in a array just like what we seen in `Q17`.

---

## 🟦 Topic 4 - Functions

---

### 🟢 Basic

---

#### Q19.

**Create normal function:**

```JavaScript
multiply(5,10)
```

**return 50.**

##### Answer

**Code:**

```JavaScript
const multiply = (num1, num2) => num1 * num2;

console.log(multiply(5, 10));
```

**Output:**

```Bash
50
```

---

#### Q20.

**Convert to arrow:**

```JavaScript
function greet(name){
 return "Hello "+name;
}
```

##### Answer

**Code:**

```JavaScript
const greet = (name) => `Hello ${name}`
console.log(greet("Frag"));
```

**Output:**

```Bash
Hello Frag
```

---

#### Q21.

**Difference Between:**

- **parameter**
- **arguments**

**Example needed.**

##### Answer

- `Parameter` is the value we assign at the function initialization or we can say that as making a bond of what kind of and how much variables can be passed to function.
- `Arguments` are the values we pass when we want to call a function.

**Code:**

```JavaScript
const greet = (name) => `Hello ${name}` // in this name is parameter
console.log(greet("Frag")); // in this "Frag" is argument
```

---

### 🟡 Intermediate

---

#### Q22.

**What is wrong?**

```JavaScript
const add = (a,b)=>{
 a+b;
}

console.log(add(2,3));
```

**Fix it.**

##### Answer

- There was no `return` statement in the code thats why got `undefined`.

**Fixed Code:**

```JavaScript
const add = (a,b) =>{
 return a+b;
}

console.log(add(2,3));
```

**Better Fixed Code:**

```JavaScript
const add = (a,b) =>  a+b;

console.log(add(2,3));
```

**Both gives same Output:**

```Bash
5
```

---

#### Q23.

**Make arrow function one-line:**

```JavaScript
const square = (num)=>{
 return num*num;
}
```

##### Answer

**Code:**

```JavaScript
const square = (num) => num * num;
console.log(square(6));
```

**Output:**

```Bash
36
```

---

### 🔴 Advanced

---

#### Q24.

**Predict:**

```JavaScript
function test(){
 return
 {
  name:"React"
 }
}

console.log(test());
```

**Explain.**

##### Answer

- First `return` statement only sends data out whats after it not below it. Below statements of `return` gets cut off.
- Second properties of object should separate by `,`. Its good thing and avoid typo or other errors.

**Fixed Code:**

```JavaScript
function test(){
 return {
  name:"React",
 }
}

console.log(test());
```

**Output:**

```Bash
{ name: 'React' }
```

---

## 🟦 Topic 5 - Promise / Async Await / Fetch

---

### 🟢 Basic

---

#### Q25.

**What are:**

- **resolve**
- **reject**

**inside Promise?**

```JavaScript

```

##### Answer

- Resolve inside promise acts after promise result comes successfully
- Reject inside promise acts after promise result comes as failure with errors

---

#### Q26.

**Create simple promise.**

```bash
If age > 18:

resolve("Allowed")

else:

reject("Blocked")
```

##### Answer

**Code:**

```JavaScript
const adultCheck = new Promise((res, rej) => {
  let age = 22;
  if (age > 18) res("Allowed");
  else rej("Blocked");
})
  .then((result) => {
    console.log(result);
  })
  .catch((error) => {
    console.log(error);
  });

```

**Output:**

```Bash
Allowed
```

---

#### Q27.

**Why do we use `await`?**

##### Answer

- We use `await` to make code asynchronous. It helps us to load data or heavy things before executing logics and avoids early errors.

---

### 🟡 Intermediate

---

#### Q28.

**Convert.**

```JavaScript
fetch(url)
.then(res=>res.json())
.then(data=>console.log(data))
```

**into async await.**

##### Answer

**Converted into Async / Await Code:**

```JavaScript
async function fetchData (url) {
    try {
        let result = await fetch(url);
        let data = await result.json()

        console.log(data);
    } catch(error) {
        console.error(error);
    }
}
```

---

#### Q29.

**Find mistake:**

```JavaScript
function getData(){
 let data = await fetch(url);
}
```

##### Answer

- There is one mistake - If we using `await` then we need to declare function as `async` by typing it in a way shown below.

**Corrected Code:**

```JavaScript
async function getData(){
 let data = await fetch(url);
}
```

---

### 🔴 Advanced

---

#### Q30.

**Explain order:**

```JavaScript
console.log("A");

setTimeout(()=>{
console.log("B")
},0)

Promise.resolve()
.then(()=>{
console.log("C")
})

console.log("D");
```

**Output?**

##### Answer

- A and D will run first because in event looping Synchronous code runs first.
- C will run after it because its a micro task (it goes into micro task queue before executing) that will run after A and D
- B will run at last because its a macro task (it goes into task queue before executing)

**Output:**

```Bash
A
D
C
B
```

---

## 🟦 Topic 6 - Error Handling

---

### 🟢 Basic

---

#### Q31.

**Why use try/catch?**

##### Answer

- `try/catch` block are used to make promise code more cleaner and readable.
- It enables us to safely execute our code and get user made errors for exceptions.

---

#### Q32.

**Complete:**

```JavaScript
try{

}
catch(){

}
```

**proper syntax.**

##### Answer

**Completed Code:**

```JavaScript
try{
    // try code
}
catch(error){
    console.error(error)
}
```

---

#### Q33.

**What does finally do?**

##### Answer

- `finally` is the end block of `try/catch` block.
- It runs at the end ultimately even if other blocks ran.
- It is mainly used to clear things or other logic or confirmation.

**Example Code:**

```JavaScript
let num = 5
try {
  if (num > 3) {
    console.log("Yes");
  } else {
    throw new Error("No");
  }
} catch (error) {
  console.error(error);
} finally {
  console.log("Operation Done");
}
```

**Output:**

```bash
Yes
Operation Done
```

---

### 🟡 Intermediate

---

#### Q34.

**Handle this error:**

```JavaScript
let user;

console.log(user.name);
```

**using try catch.**

##### Answer

**Code:**

```JavaScript
let user;

try {
    if (typeof user !== "undefined") {
        if (typeof user === "object") {
            console.log(user.name);
        } else {
            throw new Error("user is not a object");
        }
    } else {
        throw new Error("user is undefined");
    }
} catch (error) {
  console.error(error);
}
```

**Output:**

```bash
user is undefined
```

---

#### Q35.

**Inside catch print only error message.**

**Not whole error object.**

##### Answer

**Code:**

```JavaScript
let user;

try {
    if (typeof user !== "undefined") {
        if (typeof user === "object") {
            console.log(user.name);
        } else {
            throw new Error("user is not a object");
        }
    } else {
        throw new Error("user is undefined");
    }
} catch (error) {
  console.error(error.message);
}
```

**Output:**

```bash
user is undefined
```

---

#### Q36.

**Why is this important in React?**

**Example:**

**API fails.**
**How prevent whole app crash?**

##### Answer

- We use catch to catch errors and let app run without a crash.
- It enables us to maintain Backward or Base level of functionality to run on app.
- If API FAILS we do same as i wrote in second point.
- React works in maintaining the app to work with the precautions so it work even in bad situations.

---

## 🟦 Topic 7 - Import / Export

---

### 🟢 Basic

---

#### Q37.

**Export this:**

```JavaScript
const PI = 3.14;
```

**and import in another file.**

##### Answer

**`export.js` Code:**

```JavaScript
// Exported from export.js
export const PI = 3.14;
```

**`script.js` Code:**

```JavaScript
// Imported into script.js
import {PI} from "./export.js";

console.log(PI);
```

**Output:**

```bash
3.14
```

---

#### Q38.

**What is difference:**

```bash
export default
```

**vs**

```bash
export {}
```

##### Answer

- `export default` can be used only once in a file to export a default value. At the time of import its name can be changed and we don't need to extract it using any kind of bracket.
- normal `export` can be used many times to send things from one file to another file. In this its mandatory to use same name of variable enclosed in `{}` or `[]`.

**`export.js` Code:**

```JavaScript
// Exported from export.js
let file = "export.js";
export default file;

export const PI = 3.14;
```

**`script.js` Code:**

```JavaScript
// Imported into script.js
import filename from "./export.js";
import {PI} from "./export.js";
console.log(filename, PI);
```

**Output:**

```bash
export.js 3.14
```

---

#### Q39.

**Why do we write:**

```html
<script type="module">
```

**?**

##### Answer

- We type `<script type="module">` to enable module feature of javascript.
- It enables us the another layer of security.
- It enables the use of `export/import`

---

### 🟡 Intermediate

---

#### Q40.

**Fix:**

**math.js:**

```JavaScript
export const add=()=>{}
```

**main.js:**

```JavaScript
import add from "./math.js";
```

##### Answer

**`math.js` Code:**

```JavaScript
// Exported from math.js
export const add = () => {};
```

**`main.js` Code:**

```JavaScript
// Imported into main.js
import {add} from "./math.js";
```

---

#### Q41.

**Can one file have:**

- **multiple named exports?**
- **multiple default exports?**

**Explain.**

##### Answer

- One file can contain multiple normal exports but can only contain one default export.
- According to e6 its been a rule.

---

#### Q42.

**Imagine React:**

- **Button.jsx**
- **exports Button component.**
- **App.jsx imports it.**

**Write both files structure.**

##### Answer

**`button.jsx` Code:**

```JavaScript
export button;
```

**`App.jsx` Code:**

```JavaScript
import {button} from "./button.jsx";
```

---
