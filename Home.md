Estimated time to read: **10 minutes**.

*syntux* is designed to work in Next.js, but should work in all React environments.

### Examples
<sup>Make sure to read [installation](#installation) before trying these!</sup>

Generate a simple user profile card:

```js
import { GeneratedContent, GeneratedPage } from '@/lib/syntux';

export default async function page(){
    const profileData = {
        "name": "John",
        "tag": "@john",
        "email": "john@gmail.com"
    }
    return <GeneratedPage context="A simple user profile card" schema={<div>
        <GeneratedContent value={profileData} hint="Add CSS styling with style prop">
    </div>} />
}
```

Render a list of profiles, with custom components:

```js
// Profile.tsx
export function Profile({ name, tag, email } : { name: string, tag: string, email: string }){
    return <>{ /* ... */ }</>;
}

// page.tsx
import Profile from './Profile';

export default async function page(){
    const profiles = [{ name: "John", tag: "@john", email: "john@gmail.com" }, { name: "Doe", tag: "@doe", email: "doe@gmail.com" }]

    return <GeneratedPage context="A list of user profiles" schema={<div>
        <GeneratedContent value={profiles} components={[ Profile ]} hint="Add CSS styling with style prop">
    </div>} />
}
```

Cache generated UI by user ID:

```js
import { SchemaNode } from 'getsyntux';

const cache: Map<number, (string | SchemaNode)[]> = new Map();
export default async function page(){
    const userID = 10;
    const values = { ... };
    
    return <GeneratedPage schema={<div><GeneratedContent values={values} /></div>}
    cache={cache.get(userID)} onGenerate={(result) => {
        cache.set(userID, result)
    }} />
}
```

### Installation

**step 1**: install via npm.

```js
$ npm i ai
$ npm i getsyntux
```

**step 2**: configure Babel.

In your project root, create a `.babelrc` file. Add `getsyntux/plugin` as a plugin.

Your `.babelrc` file:

```
{
    "presets": ["next/babel"],
    "plugins": ["getsyntux/plugin"]
}
```

*syntux* requires the Babel plugin to scan your components at compilation. This provides context for the LLM on how to use them. See the [FAQ](https://github.com/puffinsoft/syntux?tab=readme-ov-file#faq) for a more in-depth explanation.

**step 3**: configure LLM provider.

Create a file in your project, preferably `lib/syntux.ts`, and configure your provider.

This example uses Claude Sonnet 4.5, but you can use any one supported by [Vercel's AI SDK](https://github.com/vercel/ai).

```js
import { createSyntuxFactory } from "getsyntux";
import { createAnthropic } from "@ai-sdk/anthropic";

const anthropic = createAnthropic({
    apiKey: "your-api-key"
})

export const { GeneratedContent, GeneratedPage } = createSyntuxFactory({ model: anthropic("claude-sonnet-4-5") })
```

You're now ready to go! To import the components, simply do:

```js
import { GeneratedContent, GeneratedPage } from '@/lib/syntux';
```

### Components

#### GeneratedContent

```jsx
<GeneratedContent values={values} components={[ 'section', ComponentTwo ]} hint="I want the page to look like..." />
```

**Description**:

Reads the `values` provided and generates a UI using the `components` specified. If none are provided, falls back to the default list as specified in [prompt.md](https://github.com/puffinsoft/syntux/blob/master/src/prompt.md).

Allows user to specify `hint` on how to render. This hint is only applicable to this section.

**Parameters**:
- **values**: The values (object, primitive, or array) to be displayed.
- **components**: List of allowed components that LLM can use.
- **hint**: Additional custom instructions for the LLM.

#### GeneratedPage

```jsx
let cached: SchemaNode = null;

<GeneratedPage context="I want the page to look like..." schema={
    <div>
        <GeneratedContent .../>
        <GeneratedContent .../>
        <GeneratedContent .../>
    </div>
} cached={cached} onGenerate={(result: SchemaNode) => {
    cached = result;
}}>
```

**Description**:

Batches all sections to generate into a single LLM call, then hydrates the components with the response.

The `context` property allows the developer to provide custom instructions that apply to **all GeneratedContents**.

If the `cached` property is specified, or no `GeneratedContent` blocks are found, the LLM call will be skipped.

`onGenerate` will be called once the React Interface Schema has been generated, and the value can be used to cache in the future.

**Parameters**:

- **context**: Custom instructions for the LLM about the page, applicable to all components.
- **schema**: The structure of the page. Can be a mix of any type of component.
- **cached**: User provided React Interface Schema. Will skip schema generation if one is provided.
- **onGenerate**: Callback for receiving React Interface Schema after generation, to be used for caching.