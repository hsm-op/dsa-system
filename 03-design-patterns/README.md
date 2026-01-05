# 🎨 Design Patterns in Frontend Development

> Master classical and modern design patterns for scalable frontend applications

## Table of Contents

1. [Creational Patterns](#creational-patterns)
2. [Structural Patterns](#structural-patterns)
3. [Behavioral Patterns](#behavioral-patterns)
4. [Frontend-Specific Patterns](#frontend-specific-patterns)
5. [Framework Patterns](#framework-patterns)
6. [State Management Patterns](#state-management-patterns)
7. [Daily Quiz](#daily-quiz)

---

## Creational Patterns

### 1. Singleton Pattern

**Intent:** Ensure a class has only one instance and provide a global point of access to it.

**Use Cases:** Configuration managers, logging, caching, connection pools

#### JavaScript Implementation

```javascript
class ConfigManager {
  static instance = null;

  constructor() {
    if (ConfigManager.instance) {
      return ConfigManager.instance;
    }

    this.config = {};
    ConfigManager.instance = this;
  }

  set(key, value) {
    this.config[key] = value;
  }

  get(key) {
    return this.config[key];
  }
}

// Usage
const config1 = new ConfigManager();
const config2 = new ConfigManager();
console.log(config1 === config2); // true

// Modern ES6 Module Pattern (Better Singleton)
// config.js
const config = {
  apiUrl: "https://api.example.com",
  timeout: 5000,
};

export default config;
```

#### React Implementation

```jsx
// API Service Singleton
class ApiService {
  static instance = null;

  constructor() {
    if (ApiService.instance) {
      return ApiService.instance;
    }

    this.baseURL = process.env.REACT_APP_API_URL;
    this.token = null;
    ApiService.instance = this;
  }

  setToken(token) {
    this.token = token;
  }

  async get(endpoint) {
    const response = await fetch(`${this.baseURL}${endpoint}`, {
      headers: {
        Authorization: `Bearer ${this.token}`,
      },
    });
    return response.json();
  }
}

const apiService = new ApiService();
export default apiService;

// Usage in component
import apiService from "./ApiService";

function UserProfile() {
  const [user, setUser] = useState(null);

  useEffect(() => {
    apiService.get("/user/profile").then((data) => setUser(data));
  }, []);

  return <div>{user?.name}</div>;
}
```

---

### 2. Factory Pattern

**Intent:** Create objects without specifying the exact class to create.

**Use Cases:** Creating different types of UI components, form validators, HTTP clients

```javascript
// Abstract Factory for UI Components
class Button {
  render() {
    throw new Error("Must implement render method");
  }
}

class MaterialButton extends Button {
  render() {
    return '<button class="material-btn">Click</button>';
  }
}

class BootstrapButton extends Button {
  render() {
    return '<button class="btn btn-primary">Click</button>';
  }
}

class TailwindButton extends Button {
  render() {
    return '<button class="bg-blue-500 px-4 py-2">Click</button>';
  }
}

class ButtonFactory {
  static create(type) {
    switch (type) {
      case "material":
        return new MaterialButton();
      case "bootstrap":
        return new BootstrapButton();
      case "tailwind":
        return new TailwindButton();
      default:
        throw new Error("Unknown button type");
    }
  }
}

// Usage
const button = ButtonFactory.create("material");
console.log(button.render());
```

#### React Component Factory

```jsx
// Component Factory Pattern
const componentFactory = {
  text: (props) => <input type="text" {...props} />,
  email: (props) => <input type="email" {...props} />,
  select: (props) => (
    <select {...props}>
      {props.options.map((opt) => (
        <option key={opt.value} value={opt.value}>
          {opt.label}
        </option>
      ))}
    </select>
  ),
  checkbox: (props) => <input type="checkbox" {...props} />,
  textarea: (props) => <textarea {...props} />,
};

function FormField({ type, ...props }) {
  const Component = componentFactory[type];

  if (!Component) {
    console.error(`Unknown field type: ${type}`);
    return null;
  }

  return (
    <div className="form-field">
      <label>{props.label}</label>
      <Component {...props} />
    </div>
  );
}

// Usage
function MyForm() {
  return (
    <form>
      <FormField type="text" label="Name" name="name" />
      <FormField type="email" label="Email" name="email" />
      <FormField
        type="select"
        label="Country"
        name="country"
        options={[
          { value: "us", label: "USA" },
          { value: "uk", label: "UK" },
        ]}
      />
    </form>
  );
}
```

---

### 3. Builder Pattern

**Intent:** Construct complex objects step by step.

**Use Cases:** Building complex forms, query builders, component configurations

```javascript
class QueryBuilder {
  constructor() {
    this.query = {
      select: [],
      from: "",
      where: [],
      orderBy: [],
      limit: null,
    };
  }

  select(...fields) {
    this.query.select.push(...fields);
    return this; // Chaining
  }

  from(table) {
    this.query.from = table;
    return this;
  }

  where(condition) {
    this.query.where.push(condition);
    return this;
  }

  orderBy(field, direction = "ASC") {
    this.query.orderBy.push({ field, direction });
    return this;
  }

  limit(count) {
    this.query.limit = count;
    return this;
  }

  build() {
    let sql = `SELECT ${this.query.select.join(", ")} FROM ${this.query.from}`;

    if (this.query.where.length > 0) {
      sql += ` WHERE ${this.query.where.join(" AND ")}`;
    }

    if (this.query.orderBy.length > 0) {
      sql += ` ORDER BY ${this.query.orderBy
        .map((o) => `${o.field} ${o.direction}`)
        .join(", ")}`;
    }

    if (this.query.limit) {
      sql += ` LIMIT ${this.query.limit}`;
    }

    return sql;
  }
}

// Usage
const query = new QueryBuilder()
  .select("id", "name", "email")
  .from("users")
  .where("age > 18")
  .where('status = "active"')
  .orderBy("created_at", "DESC")
  .limit(10)
  .build();

console.log(query);
// SELECT id, name, email FROM users WHERE age > 18 AND status = "active" ORDER BY created_at DESC LIMIT 10
```

#### Form Builder Pattern

```jsx
class FormBuilder {
  constructor() {
    this.fields = [];
    this.validation = {};
    this.initialValues = {};
  }

  addField(name, type, config = {}) {
    this.fields.push({ name, type, ...config });
    if (config.initialValue) {
      this.initialValues[name] = config.initialValue;
    }
    return this;
  }

  addValidation(name, rules) {
    this.validation[name] = rules;
    return this;
  }

  build() {
    return {
      fields: this.fields,
      validation: this.validation,
      initialValues: this.initialValues,
    };
  }
}

// Usage
function DynamicForm() {
  const formConfig = new FormBuilder()
    .addField("username", "text", {
      label: "Username",
      placeholder: "Enter username",
      initialValue: "",
    })
    .addValidation("username", { required: true, minLength: 3 })
    .addField("email", "email", { label: "Email" })
    .addValidation("email", { required: true, email: true })
    .addField("age", "number", { label: "Age", min: 18 })
    .build();

  const [formData, setFormData] = useState(formConfig.initialValues);

  return (
    <form>
      {formConfig.fields.map((field) => (
        <FormField
          key={field.name}
          {...field}
          value={formData[field.name]}
          onChange={(e) =>
            setFormData({
              ...formData,
              [field.name]: e.target.value,
            })
          }
        />
      ))}
    </form>
  );
}
```

---

## Structural Patterns

### 4. Adapter Pattern

**Intent:** Convert the interface of a class into another interface clients expect.

**Use Cases:** API integrations, third-party library wrappers, data format conversions

```javascript
// Old API
class OldUserAPI {
  getUser(id) {
    return {
      user_id: id,
      user_name: "John",
      user_email: "john@example.com",
    };
  }
}

// New expected interface
class NewUserAPI {
  getUserById(id) {
    return {
      id: id,
      name: "John",
      email: "john@example.com",
    };
  }
}

// Adapter
class UserAPIAdapter {
  constructor(oldAPI) {
    this.oldAPI = oldAPI;
  }

  getUserById(id) {
    const oldData = this.oldAPI.getUser(id);
    return {
      id: oldData.user_id,
      name: oldData.user_name,
      email: oldData.user_email,
    };
  }
}

// Usage
const oldAPI = new OldUserAPI();
const adapter = new UserAPIAdapter(oldAPI);
const user = adapter.getUserById(1); // Returns new format
```

#### React Adapter for Multiple State Management Libraries

```jsx
// Adapter for different state management libraries
class StateAdapter {
  constructor(store) {
    this.store = store;
    this.type = this.detectStoreType(store);
  }

  detectStoreType(store) {
    if (store.getState && store.dispatch) return "redux";
    if (store.subscribe && store.publish) return "pubsub";
    if (store.state && store.setState) return "mobx";
    return "unknown";
  }

  getState(path) {
    switch (this.type) {
      case "redux":
        const state = this.store.getState();
        return path.split(".").reduce((obj, key) => obj[key], state);
      case "mobx":
        return this.store.state[path];
      default:
        return null;
    }
  }

  dispatch(action) {
    switch (this.type) {
      case "redux":
        this.store.dispatch(action);
        break;
      case "pubsub":
        this.store.publish(action.type, action.payload);
        break;
      case "mobx":
        this.store.setState(action.payload);
        break;
    }
  }
}
```

---

### 5. Decorator Pattern

**Intent:** Add new functionality to objects dynamically without altering their structure.

**Use Cases:** Adding features to components, logging, caching, authentication

```javascript
// Base Component
class Coffee {
  cost() {
    return 5;
  }

  description() {
    return "Coffee";
  }
}

// Decorators
class MilkDecorator {
  constructor(coffee) {
    this.coffee = coffee;
  }

  cost() {
    return this.coffee.cost() + 2;
  }

  description() {
    return this.coffee.description() + ", Milk";
  }
}

class SugarDecorator {
  constructor(coffee) {
    this.coffee = coffee;
  }

  cost() {
    return this.coffee.cost() + 1;
  }

  description() {
    return this.coffee.description() + ", Sugar";
  }
}

// Usage
let myCoffee = new Coffee();
myCoffee = new MilkDecorator(myCoffee);
myCoffee = new SugarDecorator(myCoffee);

console.log(myCoffee.description()); // "Coffee, Milk, Sugar"
console.log(myCoffee.cost()); // 8
```

#### Higher-Order Component (HOC) - React Decorator

```jsx
// withAuth HOC (Decorator)
function withAuth(Component) {
  return function AuthenticatedComponent(props) {
    const [isAuthenticated, setIsAuthenticated] = useState(false);
    const [loading, setLoading] = useState(true);

    useEffect(() => {
      checkAuth().then((auth) => {
        setIsAuthenticated(auth);
        setLoading(false);
      });
    }, []);

    if (loading) return <div>Loading...</div>;
    if (!isAuthenticated) return <div>Please login</div>;

    return <Component {...props} />;
  };
}

// withLogging HOC
function withLogging(Component) {
  return function LoggedComponent(props) {
    useEffect(() => {
      console.log(`${Component.name} mounted`);
      return () => console.log(`${Component.name} unmounted`);
    }, []);

    return <Component {...props} />;
  };
}

// Original Component
function Dashboard({ user }) {
  return <div>Welcome {user.name}</div>;
}

// Decorated Component (chaining decorators)
const EnhancedDashboard = withAuth(withLogging(Dashboard));

// Usage
<EnhancedDashboard user={currentUser} />;
```

---

### 6. Proxy Pattern

**Intent:** Provide a surrogate or placeholder to control access to an object.

**Use Cases:** Lazy loading, caching, access control, validation

```javascript
// Image Proxy for Lazy Loading
class RealImage {
  constructor(url) {
    this.url = url;
    this.loadImage();
  }

  loadImage() {
    console.log(`Loading image from ${this.url}`);
    // Simulate loading
  }

  display() {
    console.log(`Displaying ${this.url}`);
  }
}

class ImageProxy {
  constructor(url) {
    this.url = url;
    this.realImage = null;
  }

  display() {
    if (!this.realImage) {
      this.realImage = new RealImage(this.url);
    }
    this.realImage.display();
  }
}

// Usage - Image only loads when display() is called
const image = new ImageProxy("https://example.com/large-image.jpg");
// ... later
image.display(); // Now it loads
```

#### ES6 Proxy for Reactive State

```javascript
// Reactive state using Proxy
function createReactiveState(initialState, onChange) {
  return new Proxy(initialState, {
    set(target, property, value) {
      const oldValue = target[property];
      target[property] = value;

      if (oldValue !== value) {
        onChange(property, value, oldValue);
      }

      return true;
    },

    get(target, property) {
      console.log(`Accessing ${property}`);
      return target[property];
    },
  });
}

// Usage
const state = createReactiveState(
  { count: 0, name: "John" },
  (prop, newVal, oldVal) => {
    console.log(`${prop} changed from ${oldVal} to ${newVal}`);
  }
);

state.count = 1; // Logs: "count changed from 0 to 1"
console.log(state.count); // Logs: "Accessing count", then "1"
```

#### Vue-like Reactivity in React

```jsx
function useReactiveState(initialState) {
  const [, forceUpdate] = useState({});
  const stateRef = useRef(
    new Proxy(initialState, {
      set(target, property, value) {
        target[property] = value;
        forceUpdate({}); // Trigger re-render
        return true;
      },
    })
  );

  return stateRef.current;
}

function Counter() {
  const state = useReactiveState({ count: 0 });

  return (
    <div>
      <p>Count: {state.count}</p>
      <button onClick={() => state.count++}>Increment</button>
    </div>
  );
}
```

---

## Behavioral Patterns

### 7. Observer Pattern (Pub/Sub)

**Intent:** Define a one-to-many dependency so that when one object changes state, all dependents are notified.

**Use Cases:** Event handling, state management, real-time updates

```javascript
class EventEmitter {
  constructor() {
    this.events = {};
  }

  on(event, callback) {
    if (!this.events[event]) {
      this.events[event] = [];
    }
    this.events[event].push(callback);

    // Return unsubscribe function
    return () => {
      this.events[event] = this.events[event].filter((cb) => cb !== callback);
    };
  }

  emit(event, data) {
    if (this.events[event]) {
      this.events[event].forEach((callback) => callback(data));
    }
  }

  once(event, callback) {
    const unsubscribe = this.on(event, (data) => {
      callback(data);
      unsubscribe();
    });
  }
}

// Usage
const emitter = new EventEmitter();

const unsubscribe = emitter.on("user:login", (user) => {
  console.log(`${user.name} logged in`);
});

emitter.emit("user:login", { name: "John" }); // Logs: "John logged in"
unsubscribe(); // Stop listening
```

#### React Custom Event System

```jsx
// Global Event Bus
class EventBus {
  constructor() {
    this.listeners = new Map();
  }

  subscribe(event, callback) {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }
    this.listeners.get(event).add(callback);

    return () => this.listeners.get(event).delete(callback);
  }

  publish(event, data) {
    if (this.listeners.has(event)) {
      this.listeners.get(event).forEach((callback) => callback(data));
    }
  }
}

const eventBus = new EventBus();

// Hook for event subscription
function useEventListener(event, callback) {
  useEffect(() => {
    return eventBus.subscribe(event, callback);
  }, [event, callback]);
}

// Component A
function Sender() {
  const notify = () => {
    eventBus.publish("notification", { message: "Hello!" });
  };

  return <button onClick={notify}>Send Notification</button>;
}

// Component B
function Receiver() {
  const [notifications, setNotifications] = useState([]);

  useEventListener("notification", (data) => {
    setNotifications((prev) => [...prev, data.message]);
  });

  return (
    <div>
      {notifications.map((msg, i) => (
        <div key={i}>{msg}</div>
      ))}
    </div>
  );
}
```

---

### 8. Strategy Pattern

**Intent:** Define a family of algorithms, encapsulate each one, and make them interchangeable.

**Use Cases:** Sorting algorithms, payment methods, validation strategies

```javascript
// Payment Strategies
class CreditCardStrategy {
  pay(amount) {
    console.log(`Paid $${amount} with Credit Card`);
  }
}

class PayPalStrategy {
  pay(amount) {
    console.log(`Paid $${amount} with PayPal`);
  }
}

class CryptoStrategy {
  pay(amount) {
    console.log(`Paid $${amount} with Cryptocurrency`);
  }
}

class ShoppingCart {
  constructor(paymentStrategy) {
    this.paymentStrategy = paymentStrategy;
  }

  setPaymentStrategy(strategy) {
    this.paymentStrategy = strategy;
  }

  checkout(amount) {
    this.paymentStrategy.pay(amount);
  }
}

// Usage
const cart = new ShoppingCart(new CreditCardStrategy());
cart.checkout(100); // Paid $100 with Credit Card

cart.setPaymentStrategy(new PayPalStrategy());
cart.checkout(50); // Paid $50 with PayPal
```

#### Form Validation Strategy

```jsx
// Validation Strategies
const validationStrategies = {
  required: (value) => ({
    isValid: value && value.trim().length > 0,
    message: "This field is required",
  }),

  email: (value) => ({
    isValid: /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(value),
    message: "Invalid email format",
  }),

  minLength: (min) => (value) => ({
    isValid: value && value.length >= min,
    message: `Minimum length is ${min}`,
  }),

  maxLength: (max) => (value) => ({
    isValid: value && value.length <= max,
    message: `Maximum length is ${max}`,
  }),

  pattern: (regex, message) => (value) => ({
    isValid: regex.test(value),
    message: message || "Invalid format",
  }),
};

// Hook for validation
function useValidation(rules) {
  const validate = (name, value) => {
    const fieldRules = rules[name] || [];

    for (let rule of fieldRules) {
      const result = rule(value);
      if (!result.isValid) {
        return result;
      }
    }

    return { isValid: true, message: "" };
  };

  return { validate };
}

// Usage
function RegistrationForm() {
  const [formData, setFormData] = useState({
    username: "",
    email: "",
    password: "",
  });

  const [errors, setErrors] = useState({});

  const { validate } = useValidation({
    username: [
      validationStrategies.required,
      validationStrategies.minLength(3),
      validationStrategies.maxLength(20),
    ],
    email: [validationStrategies.required, validationStrategies.email],
    password: [
      validationStrategies.required,
      validationStrategies.minLength(8),
      validationStrategies.pattern(
        /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)/,
        "Must contain uppercase, lowercase, and number"
      ),
    ],
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData({ ...formData, [name]: value });

    const result = validate(name, value);
    setErrors({ ...errors, [name]: result.message });
  };

  return (
    <form>
      <input name="username" onChange={handleChange} />
      {errors.username && <span>{errors.username}</span>}

      <input name="email" onChange={handleChange} />
      {errors.email && <span>{errors.email}</span>}

      <input name="password" type="password" onChange={handleChange} />
      {errors.password && <span>{errors.password}</span>}
    </form>
  );
}
```

---

### 9. Command Pattern

**Intent:** Encapsulate a request as an object, allowing parameterization and queuing of requests.

**Use Cases:** Undo/Redo, macro recording, transaction management

```javascript
// Command Pattern for Text Editor
class Command {
  execute() {
    throw new Error("Execute method must be implemented");
  }

  undo() {
    throw new Error("Undo method must be implemented");
  }
}

class InsertTextCommand extends Command {
  constructor(editor, text, position) {
    super();
    this.editor = editor;
    this.text = text;
    this.position = position;
  }

  execute() {
    this.editor.insertAt(this.position, this.text);
  }

  undo() {
    this.editor.deleteAt(this.position, this.text.length);
  }
}

class DeleteTextCommand extends Command {
  constructor(editor, position, length) {
    super();
    this.editor = editor;
    this.position = position;
    this.length = length;
    this.deletedText = "";
  }

  execute() {
    this.deletedText = this.editor.getTextAt(this.position, this.length);
    this.editor.deleteAt(this.position, this.length);
  }

  undo() {
    this.editor.insertAt(this.position, this.deletedText);
  }
}

class CommandManager {
  constructor() {
    this.history = [];
    this.currentIndex = -1;
  }

  execute(command) {
    // Remove any commands after current index
    this.history = this.history.slice(0, this.currentIndex + 1);

    command.execute();
    this.history.push(command);
    this.currentIndex++;
  }

  undo() {
    if (this.currentIndex >= 0) {
      this.history[this.currentIndex].undo();
      this.currentIndex--;
    }
  }

  redo() {
    if (this.currentIndex < this.history.length - 1) {
      this.currentIndex++;
      this.history[this.currentIndex].execute();
    }
  }
}
```

#### React Canvas Drawing with Undo/Redo

```jsx
function DrawingCanvas() {
  const canvasRef = useRef(null);
  const [commandManager] = useState(() => new CommandManager());

  class DrawCommand extends Command {
    constructor(canvas, path) {
      super();
      this.canvas = canvas;
      this.path = path;
    }

    execute() {
      const ctx = this.canvas.getContext("2d");
      ctx.beginPath();
      this.path.forEach((point, i) => {
        if (i === 0) ctx.moveTo(point.x, point.y);
        else ctx.lineTo(point.x, point.y);
      });
      ctx.stroke();
    }

    undo() {
      // Clear and redraw all previous commands
      const ctx = this.canvas.getContext("2d");
      ctx.clearRect(0, 0, this.canvas.width, this.canvas.height);

      // Redraw all commands except this one
      commandManager.history
        .slice(0, commandManager.currentIndex)
        .forEach((cmd) => cmd !== this && cmd.execute());
    }
  }

  const handleDraw = (path) => {
    const command = new DrawCommand(canvasRef.current, path);
    commandManager.execute(command);
  };

  return (
    <div>
      <button onClick={() => commandManager.undo()}>Undo</button>
      <button onClick={() => commandManager.redo()}>Redo</button>
      <canvas ref={canvasRef} width={800} height={600} />
    </div>
  );
}
```

---

## Frontend-Specific Patterns

### 10. Module Pattern

**Intent:** Encapsulate private and public members in a single unit.

```javascript
// IIFE Module Pattern
const UserModule = (function () {
  // Private variables
  let currentUser = null;
  const apiKey = "secret-key";

  // Private methods
  function validateUser(user) {
    return user && user.id && user.name;
  }

  // Public API
  return {
    login(user) {
      if (validateUser(user)) {
        currentUser = user;
        return true;
      }
      return false;
    },

    logout() {
      currentUser = null;
    },

    getCurrentUser() {
      return currentUser ? { ...currentUser } : null;
    },

    isLoggedIn() {
      return currentUser !== null;
    },
  };
})();

// Usage
UserModule.login({ id: 1, name: "John" });
console.log(UserModule.getCurrentUser()); // { id: 1, name: 'John' }
console.log(UserModule.apiKey); // undefined (private)
```

### 11. Revealing Module Pattern

```javascript
const Calculator = (function () {
  let result = 0;

  function add(a, b) {
    return a + b;
  }

  function subtract(a, b) {
    return a - b;
  }

  function multiply(a, b) {
    return a * b;
  }

  function setResult(value) {
    result = value;
  }

  function getResult() {
    return result;
  }

  // Reveal only what's needed
  return {
    add,
    subtract,
    multiply,
    setResult,
    getResult,
  };
})();
```

---

## Framework Patterns

### React Patterns

#### 12. Compound Components

```jsx
// Compound Component Pattern
const TabsContext = createContext();

function Tabs({ children, defaultValue }) {
  const [activeTab, setActiveTab] = useState(defaultValue);

  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      <div className="tabs">{children}</div>
    </TabsContext.Provider>
  );
}

function TabList({ children }) {
  return <div className="tab-list">{children}</div>;
}

function Tab({ value, children }) {
  const { activeTab, setActiveTab } = useContext(TabsContext);

  return (
    <button
      className={activeTab === value ? "active" : ""}
      onClick={() => setActiveTab(value)}
    >
      {children}
    </button>
  );
}

function TabPanel({ value, children }) {
  const { activeTab } = useContext(TabsContext);

  return activeTab === value ? (
    <div className="tab-panel">{children}</div>
  ) : null;
}

// Expose as compound component
Tabs.List = TabList;
Tabs.Tab = Tab;
Tabs.Panel = TabPanel;

// Usage
function App() {
  return (
    <Tabs defaultValue="home">
      <Tabs.List>
        <Tabs.Tab value="home">Home</Tabs.Tab>
        <Tabs.Tab value="profile">Profile</Tabs.Tab>
        <Tabs.Tab value="settings">Settings</Tabs.Tab>
      </Tabs.List>

      <Tabs.Panel value="home">Home Content</Tabs.Panel>
      <Tabs.Panel value="profile">Profile Content</Tabs.Panel>
      <Tabs.Panel value="settings">Settings Content</Tabs.Panel>
    </Tabs>
  );
}
```

#### 13. Render Props Pattern

```jsx
// Render Props for Mouse Position
function MouseTracker({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  const handleMouseMove = (e) => {
    setPosition({ x: e.clientX, y: e.clientY });
  };

  return <div onMouseMove={handleMouseMove}>{render(position)}</div>;
}

// Usage
function App() {
  return (
    <MouseTracker
      render={({ x, y }) => (
        <div>
          Mouse position: {x}, {y}
        </div>
      )}
    />
  );
}

// Alternative: Children as Function
function MouseTracker2({ children }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  const handleMouseMove = (e) => {
    setPosition({ x: e.clientX, y: e.clientY });
  };

  return <div onMouseMove={handleMouseMove}>{children(position)}</div>;
}

// Usage
<MouseTracker2>
  {({ x, y }) => (
    <div>
      X: {x}, Y: {y}
    </div>
  )}
</MouseTracker2>;
```

#### 14. Custom Hooks Pattern

```jsx
// Custom Hook: useFetch
function useFetch(url, options = {}) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);

  useEffect(() => {
    let cancelled = false;

    const fetchData = async () => {
      try {
        setLoading(true);
        const response = await fetch(url, options);
        const json = await response.json();

        if (!cancelled) {
          setData(json);
          setError(null);
        }
      } catch (err) {
        if (!cancelled) {
          setError(err.message);
        }
      } finally {
        if (!cancelled) {
          setLoading(false);
        }
      }
    };

    fetchData();

    return () => {
      cancelled = true;
    };
  }, [url]);

  return { data, loading, error };
}

// Usage
function UserProfile({ userId }) {
  const { data, loading, error } = useFetch(`/api/users/${userId}`);

  if (loading) return <div>Loading...</div>;
  if (error) return <div>Error: {error}</div>;

  return <div>{data.name}</div>;
}
```

### Vue Patterns

#### 15. Composition API Pattern

```javascript
// Composable for Mouse Position (Vue 3)
import { ref, onMounted, onUnmounted } from "vue";

export function useMouse() {
  const x = ref(0);
  const y = ref(0);

  function update(event) {
    x.value = event.pageX;
    y.value = event.pageY;
  }

  onMounted(() => {
    window.addEventListener("mousemove", update);
  });

  onUnmounted(() => {
    window.removeEventListener("mousemove", update);
  });

  return { x, y };
}

// Usage in component
export default {
  setup() {
    const { x, y } = useMouse();

    return { x, y };
  },
};
```

### Angular Patterns

#### 16. Dependency Injection Pattern

```typescript
// Service
import { Injectable } from "@angular/core";

@Injectable({
  providedIn: "root",
})
export class UserService {
  private users: User[] = [];

  getUsers(): User[] {
    return this.users;
  }

  addUser(user: User): void {
    this.users.push(user);
  }
}

// Component using DI
import { Component } from "@angular/core";
import { UserService } from "./user.service";

@Component({
  selector: "app-user-list",
  template: `
    <div *ngFor="let user of users">
      {{ user.name }}
    </div>
  `,
})
export class UserListComponent {
  users: User[];

  constructor(private userService: UserService) {
    this.users = this.userService.getUsers();
  }
}
```

---

## State Management Patterns

### 17. Flux Pattern

```javascript
// Dispatcher
class Dispatcher {
  constructor() {
    this.callbacks = [];
  }

  register(callback) {
    this.callbacks.push(callback);
    return this.callbacks.length - 1;
  }

  dispatch(action) {
    this.callbacks.forEach((callback) => callback(action));
  }
}

// Store
class Store {
  constructor(dispatcher) {
    this.state = { todos: [] };
    this.listeners = [];

    dispatcher.register(this.handleAction.bind(this));
  }

  handleAction(action) {
    switch (action.type) {
      case "ADD_TODO":
        this.state.todos.push(action.payload);
        this.emitChange();
        break;
      case "REMOVE_TODO":
        this.state.todos = this.state.todos.filter(
          (t) => t.id !== action.payload
        );
        this.emitChange();
        break;
    }
  }

  getState() {
    return this.state;
  }

  subscribe(listener) {
    this.listeners.push(listener);
    return () => {
      this.listeners = this.listeners.filter((l) => l !== listener);
    };
  }

  emitChange() {
    this.listeners.forEach((listener) => listener());
  }
}

// Actions
const Actions = {
  addTodo: (dispatcher, todo) => {
    dispatcher.dispatch({
      type: "ADD_TODO",
      payload: todo,
    });
  },

  removeTodo: (dispatcher, id) => {
    dispatcher.dispatch({
      type: "REMOVE_TODO",
      payload: id,
    });
  },
};
```

### 18. Redux Pattern (Improved Flux)

```jsx
// Reducer
function todoReducer(state = { todos: [] }, action) {
  switch (action.type) {
    case "ADD_TODO":
      return {
        ...state,
        todos: [...state.todos, action.payload],
      };
    case "REMOVE_TODO":
      return {
        ...state,
        todos: state.todos.filter((t) => t.id !== action.payload),
      };
    default:
      return state;
  }
}

// Actions
const addTodo = (todo) => ({
  type: "ADD_TODO",
  payload: todo,
});

const removeTodo = (id) => ({
  type: "REMOVE_TODO",
  payload: id,
});

// Usage with React
function TodoApp() {
  const [state, dispatch] = useReducer(todoReducer, { todos: [] });

  const handleAdd = () => {
    dispatch(addTodo({ id: Date.now(), text: "New Todo" }));
  };

  return (
    <div>
      <button onClick={handleAdd}>Add Todo</button>
      {state.todos.map((todo) => (
        <div key={todo.id}>
          {todo.text}
          <button onClick={() => dispatch(removeTodo(todo.id))}>Delete</button>
        </div>
      ))}
    </div>
  );
}
```

---

## Daily Quiz

### Quiz 1: Patterns Identification

**Question 1:** Which pattern would you use for creating different types of notifications (success, error, warning)?

<details>
<summary>Answer</summary>
**Factory Pattern** - It allows creating different notification types without specifying the exact class.
</details>

**Question 2:** What's the difference between Singleton and Module pattern?

<details>
<summary>Answer</summary>
- **Singleton**: Ensures only one instance of a class exists
- **Module**: Encapsulates private/public members, can have multiple instances
- In JavaScript, ES6 modules naturally provide singleton behavior
</details>

### Quiz 2: React Patterns

**Question 3:** When should you use Compound Components vs Render Props?

<details>
<summary>Answer</summary>
- **Compound Components**: When building component APIs with tight relationship between parent/children (Tabs, Accordion)
- **Render Props**: When sharing stateful logic between components with flexible rendering
- Modern approach: Use **Custom Hooks** for most cases
</details>

**Question 4:** Implement a simple Observer pattern in JavaScript.

<details>
<summary>Answer</summary>

```javascript
class Subject {
  constructor() {
    this.observers = [];
  }

  subscribe(observer) {
    this.observers.push(observer);
  }

  unsubscribe(observer) {
    this.observers = this.observers.filter((obs) => obs !== observer);
  }

  notify(data) {
    this.observers.forEach((observer) => observer.update(data));
  }
}

class Observer {
  update(data) {
    console.log("Received:", data);
  }
}
```

</details>

### Quiz 3: Advanced Patterns

**Question 5:** What pattern does Redux implement?

<details>
<summary>Answer</summary>
Redux implements multiple patterns:
1. **Flux Pattern** - Unidirectional data flow
2. **Command Pattern** - Actions as commands
3. **Observer Pattern** - Subscribe to store changes
4. **Singleton Pattern** - Single store
</details>

**Question 6:** How would you implement middleware pattern in JavaScript?

<details>
<summary>Answer</summary>

```javascript
class Pipeline {
  constructor() {
    this.middlewares = [];
  }

  use(middleware) {
    this.middlewares.push(middleware);
  }

  async execute(context) {
    let index = 0;

    const next = async () => {
      if (index < this.middlewares.length) {
        const middleware = this.middlewares[index++];
        await middleware(context, next);
      }
    };

    await next();
  }
}

// Usage
const pipeline = new Pipeline();

pipeline.use(async (ctx, next) => {
  console.log("Before 1");
  await next();
  console.log("After 1");
});

pipeline.use(async (ctx, next) => {
  console.log("Before 2");
  await next();
  console.log("After 2");
});

pipeline.execute({});
// Output: Before 1, Before 2, After 2, After 1
```

</details>

---

## Practice Projects

### Project 1: Design Pattern Library

Create a JavaScript library implementing all major design patterns with examples.

### Project 2: Plugin System

Build a plugin architecture using Strategy and Observer patterns.

### Project 3: Form Builder

Create a form builder using Builder, Factory, and Strategy patterns.

### Project 4: State Management Library

Implement your own mini Redux using Flux pattern.

---

**Previous:** [← Algorithms](../02-algorithms/README.md) | **Next:** [Design Systems →](../04-design-systems/README.md)
