The napari hub frontend is React based web application written in primarily TypeScript. This guide will provide all the information you'll need to contribute to the napari hub frontend effectively without diving too much into the details.

## Learning Material

The frontend is built with a lot of different technologies. Below you'll find a list of links you can check out to get familiar with our tech stack:

- [MDN Getting Started with the Web](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web)
- [web.dev Learn CSS!](https://web.dev/learn/css/)
- [MDN JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [React.js Tutorial](https://reactjs.org/tutorial/tutorial.html)
- [Next.js Foundations](https://nextjs.org/learn/foundations/about-nextjs)
- [Introduction to Node.js](https://nodejs.dev/learn)

While this is a lot of reading, as long as you're familiar with HTML, CSS, and JavaScript, you should be fine! 😃 

## Editor Setup

You're free to use whatever editor or IDE you'd like, but we recommend [VSCode](https://code.visualstudio.com). It's fast, free, and has a bunch of extensions that are useful for web development.

A list of recommended extensions are included in [.vscode/extensions.json](../.vscode/extensions.json), and are viewable in VScode using the `@recommended` filter:

<img width="530" alt="image" src="https://user-images.githubusercontent.com/2176050/161015773-66c30888-9325-4cb5-b661-2b96cd1435a6.png">

## Dev Environment Setup

Setting up the frontend dev environment is documented in the [README](https://github.com/chanzuckerberg/napari-hub/tree/main/frontend#quick-start), so please follow the README steps to setup your environment.

### Development Mode

Running the following command will start the napari hub in development mode:

```sh
yarn dev
```

In development mode, any changes to the source code will immediately hot refresh the page so that you can view your changes instantly. If you're modifying something related to state management, you may need to refresh the page manually for the changes to pick up.

### Production Mode

To run the napari hub in production mode, you'll need to first build the frontend and run the start command:

```sh
yarn build
yarn start
```

Running the server in production mode is great for testing issues that happen only in production.

### Using Staging / Production API Data

For development mode, the frontend will automatically use a mock API server for backend data. This is incredibly useful for when backend features are not yet implemented and being built out in parallel with the frontend.

However, if you'd like the frontend to point to a different URL for the API (for example staging or production), you can use the `API_URL` and `MOCK_SERVER` environment variables.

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

## Creating Components

### What is JSX?

### What are hooks?

### How to organize components?

### How to organize copy strings? (I18n)

### Component Best Practices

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