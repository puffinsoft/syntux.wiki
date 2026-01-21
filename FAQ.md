These are answers to more in-depth questions you may have as a developer.

---

### Handling untrusted input / Large arrays

> [!NOTE]
> Use `skeletonize` sparingly.
>
> By stripping out property values, you limit the context and creativity of the model. In general, only use it for large arrays or untrusted input.

By default, the `value` you provide is stringified **in its entirety** and passed to the LLM.

This is OK for most applications, but **NOT OK** for user inputs of **unknown size**, or for **arrays of large sizes**.

**Why?** Large arrays will consume large amounts of tokens. Untrusted inputs can do the same, or perform prompt injection attacks.

In order to solve this problem, you must **generate a skeleton** of the input with the `skeletonize` parameter.

```jsx
const myArrayToDisplay = [ ... 1000 items ... ];
<GeneratedUI value={ myArrayToDisplay } skeletonize={true} model={ ... } />
```

The `skeletonize` prop preserves the type information about the object **only**. It provides the LLM with just enough information to bind to the relevant properties.

It does so by preserving only property names of the object you pass in. For instance:

```json
// input
{
  "prop1": "unsafe input here",
  "prop2": "unsafe input here",
  "prop3": [
    { "abc": "hello", "def": "world" },
    { "abc": "monte", "def": "carlo" },
  ],
  "prop4": { "nestedProp": "unsafe input here" }
}
// skeletonized
{
  "prop1": "string",
  "prop2": "string",
  "prop3": [
    { "abc": "string", "def": "string" },
  ],
  "prop4": { "nestedProp": "string" }
}
```

Notice how arrays have their size reduced to 1, with the one remaining element containing the type definition of all items in the array.

---

### How expensive is this?

*syntux* is **very efficient** when it comes to tokens.

**Output tokens**:
- it **does not hardcode** values. Instead, it **binds** to properties of the `value`.
- it has **built-in** iterators to avoid repetition, handling large arrays with ease.

**Input tokens**:
- with skeletonization (see question above), it can reduce any input to a trivial size.

#### Cost estimation table:

| Provider  | Model              | Generations per $5 | Recommended?  |
|-----------|--------------------|--------------------|---------------|
| Anthropic | Opus 4.5           | 1,000              | ❌ overkill    |
| Anthropic | Sonnet 4.5         | 1,667              | ❌ overkill    |
| OpenAI    | GPT 5.2            | 2,860              | ❌ overkill    |
| OpenAI    | GPT 5.2 Mini       | 20,000             | ✓ good |
| Google    | Gemini Pro Preview | 2,500              | ❌ overkill    |
| Google    | Gemini Flash Flash | 10,000             | ✓ good        |

Assuming you have 20,000 DAUs, regenerating the UI once every week, you would incur a cost of $15 per month. That's probably less than the cost of hosting.

The system prompt is 1k tokens (1.02k to be exact).

You may find that the cost is even less, as some providers (OpenAI, Google, Anthropic) will cache the system prompt.