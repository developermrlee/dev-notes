# as unknown as
This is a double type assertion. \
Why it exists: Typescript only allows `x as T` when the two types are related, meaning one could plausibly be the other. If they're completely unrelated, it refuses:
```
const input = "hello";
const n = input as number;
// ❌ Error: Conversion of type 'string' to type 'number' may be a mistake
//    because neither type sufficiently overlaps with the other.
```
Unknown is compatible with every type in both directions, so going through it gets past that check:
```
const n = input as unknown as number;  // ✅ compiles
```
1. `input as unknow`: any type can be asserted to `unknown`
2. `... as number`: `unknown`can be asserted to any type

It doesn't convert anything. At runtime `n` is still the string `"hello"`. Y?ou're only telling the comiler to treat it as a `number`, and the compiler has no way to check that: 
`console.log(n.toFixed(2));  // 💥 runtime error: n.toFixed is not a function`

# Prettier type
Prettier<T> is a Typescript utility type that remaps `T`'s properties"
> type Prettier<T> = { [ K in keyof T]: T[K] } & {} \

It mainy used to make complex or combined object types display more cleanly in editor hints. It generally preserves the same property types and optional/readonly modifiers; it doesn't format values at runtime. In this codebase, it wraps response and action types.

# StrictNullable
means a value can be either T or null:
> type StrictNullable<T> = T | null

Unlike `Nullable<T>`, it does not include `undefined`

# Record

Record<K, V> is a built-in TypeScript utility type for an object whose keys are of type K and whose values are all of type V.
> Record<Keys, ValueType>
```
const scores: Record<string, number> = {
  alice: 90,
  bob: 85,
};

scores.charlie = 70;    // ✅
scores.dave = "high";   // ❌ Type 'string' is not assignable to type 'number'
```

# package version
@nb/uwp-common: "^11.3.0" -> ^ is read (Care-it). In `package.json` it marks an npm version range. For example, `"^3.2.1"` allows compatible updates from `3.2.1` up to, but not including, `4.0.0`. If `3.2.3` came out -> it is allowed, so you don't need to change the version range. But the caret only permits it; it doesn't guarantee it's installed. The lockfile determines the exact installed version. Run `npm update <package-name>` to update within the allowed rangel this can update the lockfile without changing `package.json`.

# __classPrivateFieldGet (Only shows in node_modules after JS compile)
is a helper function that the TypeScript compiler generates, not something you write. It shows up in the compiled Javascript (or in stack traces) when your code used ECMAScript `#private` fields and the compile target is older than ES2022.