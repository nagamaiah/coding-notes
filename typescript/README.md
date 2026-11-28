# TypeScript

Add static type checking to JavaScript applications.

## Quick reference
- Enable `strict` in `tsconfig.json`.
- Use `unknown` at untrusted boundaries and narrow it with checks.
- Types disappear at runtime; validate external input separately.

## Notes

```ts
function greet(name: string): string {
  return `Hello, ${name}`;
}
```

Use compiler types to catch mistakes during development, but validate API, file, and environment input at runtime. Prefer precise types over `any`.

## Documentation
- [https://www.typescriptlang.org/docs/](https://www.typescriptlang.org/docs/)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.
