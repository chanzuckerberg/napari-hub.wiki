The napari hub frontend is React based web application written in primarily
TypeScript. This guide will provide all the information you'll need to
contribute to the napari hub frontend effectively without diving too much into
the details.

## Learning Material

The frontend is built with a lot of different technologies. Below you'll find a
list of links you can check out to get familiar with our tech stack:

- [MDN Getting Started with the Web](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web)
- [web.dev Learn CSS!](https://web.dev/learn/css/)
- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [React.js Tutorial](https://reactjs.org/tutorial/tutorial.html)
- [Next.js Foundations](https://nextjs.org/learn/foundations/about-nextjs)
- [Introduction to Node.js](https://nodejs.dev/learn)

While this is a lot of reading, as long as you're familiar with HTML, CSS, and
JavaScript, you should be fine! 😃

## Editor Setup

You're free to use whatever editor or IDE you'd like, but we recommend
[VSCode](https://code.visualstudio.com). It's fast, free, and has a bunch of
extensions that are useful for web development.

A list of recommended extensions are included in
[.vscode/extensions.json](../.vscode/extensions.json), and are viewable in
VScode using the `@recommended` filter:

<details>
<summary>VScode Screenshot</summary>
<img width="530" alt="image" src="https://user-images.githubusercontent.com/2176050/161015773-66c30888-9325-4cb5-b661-2b96cd1435a6.png">
</details>

## Dev Environment Setup

Setting up the frontend dev environment is documented in the
[README](https://github.com/chanzuckerberg/napari-hub/tree/main/frontend#quick-start),
so please follow the README steps to setup your environment.

### Development Mode

Running the following command will start the napari hub in development mode:

```sh
yarn dev
```

In development mode, any changes to the source code will immediately hot refresh
the page so that you can view your changes instantly. If you're modifying
something related to state management, you may need to refresh the page manually
for the changes to pick up.

### Production Mode

To run the napari hub in production mode, you'll need to first build the
frontend and run the start command:

```sh
yarn build
yarn start
```

Running the server in production mode is great for testing issues that happen
only in production.

### Using Staging / Production API Data

For development mode, the frontend will automatically use a mock API server for
backend data. This is incredibly useful for when backend features are not yet
implemented and being built out in parallel with the frontend.

However, if you'd like the frontend to point to a different URL for the API (for
example staging or production), you can use the `API_URL` and `MOCK_SERVER`
environment variables.

For the staging API, you can use:

```sh
# Development mode
MOCK_SERVER=false API_URL=https://api.staging.napari-hub.org yarn dev

# Production Mode
yarn build
API_URL=https://api.staging.napari-hub.org yarn start
```

And for the production API, you can use:

```sh
# Development mode
MOCK_SERVER=false API_URL=https://api.napari-hub.org yarn dev

# Production Mode
yarn build
API_URL=https://api.napari-hub.org yarn start
```

## Project File Structure

### Constants

The `src/constants` directory is used for shared constants. If the module is
used for a specific feature or component, you can colocate the module with the
feature / component.

### Components

Components are stored in `src/components`. Each component should be named using `PascalCase`, and should have the following file structure:

```
src/components/
  NewComponent/
    index.ts
    NewComponent.ts
    NewComponent.test.ts // [Optional] Unit tests
    NewComponent.module.scss // [Optiona] SCSS styles
```

### Copy Strings (i18n)

- [Internationalization (i18n)](#internationalization-i18n)

Copy strings are stored in the `i18n` directory. The file structure should look like:

```
i18n/
  en/
    about.mdx
    common.json
    contact.mdx
    footer.json
    ...
  es/
    ...
  jp/
    ...
```

The `MDX` files are markdown content used for the static pages like `/faq`,
`/about`, and `/privacy`.

The JSON files contain strings that are used for titles and texts used
throughout the napari hub. Using this framework, it's also possible to add
support for different languages and take advantage of the interpolation
functionality for i18n.

Each language directory should include the same files with the same names.

### Hooks

Any shared custom hooks can be stored in `src/hooks`. Each file should have
start with `use` and be named in camel case. For example, we could use the
following name for a login hook:

```sh
touch src/hooks/useLogin.ts
```

### Pages

- [Next.js Routing](https://nextjs.org/docs/routing/introduction)

The `src/pages` directory is used to store pages on the napari hub. Every
possible URL at `https://napari-hub.org` has a corresponding page component
located in `src/pages`.

Check out the Next.js Routing docs to get a better understanding of how the file structure works.

#### MDX Pages

MDX Pages are special because instead of creating a file in `src/pages`, you
need to instead create a file in `i18n/<lang>`. For example, if you wanted to
add a new page `/example`, you would run:

```sh
# Use asterisk to create MDX file for all supported locales.
touch i18n/*/example.mdx
```

### Store

- [UI State](#ui-state)

The `src/store` directory contains code for shared UI state. This is used for
sharing data across multiple components.

### Types

The `src/types` directory is used for shared types. If the module is used for a
specific feature or component, you can colocate the module with the feature /
component.

### Utilities

The `src/utils` directory is used for shared utilities. If the module are used
for a specific feature or component, you can colocate the module with the
feature / component.

### Tests

Unit / Integration tests are usually stored next to the file they're testing, and ends with the `.test.ts` or `.test.tsx`. For example:

```
src/components/Example
  Example.tsx
  Example.test.tsx
  utils.ts
  utils.test.ts
```

## Components

Components are the building blocks of a React.js application. Components are
modular units of code that include the rendering logic for creating a UI. They
can wrap other components, allowing us to build entire UIs as a single, large
component composed of smaller components. Each page on the napari hub frontend
is a single, giant component composed of smaller components for each UI element
on the page.

Below is a screenshot of the home page, with boxes outlining where each
component is. Notice that some boxes are composed of other boxes, indicating
that these components are built using smaller components.

<details>
<summary>Component Outline</summary>
<img width="1449" alt="Frame 1" src="https://user-images.githubusercontent.com/2176050/161310990-9dc3ef9c-effc-4a99-a241-7f8345c29ff2.png">
</details>

### What is JSX?

- [Introducing JSX](https://reactjs.org/docs/introducing-jsx.html)

JSX is a Domain-Specific Language (DSL) for writing HTML-like syntax in
JavaScript, allowing us to tightly couple rendering logic with other UI logic
like event handlers, state changes, and data processing.

For example, a hello world component with JSX would look something like this:

```tsx
function Hello({ name }) {
  return <p>Hello, {name}!</p>
}

const hello = <Hello name="World" />
```

Rendering `hello` to the DOM will result in the following HTML:

```html
<p>Hello, World!</p>
```

### What are hooks?

- [Introducing Hooks](https://reactjs.org/docs/hooks-intro.html)

> Hooks are a new addition in React 16.8. They let you use state and other React features without writing a class.

Hooks are a way for us to create reusable functions of UI logic. The most common example is the `useState()` hook which is used for storing rendering state, but you can also build custom hooks for things like authentication or managing query parameters.

### Styling

Components can be styled in two ways: Tailwind CSS or SCSS.

Prefer Tailwind CSS whenever possible. If it's not possible in Tailwind, use SCSS.

#### Tailwind CSS

- [Tailwind CSS](https://tailwindcss.com/)

Tailwind CSS is a set of utility classes that can be used for styling HTML elements. Each CSS class has represents a specific CSS property and value, and can be used to build complex styled components.

For example, the following component will render blue text in a red box:

```tsx
export default function Derp() {
  return <p className="bg-red-500 text-blue-500 p-5">Hello, World!</p>
}
```

<img width="721" alt="image" src="https://user-images.githubusercontent.com/2176050/161342552-0d049c79-29dc-434a-9360-de0bf0c6bb41.png">

The class name `bg-pink-500 text-blue-500 p-5` will generate the following CSS:

```css
.bg-red-500 {
  --tw-bg-opacity: 1;
  background-color: rgba(239, 68, 68, var(--tw-bg-opacity));
}

.bg-blue-500 {
  --tw-text-opacity: 1;
  color: rgba(59, 130, 246, var(--tw-text-opacity));
}

.p-5 {
  padding: 1.25rem;
}
```

The main benefit of using Tailwind CSS is that the above classes are generated
only once, meaning that every component that uses the above CSS classes will be
reusing the same one.

This is extremely powerful because it means we don't have to worry about writing
new CSS classes with duplicate styling, we just reuse the utility classes. This
also helps with reducing the amount of CSS we send to the user's browser.

#### SCSS

- [SCSS](https://sass-lang.com/)

If Tailwind CSS does not solve a particular use case, we can use SCSS Modules for styling. SCSS is a syntax extension built on top of CSS, adding things like variables, if-statements, for-loops, dictionaries, and more.

New SCSS files can be created using the `.scss` extension:

```sh
touch src/styles.scss
```

To use this SCSS file, you'll need to add it to the `_app.tsx` file:

```ts
// src/pages/_app.tsx

import '@/styles.scss'
```

#### SCSS Modules

- [CSS Modules](https://github.com/css-modules/css-modules)

CSS Modules is an approach for generating CSS classes that are scoped and
isolated for a particular component. They're especially useful so that we don't
have to worry about polluting the CSS global scope.

SCSS can also be used with CSS Modules. To create a new SCSS module, use the `.module.scss` extension:

```sh
touch src/components/NewComponent/NewComponent.module.scss
```

**Important:** SCSS Modules should be be scoped to a particular component and
follow the above file name format.

When writing SCSS in an SCSS Module, you don't have to worry about polluting the
global CSS scope. The names are automatically generated into a hash that is
unique for the component. For example, `.newComponent` may become `.AJifajia`.

```scss
.newComponent {
  background: red;
}
```

To use SCSS modules, you'll need to import it into your component and pass it into the `className` prop:

```tsx
import styles from './NewComponent.module.scss'

export function NewComponent() {
  return <div className={styles.newComponent}>...</div>
}
```

### UI State

### Component Best Practices

#### Always use functional components

Ever since React introduced hooks in 16.8, there's no reason to use class components any more.

#### Prefer destructuring props

Reduces the usage of `props.<prop>` and looks cleaner:

```tsx
interface Props {
  prop1: boolean;
  prop2: number;
  prop3: string;
}

export function Example({ prop1, prop2, prop3 }: Props) {
  return ...;
}
```

#### Use component file structure for new components

If you're creating a new component from scratch, create a new directory in the `src/components` directory with the following file structure:

```
src/components/
  NewComponent/
    index.ts
    NewComponent.ts
    NewComponent.test.ts // [Optional] Unit tests
    NewComponent.module.scss // [Optiona] SCSS styles
```

The `index.ts` file should re-export everything in the `NewComponent.ts` file:

```ts
export * from './NewComponent'
```

The component should include an interface `Props` for the props it'll accept, and export a function with the same name as the file:

```tsx
interface Props {
  ...
}

export function NewComponent(props: Props) {
  ...
}
```

### Use `clsx` for conditional styling

Sometimes you may want to conditionally add styles to a component. For example,
in response to a prop. You can conditionally add styles using the `clsx`
library:

```tsx
import clsx from 'clsx'
import styles from './Example.module.scss'

interface Props {
  prop1: boolean
  prop2: number
}

export function Example({ prop1, prop2 }: Props) {
  return (
    <div
      className={clsx(
        'bg-red-500',
        prop1 && 'border border-blue-500',
        prop2 && styles.someClass
      )}
    >
      ...
    </div>
  )
}
```

## Internationalization (i18n)

## Testing

### Unit / Integration Tests

### Snapshot Tests

### E2E Tests

## Creating a Pull Request (PR)

### How do I create a PR?

### PR Best Practices

## Deployment and Releases

### How is my code deployed?

### When is my code released to production?

### Feature Flagging
