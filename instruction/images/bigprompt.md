# JavaScript arrow function

Introduced in ES6 (ECMAScript 2015), arrow functions provided a more concise syntax for writing function expressions in JavaScript. Beyond just saving keystrokes, they were designed to solve specific pain points regarding the behavior of the `this` keyword, which often led to bugs in complex applications and asynchronous code. An arrow function is defined using the "fat arrow" (`=>`) syntax and is always anonymous, meaning it must be assigned to a variable or passed as an argument to be used.

## Syntax and Conciseness

Arrow functions allow for implicit returns when the function body consists of a single expression. Here is a function in arrow syntax that takes no parameters and always returns 3.

```js
() => 3;
```

This makes them ideal for functional programming patterns like `map`, `filter`, and `reduce`.

- **Standard Function:** Requires the `function` keyword, curly braces, and a `return` statement.
- **Arrow Function (Explicit):** Uses `=>` but retains curly braces and `return`.
- **Arrow Function (Implicit):** Removes curly braces and `return` for one-liners.

Besides being compact, the `arrow` function syntax has some important semantic differences from the standard function syntax. This includes how a return value is specified and the scope of variables that an arrow function can access.


## Arrow Functions and Closures

Arrow functions interact seamlessly with closures. Because they capture the lexical environment, they are excellent for creating factory functions or maintaining state in asynchronous operations. When an arrow function is defined inside another function, it creates a closure over the variables in that outer scope, including the outer scope's `this` value.

```javascript
function Timer() {
  this.seconds = 0;

  // The arrow function creates a closure over 'this' from Timer
  setInterval(() => {
    this.seconds++;
    console.log(this.seconds);
  }, 1000);
}

const myTimer = new Timer();
```

### Closure example

Closure can be tricky to wrap your head around, but just remember that a closure includes a function and its creation scope.

The function `makeClosure` follows the **factory method** pattern and returns an anonymous function using the arrow syntax. The function creates a variable from an initialization parameter. Both the parameter (`init`) and the locally scoped variable (`closureValue`) are included in closure for the returned function.

```js
function makeClosure(init) {
  let closureValue = init;
  return () => {
    return `closure ${++closureValue}`;
  };
}
```

Now, when we call the **createClosure** function, it returns the arrow function that includes the closure of the variables that existed when it was created. That is why the closure function can reference a variable that is declared outside of the scope that it executes in. We demonstrate this by calling the closure function multiple times with different resulting values.

```js
const closure = makeClosure(0);

console.log(closure());
// OUTPUT: closure 1

console.log(closure());
// OUTPUT: closure 2
```

Closures provide a valuable property when we do things like execute JavaScript within the scope of an HTML page. This is because it remembers the values of variables that were in scope when the function was created.

## Common Problems and Limitations

While powerful, arrow functions are not a drop-in replacement for all functions. There are several scenarios where they should be avoided:

1.  **Object Methods:** Since arrow functions don't have their own `this`, using them for methods will result in `this` pointing to the global object (or `undefined`) rather than the object instance.
2.  **Constructors:** Arrow functions cannot be used with the `new` keyword and do not have a `prototype` property.
3.  **The `arguments` object:** Arrow functions do not have their own `arguments` object. If you need a variable number of arguments, you must use rest parameters (`...args`) instead.

```javascript
const person = {
  name: 'Alice',
  // PROBLEM: 'this' will not be the person object
  sayHi: () => {
    console.log(`Hi, I am ${this.name}`);
  },
};

person.sayHi(); // Output: "Hi, I am undefined"
```

## Using arrow functions with React

React components are a great place to learn how to use arrow functions. The following is a simple React application that increments and decrements a counter when the appropriate buttons are pressed. This code uses standard JavaScript functions.

```jsx
function App() {
  const [count, setCount] = React.useState(0);

  function Increment() {
    setCount(count + 1);
  }

  function Decrement() {
    setCount(count - 1);
  }

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={Increment}>n++</button>
      <button onClick={Decrement}>n--</button>
    </div>
  );
}
```

By using arrow functions the counter logic can be moved directly into the JSX. This makes the code much more concise and actually clarifying what the buttons are doing.

```jsx
function App() {
  const [count, setCount] = React.useState(0);

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount(count + 1)}>n++</button>
      <button onClick={() => setCount(count - 1)}>n--</button>
    </div>
  );
}
```

There is however, a problem with this code. Setting state with the function provided by the React useState function is asynchronous. That means you don't know if other, concurrently running code, has changed the value of **count** between when you read it and when you set it. That can lead to the counter being incremented multiple time in some cases or not at all in others. To fix this we need to supply an arrow function to the setCount function that sets the state instead of simply supplying the desired value. The following compares the two versions.

```jsx
// may corrupt value
setCount(count + 1);

// safe
setCount((prevCount) => prevCount + 1);
```

This works because React can control when the state variable is updated instead of allowing your code to do the read operation. Our counter app now looks like this:

```jsx
function App() {
  const [count, setCount] = React.useState(0);

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={() => setCount((prevCount) => prevCount + 1)}>n++</button>
      <button onClick={() => setCount((prevCount) => prevCount - 1)}>n--</button>
    </div>
  );
}
```

However, our nice concise code is now looking a little clunky as we put more duplicated logic inline for the **onClick** handler. We can fix this by moving the creation of the arrow function out of the JSX and in to the component body. At the same time let's reduce the duplication of code caused by the different counter operations and make it easy to add new operations by using the factory pattern to create our operations. Notice the use of closure to reference the operation that is used by the arrow function that is returned from the factory.

```jsx
function App() {
  const [count, setCount] = React.useState(0);

  function counterOpFactory(op) {
    return () => setCount((prevCount) => op(prevCount));
  }

  const incOp = counterOpFactory((c) => c + 1);
  const decOp = counterOpFactory((c) => c - 1);
  const tenXOp = counterOpFactory((c) => c * 10);

  return (
    <div>
      <h1>Count: {count}</h1>
      <button onClick={incOp}>n++</button>
      <button onClick={decOp}>n--</button>
      <button onClick={tenXOp}>n*10</button>
    </div>
  );
}
```
