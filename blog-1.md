# Why is `unknown` Safer than `any` in TypeScript?

## Introduction

TypeScript provides different data types to make JavaScript code safer and easier to maintain. Among these types, `any` and `unknown` are often used when handling unpredictable data. Although they may look similar, they behave very differently.

The `any` type disables TypeScript’s type checking, which can create dangerous bugs. On the other hand, `unknown` is considered a safer alternative because it forces developers to verify the type before using the value.

In this blog, we will explore why `any` is called a “type safety hole,” why `unknown` is safer, and how type narrowing works in TypeScript.

---

# What is `any`?

The `any` type allows a variable to hold any kind of value without type checking.

```ts
let value: any = "Hello";

value = 123;
value = true;
let value: any = "Hello";

console.log(value.toUpperCase());
//Using any removes the main advantage of TypeScript: type safety.
function processData(data: any) {
  return data.toUpperCase();
}

console.log(processData(123));
//This code compiles successfully, but at runtime it throws an error because numbers do not have the toUpperCase() method.

This makes debugging difficult in large projects.
//unknown:The unknown type can also store any value, but TypeScript does not allow unsafe operations directly.
let value: unknown = "TypeScript";
console.log(value.toUpperCase());
//Type Narrowing

To use an unknown value, we must first check its type. This process is called type narrowing.
let value: unknown = "TypeScript";

if (typeof value === "string") {
  console.log(value.toUpperCase());
}
Why unknown is Better

unknown is better because:

It keeps TypeScript type checking active
It prevents unsafe operations
It forces developers to validate data
It reduces runtime errors
It improves code reliability

Conclusion

Although both any and unknown can hold any value, they are not equally safe.

The any type completely disables type checking and may introduce hidden bugs into applications. That is why it is known as a “type safety hole.”

In contrast, unknown provides flexibility while still maintaining safety through type narrowing. For modern TypeScript applications, unknown is usually the better choice when working with unpredictable data.