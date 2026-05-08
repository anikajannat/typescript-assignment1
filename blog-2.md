 blog-2.md

```md id="g1d8xp"
# How Generics Build Reusable and Type-Safe Code in TypeScript

## Introduction

One of the most powerful features of TypeScript is **Generics**. Generics allow developers to create reusable components and functions while keeping strong type safety.

Without generics, developers often need to write duplicate code for different data types. Generics solve this problem by allowing functions, classes, and interfaces to work with multiple types dynamically.

In this blog, we will explore how generics work and why they are important in TypeScript development.

---

# What are Generics?

Generics allow us to create flexible code that works with different data types without losing type information.

A generic type is usually written using angle brackets (`<T>`).

Example:

```ts
function identity<T>(value: T): T {
  return value;
}
Using Generics with Different Types

The same function can now work with multiple data types.

console.log(identity<string>("Hello"));
console.log(identity<number>(123));
console.log(identity<boolean>(true));

Output:

Hello
123
true

This makes the function reusable and type-safe.

Problem Without Generics

Without generics, we may need separate functions for each type.

function getString(value: string): string {
  return value;
}

function getNumber(value: number): number {
  return value;
}

This creates unnecessary code duplication.

Benefits of Generics
1. Code Reusability

A single generic function can handle multiple data types.

function getData<T>(data: T): T {
  return data;
}
2. Strong Type Safety

TypeScript still checks types correctly.

const result = getData<string>("TypeScript");

If we pass the wrong type, TypeScript shows an error.

3. Cleaner and Maintainable Code

Generics reduce duplicate code and make projects easier to maintain.

Generics with Arrays

Generics work very well with arrays.

function getFirstElement<T>(arr: T[]): T {
  return arr[0];
}

console.log(getFirstElement<number>([1, 2, 3]));
console.log(getFirstElement<string>(["a", "b", "c"]));
Generics with Interfaces

We can also use generics in interfaces.

interface ApiResponse<T> {
  success: boolean;
  data: T;
}

Example:

const response: ApiResponse<string> = {
  success: true,
  data: "Data loaded",
};
Generics with Classes

Generics can make classes reusable too.

class Box<T> {
  constructor(public value: T) {}
}

const numberBox = new Box<number>(100);
const stringBox = new Box<string>("Hello");
Conclusion

Generics are one of the most important features in TypeScript because they allow developers to write reusable and strongly typed code.

Instead of creating multiple versions of the same function or class, generics provide a flexible solution that works with many data types while maintaining type safety.

For modern TypeScript development, understanding generics is essential for building clean, scalable, and maintainable applications.