# Stage 1

We’ll cover:

1. **React project setup using Vite**
2. **Basic folder & files in a React project**
3. **How those files interact**
4. **JavaScript basics used in React**
5. **How clicks work**
6. **How navigation works**

---

# 1. React Project Setup Using Vite

### Step 1: Install Node.js

Check installation:

```bash
node -v
npm -v
```

---

### Step 2: Create React App with Vite

```bash
npm create vite@latest my-react-app
```

Choose:

```
Framework: React
Variant: JavaScript
```

---

### Step 3: Go to project folder

```bash
cd my-react-app
```

---

### Step 4: Install dependencies

```bash
npm install
```

---

### Step 5: Run project

```bash
npm run dev
```

Output:

```
http://localhost:5173
```

---

# 2. Basic React Project Structure

Typical Vite React project:

```
my-react-app
│
├── node_modules
├── public
│   └── vite.svg
│
├── src
│   ├── assets
│   ├── App.jsx
│   ├── main.jsx
│   ├── App.css
│   └── index.css
│
├── index.html
├── package.json
└── vite.config.js
```

---

# 3. Purpose of Important Files

## 1️⃣ index.html

Entry HTML file.

```html
<body>
  <div id="root"></div>
  <script type="module" src="/src/main.jsx"></script>
</body>
```

Important thing:

```
<div id="root"></div>
```

React **injects the entire UI inside this div**.

---

## 2️⃣ main.jsx (Application Entry)

This starts the React application.

```javascript
import React from "react"
import ReactDOM from "react-dom/client"
import App from "./App.jsx"

ReactDOM.createRoot(document.getElementById("root")).render(
  <App />
)
```

Explanation:

```
root div → React renders App component inside it
```

Flow:

```
index.html
     ↓
main.jsx
     ↓
App.jsx
     ↓
Other Components
```

---

## 3️⃣ App.jsx (Main Component)

This is the **main UI component**.

```javascript
function App() {
  return (
    <div>
      <h1>Hello React</h1>
    </div>
  )
}

export default App
```

Think of it like:

```
Main page layout
```

---

## 4️⃣ Components (Inside src)

Example:

```
src/components/Navbar.jsx
src/components/Login.jsx
src/components/Card.jsx
```

Example:

```javascript
function Navbar() {
  return <h2>My Navbar</h2>
}

export default Navbar
```

Use inside App:

```javascript
import Navbar from "./components/Navbar"

function App() {
  return (
    <div>
      <Navbar />
    </div>
  )
}
```

---

# 4. How React Files Interact

React is **component based**.

Flow:

```
index.html
   ↓
main.jsx
   ↓
App.jsx
   ↓
Components
   ↓
UI renders
```

Example hierarchy:

```
App
 ├── Navbar
 ├── Sidebar
 └── Content
      ├── Card
      └── Button
```

Each piece = **component**

---

# 5. JavaScript Basics Used in React

React heavily uses **modern JavaScript (ES6)**.

Important concepts:

---

## 1️⃣ Arrow Functions

Normal JS:

```javascript
function add(a,b){
 return a+b
}
```

React style:

```javascript
const add = (a,b) => {
 return a+b
}
```

---

## 2️⃣ Variables

```javascript
let count = 0
const name = "Saketh"
```

Use `const` mostly in React.

---

## 3️⃣ Import / Export

Export component:

```javascript
export default Navbar
```

Import:

```javascript
import Navbar from "./Navbar"
```

---

## 4️⃣ JSX (HTML inside JavaScript)

React uses **JSX**.

Example:

```javascript
return (
  <div>
    <h1>Hello</h1>
  </div>
)
```

JSX allows:

```
HTML + JavaScript together
```

Example:

```javascript
const name = "Saketh"

return <h1>Hello {name}</h1>
```

Output:

```
Hello Saketh
```

---

## 5️⃣ State (useState)

State allows UI updates.

Example:

```javascript
import { useState } from "react"

function Counter() {

 const [count, setCount] = useState(0)

 return (
  <div>
   <h1>{count}</h1>

   <button onClick={() => setCount(count + 1)}>
    Increase
   </button>
  </div>
 )
}
```

Explanation:

```
count = state variable
setCount = function to update it
```

When state changes → **React re-renders UI**

---

# 6. How Click Events Work

React uses **event handlers**.

Example:

```javascript
function App(){

 function handleClick(){
   alert("Button clicked")
 }

 return (
   <button onClick={handleClick}>
     Click me
   </button>
 )
}
```

Flow:

```
User click
   ↓
onClick event
   ↓
handleClick()
   ↓
function executes
```

---

### Another Example (State Update)

```javascript
<button onClick={() => setCount(count + 1)}>
 Increase
</button>
```

Flow:

```
Click
 ↓
setCount()
 ↓
state updates
 ↓
React re-renders component
 ↓
UI changes
```

---

# 7. How Navigation Works in React

React uses **react-router-dom**.

Install:

```bash
npm install react-router-dom
```

---

## Router Setup

Example:

```javascript
import { BrowserRouter, Routes, Route } from "react-router-dom"
import Home from "./Home"
import About from "./About"

function App(){
 return (
  <BrowserRouter>
    <Routes>

      <Route path="/" element={<Home />} />
      <Route path="/about" element={<About />} />

    </Routes>
  </BrowserRouter>
 )
}
```

---

## Navigation Link

```javascript
import { Link } from "react-router-dom"

<Link to="/about">Go to About</Link>
```

---

## Navigation Flow

```
User clicks link
       ↓
React Router intercepts click
       ↓
URL changes
       ↓
Component changes
       ↓
Page updates without reload
```

Example:

```
/home → Home Component
/about → About Component
```

---

# 8. Complete React Mental Model

Think of React like this:

```
index.html
   ↓
main.jsx (entry)
   ↓
App.jsx (main component)
   ↓
Components
   ↓
State + Events
   ↓
UI Updates Automatically
```

---

# 9. Simple Example React App

```javascript
import { useState } from "react"

function App(){

 const [name,setName] = useState("Saketh")

 return(
  <div>

   <h1>Hello {name}</h1>

   <button onClick={()=>setName("React Developer")}>
     Change Name
   </button>

  </div>
 )
}

export default App
```

---

# 10. Most Important React Concepts

Master these first:

1️⃣ Components
2️⃣ JSX
3️⃣ Props
4️⃣ State (`useState`)
5️⃣ Events (`onClick`)
6️⃣ Lists (`map`)
7️⃣ Routing
8️⃣ Hooks

# Stage 2