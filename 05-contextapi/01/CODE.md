# 01 Project Source Code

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
  "name": "01",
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
    "@tailwindcss/vite": "^4.3.1",
    "react": "^19.2.6",
    "react-dom": "^19.2.6",
    "tailwindcss": "^4.3.1"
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
  plugins: [tailwindcss(),react(),],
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
    <title>01</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>
```

## `App.css` (`src/App.css`)

```css
@import "tailwindcss";
```

## `App.jsx` (`src/App.jsx`)

```jsx
import { useState } from 'react'
import './App.css'
import UserContextProvider from './context/UserContextProvider'
import Login from './components/Login'
import Profile from './components/Profile'

function App() {
 
  return (
    <>
     <UserContextProvider>
        <Login />
        <Profile />
     </UserContextProvider>
    </>
  )
}

export default App
```

## `Login.jsx` (`src/components/Login.jsx`)

```jsx
import {React, useState, useContext} from 'react'
import { UserContext } from '../context/Usercontext'

function Login() {
    const[username,setUsername]=useState('')
    const [password,setPassword]=useState('')

    const {setUser}=useContext(UserContext)

    const handleSubmit=(e)=>{
        e.preventDefault()//it does: 1. Prevents the default action of the form submission, which is to reload the page. This allows us to handle the form submission using JavaScript without causing a page refresh.
        // Handle login logic here
        setUser({ username,password })
    }
    return (
        <div>
            <div>Login</div>
            <input type='text' placeholder='username' value={username} onChange={(e) => setUsername(e.target.value)}/>
            <input type='password' placeholder='password' value={password} onChange={(e) => setPassword(e.target.value)}/>
            <button onClick={handleSubmit}>Submit</button>
        </div>
    )
}

export default Login
```

## `Profile.jsx` (`src/components/Profile.jsx`)

```jsx
import { useContext } from 'react'
import React from 'react'
import { UserContext } from '../context/Usercontext'

function Profile() {
    const { user } = useContext(UserContext)

    if (!user) {
        return <div>Please login to view your profile.</div>
    }

    return (
        <div>
            <h2>Profile</h2>
            <p>Username: {user.username}</p>
            <p>Password: {user.password}</p>
        </div>
    )
}

export default Profile
```

## `UserContext.js` (`src/context/UserContext.js`)

```js
import {react, createContext} from 'react';

export const UserContext = createContext();
//it does: 1. create a context object that can be used to share data across components without passing props down manually at every level.
//2. It provides a way to manage and access global state in a React application, making it easier to share data and functionality across components without the need for prop drilling.

{/* <UserContext.Provider value={{name: 'John', age: 30}}> // The value prop is used to provide the data that will be accessible to all components that are contained within this context. In this case, we are providing an object with name and age properties. */}
{/*  <YourComponent />
     <YourComponent />
     <YourComponent />
    </UserContext.Provider> */}
```

## `UserContextProvider.jsx` (`src/context/UserContextProvider.jsx`)

```jsx
import {React, useState} from "react";
import { UserContext } from "./Usercontext";

const UserContextProvider = ({ children }) => {
    const [user,setUser]=useState('')
    return (
        <UserContext.Provider value={{user,setUser}}>
            {children}
        </UserContext.Provider>
    )
}

export default UserContextProvider;
```

## `index.css` (`src/index.css`)

```css
@import "tailwindcss";
```

## `main.jsx` (`src/main.jsx`)

```jsx
import { StrictMode } from 'react'
import { createRoot } from 'react-dom/client'
import './index.css'
import App from './App.jsx'

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <App />
  </StrictMode>,
)
```

