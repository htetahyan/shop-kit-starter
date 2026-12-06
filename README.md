# shop-kit-starter

Strict TypeScript + Vitest starter for training.

## Setup
```bash
git clone https://github.com/htetahyan/shop-kit-starter.git
cd shop-kit-starter
npm install
```

## Week 1 remaining (do this first)
Implement in `src/product.ts`:
- `parseProduct(data: unknown)` returning `{ok:true, product}|{ok:false, error}`
- Positive integer `id`
- Price error exactly: "price must be a number of 0 or more"
- `getValidProducts` via `flatMap`
- Full tests in `src/product.test.ts` (one bad field per test, spread a validProduct)
- `npx vitest run` green

## Week 2
Implement generics in `src/utils.ts`:
- `first`, `pluck`, `groupBy`, `updateProduct` (Partial omit id), `countByCategory`
- `pluck(items, "nope")` and `updateProduct(p, {id})` must be compile errors

### Learning sources (always use these for Week 2)
- [TypeScript Generics](https://www.typescriptlang.org/docs/handbook/2/generics.html)
- [Utility Types (Partial, Pick, Omit, Record)](https://www.typescriptlang.org/docs/handbook/utility-types.html)
- [keyof and indexed access types](https://www.typescriptlang.org/docs/handbook/2/keyof-types.html)
- [Total TypeScript beginners tutorial](https://github.com/total-typescript/beginners-typescript-tutorial)
- [Vitest getting started](https://vitest.dev/guide/)

You write the code. I only review.
