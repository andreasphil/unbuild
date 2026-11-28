# Unbuild 🪴

**A template for build- and bundle-free web apps**

- ✌️ [Vue](https://vuejs.org) support with templates and the Composition API
- 🚀 Works with any static file server, no package manager or build process required
- 📦 Import external ESM and CSS dependencies from CDNs via [Import Maps](https://github.com/WICG/import-maps)
- 🌍 Use The Platform™---relies on established or polyfillable standards

## Installation

Fetch the template into a new project folder using [`giget`](https://github.com/unjs/giget):

```sh
pnpx giget@latest gh:andreasphil/unbuild <project name>
```

## Usage

Unbuild lets you enjoy many of the conveniences of modern SPA development with (almost) none of the complexity.

It's optimized for prototyping and small side projects, where simplicity and ease of development keep things fun. The problems complex toolchains solve, such as automated testing, enforcing code style, and highly optimized production code, aren't as big of a concern there.

To run the project, serve the folder with any static file server, since JavaScript modules don't work over the file protocol. If you use a router such as [`vue-router`](https://router.vuejs.org), pick a server that routes non-file requests to `index.html`.

### Files & folders

| Name                         | Notes                                                                                                                                                                                                |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `public/`                    | Keep static assets such as favicons and images here.                                                                                                                                                 |
| `scripts/`                   | For application scripts. `index.html` imports `app.js`, which is the entrypoint for the application.                                                                                                 |
| `style/`                     | For stylesheets. `index.html` imports `style.css`, which is the entrypoint for the application.                                                                                                      |
| `common/`                    | If you want to keep dependencies locally rather than serving them from a CDN, put them here.                                                                                                         |
| `index.html`                 | Entrypoint to the SPA. Use the [import map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Modules#importing_modules_using_import_maps) to declare external dependencies and aliases. |
| `manifest.json`              | PWA manifest                                                                                                                                                                                         |
| `tsconfig.json`              | Enables minimal editor support such as aliases and automatic type checking.                                                                                                                          |
| `LICENSE.md` and `README.md` | Replace these with your stuff.                                                                                                                                                                       |

### Tips

Unbuild aims to make this folder servable by any static file server without additional configuration.

This means:

- Project files use only features natively supported by modern web browsers---no bundling, transpiling, non-standard file formats, or language extensions.
- Support tools can help during development, but they aren't required to run, maintain, or modify the project.

Most "modern" web development workflows aren't designed for this approach. They often assume a Node environment and TypeScript. For example, importing dependencies from a CDN and linking them via import maps in `index.html` works perfectly fine in the browser, but may cause errors and missing autocompletions in editors.

Luckily, there are a few tricks to improve this experience:

- **Editor:** I recommend [Zed](https://zed.dev), because it includes linting and formatting out of the box. If you use the `html` helper from [lib.js](./scripts/lib.js), Zed provides highlighting for templates. I also prefer the [oxc](https://github.com/oxc-project/oxc-zed) extension to the default formatter and linter.

- **Dependencies:** The most convenient way to use external dependencies is to link them in the import map in `index.html` from a CDN such as [esm.sh](https://esm.sh). This gives you access to virtually any Node module as well as code hosted on GitHub. Alternatively, drop them in `common/` if they're simple and don't change often.

- **Aliases:** You can simplify local imports by mapping certain paths to aliases in the import map. Remember to also add the `paths` compiler option in `tsconfig.json` to get autocompletions in your editor.

- **Autocompletions:** Node-based language tools don't support autocompletions based on import maps and URL imports. If you vendor your dependencies, your editor should be able to make sense of them and provide completions.

- **Type checking:** `// @ts-check` or a [`tsconfig.json`](./tsconfig.json) in combination with JSDoc comments can do basic type checking. Learn more in [TypeScript, Minus TypeScript on CSS-Tricks](https://css-tricks.com/typescript-minus-typescript/).

- **Deployment:** No `node_modules` or build process means you can literally drop your project folder on any static file server, and your app is ready.

- **Testing:** If you want to add unit tests, use the [Node test runner](https://nodejs.org/api/test.html). It's lightweight and needs no setup or dependencies beyond Node.

### Scaling up

As your project grows in complexity, you may find that skipping building and bundling entirely becomes more and more cumbersome. Fortunately, Unbuild's project layout is Vite- and TypeScript-friendly, so you can add both when needed. To get started:

```bash
# Add a basic package.json
pnpm init --bare

# Install dev dependencies
pnpm install -D vite typescript

# Install project dependencies, for example the defaults otherwise vendored in common/
pnpm install vue htm github:andreasphil/design-system
```

Replace all imports from `common/` with the package name. Remove the `public` prefix from all references to assets in `public/` (Vite serves these from `/`). Now you should be good to go:

```bash
# Run the Vite dev server
pnpm vite
```

Optionally, add the following minimal Vite config. This should turn off all automatic code modifications, like transpiling. It also suppresses some warnings that Vue prints to the console when used without the Vue plugin:

```ts
import { defineConfig } from "vite";

export default defineConfig({
  build: {
    target: "esnext",
  },
  resolve: {
    alias: {
      vue: "vue/dist/vue.runtime.esm-browser.prod.js",
    },
  },
});
```

This way, your setup stays fairly close to web standards. The lightweight build process improves TypeScript support, dependency management, and output performance.

See [Tasks](https://github.com/andreasphil/tasks) for an example of a project that follows this approach.

### Deployment

Deployment should work out of the box when you link the repository to a project on [Netlify](https://netlify.com) or deploy to GitHub Pages.

## Credits

- Open source packages in [common](./common)

Thanks 🙏
