# 🏗️ Frontend Architecture

> Master architectural patterns and best practices for scalable frontend applications

## Table of Contents

1. [Architecture Fundamentals](#architecture-fundamentals)
2. [Application Architecture Patterns](#application-architecture-patterns)
3. [Micro-Frontends](#micro-frontends)
4. [Monorepo Architecture](#monorepo-architecture)
5. [Performance Architecture](#performance-architecture)
6. [Security Architecture](#security-architecture)
7. [Scalability Patterns](#scalability-patterns)
8. [Daily Quiz](#daily-quiz)

---

## Architecture Fundamentals

### What is Frontend Architecture?

Frontend architecture is the organization and structure of your codebase, defining how components, modules, and systems interact.

### Key Principles

1. **Separation of Concerns** - Each module has a single responsibility
2. **Modularity** - Code is organized into independent, reusable modules
3. **Scalability** - Architecture can grow without major rewrites
4. **Maintainability** - Easy to understand, modify, and debug
5. **Testability** - Components can be tested in isolation
6. **Performance** - Optimized for speed and efficiency

### Architecture Layers

```
┌─────────────────────────────────────┐
│     Presentation Layer (UI)         │
│  (Components, Pages, Layouts)       │
├─────────────────────────────────────┤
│     Business Logic Layer            │
│  (State Management, Services)       │
├─────────────────────────────────────┤
│     Data Access Layer               │
│  (API Clients, Data Fetching)       │
├─────────────────────────────────────┤
│     Infrastructure Layer            │
│  (Build Tools, Config, Utils)       │
└─────────────────────────────────────┘
```

---

## Application Architecture Patterns

### 1. MVC (Model-View-Controller)

**Intent:** Separate application into three interconnected components.

```javascript
// Model - Data and business logic
class UserModel {
  constructor() {
    this.users = [];
  }

  addUser(user) {
    this.users.push(user);
    this.notifyObservers();
  }

  getUsers() {
    return this.users;
  }

  notifyObservers() {
    this.observers.forEach((observer) => observer.update());
  }
}

// View - UI representation
class UserView {
  constructor() {
    this.container = document.getElementById("users");
  }

  render(users) {
    this.container.innerHTML = users
      .map(
        (user) => `
        <div class="user">
          <h3>${user.name}</h3>
          <p>${user.email}</p>
        </div>
      `
      )
      .join("");
  }
}

// Controller - Handles user input
class UserController {
  constructor(model, view) {
    this.model = model;
    this.view = view;

    // Listen to model changes
    this.model.observers = [
      {
        update: () => this.view.render(this.model.getUsers()),
      },
    ];
  }

  addUser(name, email) {
    this.model.addUser({ name, email });
  }
}

// Usage
const model = new UserModel();
const view = new UserView();
const controller = new UserController(model, view);
```

---

### 2. MVVM (Model-View-ViewModel)

**Intent:** Separate UI from business logic with two-way data binding.

```jsx
// Model
class TodoModel {
  constructor() {
    this.todos = [];
  }

  addTodo(text) {
    this.todos.push({
      id: Date.now(),
      text,
      completed: false,
    });
  }

  toggleTodo(id) {
    const todo = this.todos.find((t) => t.id === id);
    if (todo) {
      todo.completed = !todo.completed;
    }
  }

  getTodos() {
    return this.todos;
  }
}

// ViewModel (React with hooks)
function useTodoViewModel() {
  const [model] = useState(() => new TodoModel());
  const [todos, setTodos] = useState([]);
  const [inputValue, setInputValue] = useState("");

  const addTodo = () => {
    if (inputValue.trim()) {
      model.addTodo(inputValue);
      setTodos([...model.getTodos()]);
      setInputValue("");
    }
  };

  const toggleTodo = (id) => {
    model.toggleTodo(id);
    setTodos([...model.getTodos()]);
  };

  return {
    todos,
    inputValue,
    setInputValue,
    addTodo,
    toggleTodo,
  };
}

// View
function TodoView() {
  const vm = useTodoViewModel();

  return (
    <div>
      <input
        value={vm.inputValue}
        onChange={(e) => vm.setInputValue(e.target.value)}
        placeholder="Add todo..."
      />
      <button onClick={vm.addTodo}>Add</button>

      <ul>
        {vm.todos.map((todo) => (
          <li
            key={todo.id}
            onClick={() => vm.toggleTodo(todo.id)}
            style={{ textDecoration: todo.completed ? "line-through" : "none" }}
          >
            {todo.text}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

### 3. Clean Architecture (Layered)

```
┌─────────────────────────────────────┐
│         UI/Presentation             │
│     (React Components)              │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│      Application Logic              │
│   (Use Cases, Presenters)           │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│      Domain/Business Logic          │
│   (Entities, Business Rules)        │
└────────────┬────────────────────────┘
             │
┌────────────▼────────────────────────┐
│      Infrastructure                 │
│   (API, Database, External)         │
└─────────────────────────────────────┘
```

#### Implementation

```typescript
// Domain Layer - Pure business logic
interface User {
  id: string;
  name: string;
  email: string;
}

class UserEntity {
  constructor(public id: string, public name: string, public email: string) {}

  isValid(): boolean {
    return this.email.includes("@") && this.name.length > 0;
  }
}

// Use Cases - Application logic
interface UserRepository {
  getById(id: string): Promise<User>;
  save(user: User): Promise<void>;
}

class GetUserUseCase {
  constructor(private userRepository: UserRepository) {}

  async execute(userId: string): Promise<User> {
    const user = await this.userRepository.getById(userId);

    if (!user) {
      throw new Error("User not found");
    }

    return user;
  }
}

// Infrastructure Layer - External dependencies
class ApiUserRepository implements UserRepository {
  async getById(id: string): Promise<User> {
    const response = await fetch(`/api/users/${id}`);
    return response.json();
  }

  async save(user: User): Promise<void> {
    await fetch("/api/users", {
      method: "POST",
      body: JSON.stringify(user),
    });
  }
}

// Presentation Layer - React component
function UserProfile({ userId }: { userId: string }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const repository = new ApiUserRepository();
    const useCase = new GetUserUseCase(repository);

    useCase
      .execute(userId)
      .then(setUser)
      .finally(() => setLoading(false));
  }, [userId]);

  if (loading) return <div>Loading...</div>;
  if (!user) return <div>User not found</div>;

  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.email}</p>
    </div>
  );
}
```

---

### 4. Feature-Sliced Design

Organize code by features, not technical layers.

```
src/
├── app/                    # App-wide setup
│   ├── providers/
│   ├── routes/
│   └── store/
├── pages/                  # Page components
│   ├── home/
│   ├── profile/
│   └── settings/
├── features/               # Feature modules
│   ├── auth/
│   │   ├── api/
│   │   ├── model/
│   │   ├── ui/
│   │   └── index.ts
│   ├── todos/
│   │   ├── api/
│   │   ├── model/
│   │   ├── ui/
│   │   └── index.ts
│   └── ...
├── entities/               # Business entities
│   ├── user/
│   ├── todo/
│   └── ...
├── shared/                 # Shared utilities
│   ├── ui/                # UI kit
│   ├── lib/               # Utilities
│   └── api/               # API client
└── widgets/               # Complex UI blocks
    ├── header/
    ├── sidebar/
    └── ...
```

#### Feature Module Example

```typescript
// features/todos/api/todosApi.ts
export const todosApi = {
  async fetchTodos() {
    const response = await fetch("/api/todos");
    return response.json();
  },

  async createTodo(text: string) {
    const response = await fetch("/api/todos", {
      method: "POST",
      body: JSON.stringify({ text }),
    });
    return response.json();
  },
};

// features/todos/model/todosStore.ts
import { create } from "zustand";
import { todosApi } from "../api/todosApi";

interface TodosStore {
  todos: Todo[];
  loading: boolean;
  fetchTodos: () => Promise<void>;
  addTodo: (text: string) => Promise<void>;
}

export const useTodosStore = create<TodosStore>((set) => ({
  todos: [],
  loading: false,

  fetchTodos: async () => {
    set({ loading: true });
    const todos = await todosApi.fetchTodos();
    set({ todos, loading: false });
  },

  addTodo: async (text) => {
    const todo = await todosApi.createTodo(text);
    set((state) => ({ todos: [...state.todos, todo] }));
  },
}));

// features/todos/ui/TodoList.tsx
import { useTodosStore } from "../model/todosStore";

export function TodoList() {
  const { todos, loading, fetchTodos } = useTodosStore();

  useEffect(() => {
    fetchTodos();
  }, []);

  if (loading) return <div>Loading...</div>;

  return (
    <ul>
      {todos.map((todo) => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}

// features/todos/index.ts
export { TodoList } from "./ui/TodoList";
export { useTodosStore } from "./model/todosStore";
```

---

## Micro-Frontends

### What are Micro-Frontends?

Architectural style where a frontend app is decomposed into individual, semi-independent "microapps" working together.

### Benefits

- **Independent deployments** - Deploy features independently
- **Team autonomy** - Different teams own different features
- **Technology flexibility** - Use different frameworks per feature
- **Incremental upgrades** - Upgrade one feature at a time

### Approaches

#### 1. Build-Time Integration

```javascript
// host-app/package.json
{
  "dependencies": {
    "@company/header-mfe": "^1.0.0",
    "@company/todos-mfe": "^2.0.0"
  }
}

// host-app/src/App.jsx
import Header from '@company/header-mfe';
import Todos from '@company/todos-mfe';

function App() {
  return (
    <div>
      <Header />
      <Todos />
    </div>
  );
}
```

#### 2. Runtime Integration (Module Federation)

```javascript
// webpack.config.js (Host App)
module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: "host",
      remotes: {
        header: "header@http://localhost:3001/remoteEntry.js",
        todos: "todos@http://localhost:3002/remoteEntry.js",
      },
      shared: {
        react: { singleton: true },
        "react-dom": { singleton: true },
      },
    }),
  ],
};

// webpack.config.js (Header MFE)
module.exports = {
  plugins: [
    new ModuleFederationPlugin({
      name: "header",
      filename: "remoteEntry.js",
      exposes: {
        "./Header": "./src/Header",
      },
      shared: {
        react: { singleton: true },
        "react-dom": { singleton: true },
      },
    }),
  ],
};

// App.jsx (Host)
const Header = React.lazy(() => import("header/Header"));
const Todos = React.lazy(() => import("todos/Todos"));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <Header />
      <Todos />
    </Suspense>
  );
}
```

#### 3. iframe Integration

```html
<!-- Host App -->
<!DOCTYPE html>
<html>
  <body>
    <div id="header-container">
      <iframe src="http://localhost:3001/header" frameborder="0"></iframe>
    </div>

    <div id="content-container">
      <iframe src="http://localhost:3002/todos" frameborder="0"></iframe>
    </div>
  </body>
</html>
```

#### 4. Web Components

```javascript
// header-mfe/src/Header.js
class HeaderElement extends HTMLElement {
  connectedCallback() {
    this.innerHTML = `
      <header>
        <h1>My App</h1>
        <nav>...</nav>
      </header>
    `;
  }
}

customElements.define('app-header', HeaderElement);

// Host app
<!DOCTYPE html>
<html>
<body>
  <app-header></app-header>
  <app-todos></app-todos>

  <script src="http://localhost:3001/header.js"></script>
  <script src="http://localhost:3002/todos.js"></script>
</body>
</html>
```

### Communication Between Micro-Frontends

```javascript
// Custom Event Bus
class MicroFrontendBus {
  constructor() {
    this.listeners = new Map();
  }

  publish(event, data) {
    const customEvent = new CustomEvent(event, { detail: data });
    window.dispatchEvent(customEvent);
  }

  subscribe(event, callback) {
    const handler = (e) => callback(e.detail);

    if (!this.listeners.has(event)) {
      this.listeners.set(event, []);
    }

    this.listeners.get(event).push(handler);
    window.addEventListener(event, handler);

    return () => {
      window.removeEventListener(event, handler);
    };
  }
}

const mfeBus = new MicroFrontendBus();

// Header MFE
mfeBus.publish("user:login", { userId: 123, name: "John" });

// Todos MFE
mfeBus.subscribe("user:login", (user) => {
  console.log("User logged in:", user);
  loadUserTodos(user.userId);
});
```

---

## Monorepo Architecture

### What is a Monorepo?

A single repository containing multiple projects/packages that can be versioned and deployed independently.

### Structure

```
monorepo/
├── apps/
│   ├── web/                # Main web app
│   ├── admin/              # Admin panel
│   └── mobile/             # React Native app
├── packages/
│   ├── ui/                 # Shared UI components
│   ├── utils/              # Shared utilities
│   ├── api-client/         # API client
│   └── types/              # Shared TypeScript types
├── package.json
├── turbo.json              # Turborepo config
└── pnpm-workspace.yaml     # pnpm workspaces
```

### pnpm Workspaces Setup

```yaml
# pnpm-workspace.yaml
packages:
  - "apps/*"
  - "packages/*"
```

```json
// package.json (root)
{
  "name": "my-monorepo",
  "private": true,
  "scripts": {
    "dev": "turbo run dev",
    "build": "turbo run build",
    "test": "turbo run test"
  },
  "devDependencies": {
    "turbo": "^1.10.0"
  }
}
```

```json
// apps/web/package.json
{
  "name": "@myapp/web",
  "dependencies": {
    "@myapp/ui": "workspace:*",
    "@myapp/utils": "workspace:*",
    "react": "^18.2.0"
  }
}
```

### Turborepo Configuration

```json
// turbo.json
{
  "pipeline": {
    "build": {
      "dependsOn": ["^build"],
      "outputs": ["dist/**", ".next/**"]
    },
    "test": {
      "dependsOn": ["build"],
      "outputs": []
    },
    "dev": {
      "cache": false
    }
  }
}
```

### Shared Package Example

```typescript
// packages/ui/src/Button.tsx
import React from 'react';

export interface ButtonProps {
  children: React.ReactNode;
  onClick?: () => void;
  variant?: 'primary' | 'secondary';
}

export function Button({ children, onClick, variant = 'primary' }: ButtonProps) {
  return (
    <button className={`btn btn-${variant}`} onClick={onClick}>
      {children}
    </button>
  );
}

// packages/ui/src/index.ts
export * from './Button';
export * from './Input';
export * from './Modal';

// packages/ui/package.json
{
  "name": "@myapp/ui",
  "version": "1.0.0",
  "main": "./src/index.ts",
  "types": "./src/index.ts"
}
```

### Using Shared Packages

```tsx
// apps/web/src/pages/Home.tsx
import { Button } from "@myapp/ui";
import { formatDate } from "@myapp/utils";

export function HomePage() {
  return (
    <div>
      <h1>Welcome</h1>
      <Button variant="primary" onClick={() => console.log("Clicked")}>
        Get Started
      </Button>
      <p>Today is {formatDate(new Date())}</p>
    </div>
  );
}
```

---

## Performance Architecture

### Code Splitting Strategies

#### 1. Route-Based Splitting

```jsx
import { lazy, Suspense } from "react";
import { BrowserRouter, Routes, Route } from "react-router-dom";

// Lazy load route components
const Home = lazy(() => import("./pages/Home"));
const About = lazy(() => import("./pages/About"));
const Dashboard = lazy(() => import("./pages/Dashboard"));

function App() {
  return (
    <BrowserRouter>
      <Suspense fallback={<div>Loading...</div>}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/about" element={<About />} />
          <Route path="/dashboard" element={<Dashboard />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

#### 2. Component-Based Splitting

```jsx
// Heavy component loaded on demand
const HeavyChart = lazy(() => import("./components/HeavyChart"));

function Dashboard() {
  const [showChart, setShowChart] = useState(false);

  return (
    <div>
      <button onClick={() => setShowChart(true)}>Show Chart</button>

      {showChart && (
        <Suspense fallback={<div>Loading chart...</div>}>
          <HeavyChart />
        </Suspense>
      )}
    </div>
  );
}
```

#### 3. Library Splitting

```javascript
// webpack.config.js
module.exports = {
  optimization: {
    splitChunks: {
      chunks: "all",
      cacheGroups: {
        // Vendor libraries
        vendor: {
          test: /[\\/]node_modules[\\/]/,
          name: "vendors",
          priority: 10,
        },
        // Common code
        common: {
          minChunks: 2,
          priority: 5,
          reuseExistingChunk: true,
        },
        // React-specific
        react: {
          test: /[\\/]node_modules[\\/](react|react-dom)[\\/]/,
          name: "react",
          priority: 20,
        },
      },
    },
  },
};
```

### Resource Loading Strategies

#### Prefetching

```jsx
// Prefetch route when hovering over link
import { useEffect } from "react";

function NavigationLink({ to, children }) {
  const handleMouseEnter = () => {
    // Prefetch the route
    import(`./pages/${to}`);
  };

  return (
    <Link to={to} onMouseEnter={handleMouseEnter}>
      {children}
    </Link>
  );
}
```

#### Preloading Critical Resources

```html
<!-- index.html -->
<!DOCTYPE html>
<html>
  <head>
    <!-- Preload critical resources -->
    <link
      rel="preload"
      href="/fonts/main.woff2"
      as="font"
      type="font/woff2"
      crossorigin
    />
    <link rel="preload" href="/api/critical-data" as="fetch" crossorigin />

    <!-- DNS prefetch for external domains -->
    <link rel="dns-prefetch" href="https://api.example.com" />

    <!-- Preconnect to important origins -->
    <link rel="preconnect" href="https://fonts.googleapis.com" />
  </head>
  <body>
    <div id="root"></div>
  </body>
</html>
```

### Virtual Scrolling

```jsx
import { useVirtualizer } from "@tanstack/react-virtual";

function VirtualList({ items }) {
  const parentRef = useRef(null);

  const virtualizer = useVirtualizer({
    count: items.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 50, // Estimated item height
  });

  return (
    <div ref={parentRef} style={{ height: "600px", overflow: "auto" }}>
      <div
        style={{
          height: `${virtualizer.getTotalSize()}px`,
          width: "100%",
          position: "relative",
        }}
      >
        {virtualizer.getVirtualItems().map((virtualItem) => (
          <div
            key={virtualItem.key}
            style={{
              position: "absolute",
              top: 0,
              left: 0,
              width: "100%",
              height: `${virtualItem.size}px`,
              transform: `translateY(${virtualItem.start}px)`,
            }}
          >
            {items[virtualItem.index]}
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Image Optimization

```jsx
// Progressive Image Loading
function ProgressiveImage({ src, placeholder }) {
  const [imgSrc, setImgSrc] = useState(placeholder);
  const [isLoading, setIsLoading] = useState(true);

  useEffect(() => {
    const img = new Image();
    img.src = src;
    img.onload = () => {
      setImgSrc(src);
      setIsLoading(false);
    };
  }, [src]);

  return (
    <div style={{ position: "relative" }}>
      <img
        src={imgSrc}
        alt=""
        style={{
          filter: isLoading ? "blur(10px)" : "none",
          transition: "filter 0.3s",
        }}
      />
      {isLoading && <Spinner />}
    </div>
  );
}

// Responsive images
function ResponsiveImage({ src, alt }) {
  return (
    <picture>
      <source
        media="(max-width: 768px)"
        srcSet={`${src}-mobile.webp`}
        type="image/webp"
      />
      <source media="(max-width: 768px)" srcSet={`${src}-mobile.jpg`} />
      <source srcSet={`${src}-desktop.webp`} type="image/webp" />
      <img src={`${src}-desktop.jpg`} alt={alt} />
    </picture>
  );
}
```

---

## Security Architecture

### Authentication Architecture

```typescript
// Token management
class AuthService {
  private accessToken: string | null = null;
  private refreshToken: string | null = null;

  async login(username: string, password: string) {
    const response = await fetch("/api/auth/login", {
      method: "POST",
      body: JSON.stringify({ username, password }),
    });

    const { accessToken, refreshToken } = await response.json();

    this.setTokens(accessToken, refreshToken);
  }

  private setTokens(accessToken: string, refreshToken: string) {
    this.accessToken = accessToken;
    this.refreshToken = refreshToken;

    // Store refresh token in httpOnly cookie (server-side)
    // Never store in localStorage!
    sessionStorage.setItem("accessToken", accessToken);
  }

  async refreshAccessToken() {
    const response = await fetch("/api/auth/refresh", {
      method: "POST",
      credentials: "include", // Send cookies
    });

    const { accessToken } = await response.json();
    this.accessToken = accessToken;
    sessionStorage.setItem("accessToken", accessToken);
  }

  getAccessToken(): string | null {
    return this.accessToken || sessionStorage.getItem("accessToken");
  }

  async logout() {
    await fetch("/api/auth/logout", {
      method: "POST",
      credentials: "include",
    });

    this.accessToken = null;
    this.refreshToken = null;
    sessionStorage.removeItem("accessToken");
  }
}
```

### API Client with Security

```typescript
class SecureApiClient {
  private baseURL: string;
  private authService: AuthService;

  constructor(baseURL: string, authService: AuthService) {
    this.baseURL = baseURL;
    this.authService = authService;
  }

  async request(endpoint: string, options: RequestInit = {}) {
    const token = this.authService.getAccessToken();

    const response = await fetch(`${this.baseURL}${endpoint}`, {
      ...options,
      headers: {
        "Content-Type": "application/json",
        Authorization: token ? `Bearer ${token}` : "",
        ...options.headers,
      },
    });

    // Handle token expiration
    if (response.status === 401) {
      await this.authService.refreshAccessToken();
      return this.request(endpoint, options); // Retry
    }

    if (!response.ok) {
      throw new Error(`API Error: ${response.status}`);
    }

    return response.json();
  }

  // XSS Protection: Sanitize user input
  sanitize(input: string): string {
    const div = document.createElement("div");
    div.textContent = input;
    return div.innerHTML;
  }

  // CSRF Protection
  async securePost(endpoint: string, data: any) {
    const csrfToken = document
      .querySelector('meta[name="csrf-token"]')
      ?.getAttribute("content");

    return this.request(endpoint, {
      method: "POST",
      headers: {
        "X-CSRF-Token": csrfToken || "",
      },
      body: JSON.stringify(data),
    });
  }
}
```

### Content Security Policy

```html
<!-- index.html -->
<meta
  http-equiv="Content-Security-Policy"
  content="
    default-src 'self';
    script-src 'self' 'unsafe-inline' https://cdn.example.com;
    style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
    img-src 'self' data: https:;
    font-src 'self' https://fonts.gstatic.com;
    connect-src 'self' https://api.example.com;
    frame-ancestors 'none';
    base-uri 'self';
    form-action 'self';
  "
/>
```

### Input Validation

```typescript
// Validation schema
const userSchema = {
  email: (value: string) => {
    const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;
    if (!emailRegex.test(value)) {
      throw new Error("Invalid email format");
    }
  },

  password: (value: string) => {
    if (value.length < 8) {
      throw new Error("Password must be at least 8 characters");
    }
    if (!/[A-Z]/.test(value)) {
      throw new Error("Password must contain uppercase letter");
    }
    if (!/[a-z]/.test(value)) {
      throw new Error("Password must contain lowercase letter");
    }
    if (!/[0-9]/.test(value)) {
      throw new Error("Password must contain number");
    }
  },

  username: (value: string) => {
    if (value.length < 3 || value.length > 20) {
      throw new Error("Username must be 3-20 characters");
    }
    if (!/^[a-zA-Z0-9_]+$/.test(value)) {
      throw new Error(
        "Username can only contain letters, numbers, and underscores"
      );
    }
  },
};

function validateInput<T>(data: T, schema: Record<keyof T, Function>): void {
  for (const [key, validator] of Object.entries(schema)) {
    validator(data[key as keyof T]);
  }
}
```

---

## Scalability Patterns

### State Management at Scale

```typescript
// Domain-based state slices
import { create } from "zustand";
import { devtools } from "zustand/middleware";

// Users slice
interface UsersState {
  users: User[];
  loading: boolean;
  error: string | null;
  fetchUsers: () => Promise<void>;
}

const useUsersStore = create<UsersState>()(
  devtools(
    (set) => ({
      users: [],
      loading: false,
      error: null,

      fetchUsers: async () => {
        set({ loading: true, error: null });
        try {
          const users = await api.fetchUsers();
          set({ users, loading: false });
        } catch (error) {
          set({ error: error.message, loading: false });
        }
      },
    }),
    { name: "users" }
  )
);

// Combine multiple stores
function useAppState() {
  const users = useUsersStore();
  const todos = useTodosStore();
  const auth = useAuthStore();

  return { users, todos, auth };
}
```

### Caching Strategy

```typescript
// Multi-layer cache
class CacheManager {
  private memoryCache = new Map<string, any>();
  private storageCache = localStorage;
  private maxMemorySize = 50; // Max items in memory

  async get(key: string): Promise<any> {
    // 1. Check memory cache (fastest)
    if (this.memoryCache.has(key)) {
      return this.memoryCache.get(key);
    }

    // 2. Check localStorage
    const stored = this.storageCache.getItem(key);
    if (stored) {
      const data = JSON.parse(stored);

      // Check expiration
      if (data.expires > Date.now()) {
        this.memoryCache.set(key, data.value);
        return data.value;
      }
    }

    return null;
  }

  set(key: string, value: any, ttl: number = 5 * 60 * 1000) {
    const data = {
      value,
      expires: Date.now() + ttl,
    };

    // Add to memory cache
    if (this.memoryCache.size >= this.maxMemorySize) {
      // Remove oldest entry
      const firstKey = this.memoryCache.keys().next().value;
      this.memoryCache.delete(firstKey);
    }
    this.memoryCache.set(key, value);

    // Add to localStorage
    this.storageCache.setItem(key, JSON.stringify(data));
  }

  clear() {
    this.memoryCache.clear();
    this.storageCache.clear();
  }
}

// Usage with API
const cache = new CacheManager();

async function fetchUserWithCache(userId: string) {
  const cacheKey = `user:${userId}`;

  // Try cache first
  const cached = await cache.get(cacheKey);
  if (cached) {
    return cached;
  }

  // Fetch from API
  const user = await api.fetchUser(userId);

  // Cache for 5 minutes
  cache.set(cacheKey, user, 5 * 60 * 1000);

  return user;
}
```

### Error Boundary Architecture

```tsx
// Global error boundary
import { Component, ErrorInfo, ReactNode } from "react";

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
  onError?: (error: Error, errorInfo: ErrorInfo) => void;
}

interface State {
  hasError: boolean;
  error: Error | null;
}

class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: ErrorInfo) {
    // Log to error reporting service
    console.error("Error caught by boundary:", error, errorInfo);

    // Send to monitoring service (Sentry, etc.)
    this.props.onError?.(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return (
        this.props.fallback || (
          <div>
            <h1>Something went wrong</h1>
            <pre>{this.state.error?.message}</pre>
          </div>
        )
      );
    }

    return this.props.children;
  }
}

// Usage
function App() {
  return (
    <ErrorBoundary onError={(error) => logToSentry(error)}>
      <Router>
        <ErrorBoundary fallback={<RouteError />}>
          <Routes />
        </ErrorBoundary>
      </Router>
    </ErrorBoundary>
  );
}
```

---

## Daily Quiz

### Quiz 1: Architecture Patterns

**Question 1:** What's the main difference between MVC and MVVM?

<details>
<summary>Answer</summary>

- **MVC**: Controller mediates between View and Model. One-way data flow.
- **MVVM**: ViewModel provides two-way data binding between View and Model. View directly binds to ViewModel.

MVVM is more suitable for modern reactive frameworks like React, Vue, Angular.

</details>

**Question 2:** When should you use Clean Architecture?

<details>
<summary>Answer</summary>

Use Clean Architecture when:

- Application has complex business logic
- Need to support multiple platforms/interfaces
- Want to make testing easier
- Planning for long-term maintainability
- Need to isolate external dependencies

Not needed for:

- Simple CRUD applications
- Prototypes or MVPs
- Small applications with minimal business logic
</details>

### Quiz 2: Micro-Frontends

**Question 3:** What are the pros and cons of Module Federation vs iframe integration?

<details>
<summary>Answer</summary>

**Module Federation:**

- ✅ Shared dependencies (smaller bundle)
- ✅ Seamless integration
- ✅ Shared state possible
- ❌ Complex setup
- ❌ Framework coupling

**iframe:**

- ✅ Complete isolation
- ✅ Technology agnostic
- ✅ Simple to implement
- ❌ Larger bundle sizes
- ❌ Communication complexity
- ❌ SEO challenges
</details>

### Quiz 3: Performance

**Question 4:** Explain the difference between prefetch and preload.

<details>
<summary>Answer</summary>

**Preload** (`<link rel="preload">`):

- High priority
- Loads resources needed for current page
- Browser MUST download
- Example: Critical fonts, hero images

**Prefetch** (`<link rel="prefetch">`):

- Low priority
- Loads resources for future navigation
- Browser MAY download (when idle)
- Example: Next page resources

```html
<!-- Preload: Current page -->
<link rel="preload" href="critical.css" as="style" />

<!-- Prefetch: Future page -->
<link rel="prefetch" href="next-page.js" />
```

</details>

**Question 5:** What is virtual scrolling and when should you use it?

<details>
<summary>Answer</summary>

**Virtual Scrolling**: Renders only visible items in a list, dramatically improving performance for large datasets.

**When to use:**

- Lists with 1000+ items
- Complex list items (heavy DOM)
- Infinite scroll scenarios
- Tables with many rows

**Trade-offs:**

- Added complexity
- Need to know item heights
- Accessibility considerations
- Library dependency

Example: Rendering 10,000 items - virtual scrolling renders only ~20 visible items at a time.

</details>

---

## Practice Projects

### Project 1: Micro-Frontend Application

Build a multi-app system using Module Federation:

- Shell app (host)
- Header micro-frontend
- Products micro-frontend
- Cart micro-frontend
- Shared state management

### Project 2: Monorepo Setup

Create a monorepo with:

- Multiple apps (web, admin, mobile)
- Shared component library
- Shared utilities package
- Turborepo for caching
- Automated testing and deployment

### Project 3: Performance-Optimized Dashboard

Build a dashboard with:

- Virtual scrolling for large tables
- Code splitting for routes
- Image optimization
- Service worker for caching
- Real-time performance monitoring

### Project 4: Secure Authentication System

Implement:

- JWT-based authentication
- Refresh token rotation
- CSRF protection
- XSS prevention
- Rate limiting
- Security headers

---

**Previous:** [← Design Systems](../04-design-systems/README.md) | **Next:** [Frontend Deep Dive →](../06-frontend-deep-dive/README.md)
