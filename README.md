# JavaScript Closures

## What is a Closure?

A closure is a function that remembers and can access variables from its outer scope even after the outer function has finished executing.

### Example

```js
function createCounter() {
  let count = 0;

  return function () {
    count++;
    console.log(count);
  };
}

const counter = createCounter();

counter(); // 1
counter(); // 2
counter(); // 3
```

In this example, the inner function remembers the `count` variable even after `createCounter()` has finished execution.

---

## Why Use Closures?

* Data privacy
* State management
* Function factories
* Callbacks and event handlers

---

## Closures in Angular

Closures are commonly used in Angular through:

### RxJS Operators

```ts
this.searchControl.valueChanges.pipe(
  map(value => value.trim())
);
```

The callback function remembers variables from its surrounding scope.

### Subscription Callbacks

```ts
this.userService.getUsers().subscribe(users => {
  console.log(users);
});
```

The callback function forms a closure and can access component properties.

### Signals

```ts
count = signal(0);

doubleCount = computed(() => this.count() * 2);
```

The computed function remembers and accesses the signal value through a closure.

### Custom Validators

```ts
function minLengthValidator(minLength: number) {
  return (control: AbstractControl) =>
    control.value.length < minLength
      ? { minLength: true }
      : null;
}
```

The returned validator remembers the `minLength` value using a closure.

---

## Key Takeaway

**Closure = Function + Remembered Outer Variables**

Closures allow functions to retain access to variables from their outer scope, making them useful for maintaining state and creating reusable logic in JavaScript and Angular applications.
