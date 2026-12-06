# bgchanger Project Source Code

## `README.md` (`README.md`)

```md
# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Oxc](https://oxc.rs)
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/)

## React Compiler

The React Compiler is not enabled on this template because of its impact on dev & build performances. To add it, see [this documentation](https://react.dev/learn/react-compiler/installation).

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
```

## `package.json` (`package.json`)

```json
{
  "name": "bgchanger",
  "private": true,
  "version": "0.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "lint": "eslint .",
    "preview": "vite preview"
  },
  "dependencies": {
    "@tailwindcss/vite": "^4.3.0",
    "react": "^19.2.6",
    "react-dom": "^19.2.6",
    "tailwindcss": "^4.3.0"
  },
  "devDependencies": {
    "@eslint/js": "^10.0.1",
    "@types/react": "^19.2.14",
    "@types/react-dom": "^19.2.3",
    "@vitejs/plugin-react": "^6.0.1",
    "eslint": "^10.3.0",
    "eslint-plugin-react-hooks": "^7.1.1",
    "eslint-plugin-react-refresh": "^0.5.2",
    "globals": "^17.6.0",
    "vite": "^8.0.12"
  }
}
```

## `vite.config.js` (`vite.config.js`)

```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'
import tailwindcss from '@tailwindcss/vite'

// https://vite.dev/config/
export default defineConfig({
  plugins: [ tailwindcss(),react()],
  
})
```

## `eslint.config.js` (`eslint.config.js`)

```js
import js from '@eslint/js'
import globals from 'globals'
import reactHooks from 'eslint-plugin-react-hooks'
import reactRefresh from 'eslint-plugin-react-refresh'
import { defineConfig, globalIgnores } from 'eslint/config'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{js,jsx}'],
    extends: [
      js.configs.recommended,
      reactHooks.configs.flat.recommended,
      reactRefresh.configs.vite,
    ],
    languageOptions: {
      globals: globals.browser,
      parserOptions: { ecmaFeatures: { jsx: true } },
    },
  },
])
```

## `index.html` (`index.html`)

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>bgchanger</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

## `src/App.jsx` (`src/App.jsx`)

```jsx
import { useState } from 'react'
import "./index.css"
const colors = {
    red: "bg-red-500",
    yellow: "bg-yellow-500",
    green: "bg-green-500",
    blue: "bg-blue-500"
}

function App() {
  const [bcolor, setBgcolor] = useState("bg-green-500");

  return (
    <>
      <div className={`m-0 p-0 flex h-screen w-screen ${bcolor}`}>
        <div className="m-auto p-3 bg-white rounded-lg">
            
                {Object.keys(colors).map((color) => (      
                    <button
                        // key={color}
                        className={`m-1 p-2 ${colors[color]} rounded-lg text-white`}
                        
                        onClick={() => setBgcolor(colors[color])}
                    >
                        {color}
                    </button>
                ))}
            
        </div>
        </div>

    </>
  )
}

export default App
```

## `src/index.css` (`src/index.css`)

```css
@import "tailwindcss";
```

## `src/main.jsx` (`src/main.jsx`)

```jsx
import { StrictMode } from 'react'// strict mode is a tool for highlighting potential problems in an application. Like Fragment, StrictMode does not render any visible UI. It activates additional checks and warnings for its descendants.
// StrictMode checks are run in development mode only; they do not impact the production build.
//  fragment is a common pattern in React that lets you group a list of children without adding extra nodes to the DOM. It is useful when you want to return multiple elements from a component's render method without wrapping them in an additional DOM element like a div.
import { createRoot } from 'react-dom/client' // createRoot is a method provided by ReactDOM that creates a root for rendering a React application. It is used to initialize the rendering process and manage the lifecycle of the React components within that root.
import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>//* we are using it here for only development mode in production mode it will not be used and it will not impact the production build. as it load page twice on every render and state changes and compare both versions to find inconsistencies. in development mode to check for any potential problems in the application. 
    <App />
  </StrictMode>,
)
```

## `src/components/Background.jsx` (`src/components/Background.jsx`)

```jsx
import React from "react";


export default Background;
```

## `src/components/Buttonbox.jsx` (`src/components/Buttonbox.jsx`)

```jsx
import React from "react";
```

## Verification

Included files:

- `README.md`
- `package.json`
- `vite.config.js`
- `eslint.config.js`
- `index.html`
- `src/App.jsx`
- `src/index.css`
- `src/main.jsx`
- `src/components/Background.jsx`
- `src/components/Buttonbox.jsx`

Excluded: `node_modules/`, `.git/`, `.gitignore`, `package-lock.json` (generated dependency lockfile), build output, cache files, temporary files, and `CODE.md` itself.
