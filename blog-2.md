# How Generics Help Build Reusable and Strictly Typed Code in TypeScript

## Introduction

Generics allow developers to create reusable code while keeping strong type safety in TypeScript.

---

## Problem Without Generics

Without generics, we may need multiple similar functions.

```ts
function getString(value: string): string {
  return value;
}

function getNumber(value: number): number {
  return value;
}
This creates unnecessary duplicate code.

##Using Generics
Generics solve this problem using type parameters.
function identity<T>(value: T): T {
  return value;
}
Now the same function works with any type.
identity<string>("Hello");
identity<number>(100);

##Benefits of Generics

#Reusability
One function can work with multiple types.

# Safety
TypeScript still checks types correctly.

#Cleaner Code
Generics reduce duplicate code and keep the project organized.

##Example with Arrays
function getFirstElement<T>(arr: T[]): T {
  return arr[0];
}
Usage:
getFirstElement<number>([1, 2, 3]);
getFirstElement<string>(["A", "B", "C"]);

##Conclusion

Generics make TypeScript code reusable, scalable, and type-safe. They help developers write cleaner and more maintainable applications.