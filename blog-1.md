# Why is `any` Called a Type Safety Hole and Why is `unknown` Safer?
##Introduction
In TypeScript, both `any` and `unknown` can store any type of value. However, they work differently when it comes to type safety .

--------

##Why is `any` Dangerous?

The `any` type disables TypeScript's type checking.

```ts
let value:any = 10;
vallue.toUpperCase();
Here, TypeScript shows no error even though toUpperCase() cannot be used on a number. This may cause runtime errors.
That is why `any` is called a type safety hole.

##Why is unknown Safer?

The `unknown` type also accepts any value, but TypeScript does not allow unsafe operations directly.

let value: unknown = "TypeScript";
value.toUpperCase();
This produces an error because the type is unknown.
Before using the value, we must check its type.

##Type Narrowing

Type narrowing means checking the type before using it.
function printValue(value: unknown): string {
  if (typeof value === "string") {
    return value.toUpperCase();
  }
  return "Invalid Value";
}
Here, typeof value === "string" narrows the type from `unknown` to string.

##Conclusion

`any` removes TypeScript safety features
`unknown` keeps the code safer
Type narrowing helps safely use` unknown`

For safer applications,` unknown` is usually better than `any`.