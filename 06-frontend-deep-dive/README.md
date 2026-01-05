# 🚀 Frontend Deep Dive

> Advanced frontend concepts, browser internals, and optimization techniques

## Table of Contents

1. [Browser Internals](#browser-internals)
2. [JavaScript Engine Deep Dive](#javascript-engine-deep-dive)
3. [Rendering Performance](#rendering-performance)
4. [Network Optimization](#network-optimization)
5. [Advanced React Patterns](#advanced-react-patterns)
6. [Web APIs](#web-apis)
7. [Build Tools & Bundlers](#build-tools--bundlers)
8. [Daily Quiz](#daily-quiz)

---

## Browser Internals

### Browser Architecture

```
┌─────────────────────────────────────────┐
│          Browser Process                │
│  (Manages tabs, UI, storage)            │
└────────────┬────────────────────────────┘
             │
   ┌─────────┴─────────┬──────────────────┐
   │                   │                  │
┌──▼──────────┐ ┌──────▼──────┐  ┌───────▼──────┐
│  Renderer   │ │   Renderer  │  │    GPU       │
│  Process    │ │   Process   │  │   Process    │
│  (Tab 1)    │ │   (Tab 2)   │  │  (Graphics)  │
└─────────────┘ └─────────────┘  └──────────────┘
```

### Critical Rendering Path

```
HTML → DOM Tree
CSS → CSSOM Tree
                ↓
        Render Tree
                ↓
            Layout
                ↓
            Paint
                ↓
         Composite
```

#### 1. DOM Construction

```javascript
// Browser parsing HTML
const html = `
  <!DOCTYPE html>
  <html>
    <body>
      <div id="app">
        <h1>Title</h1>
        <p>Content</p>
      </div>
    </body>
  </html>
`;

// Creates DOM tree:
/*
Document
  └── html
      └── body
          └── div#app
              ├── h1 "Title"
              └── p "Content"
*/
```

#### 2. CSSOM Construction

```css
/* Browser creates CSSOM tree */
body {
  font-size: 16px;
}

div#app {
  padding: 20px;
}

h1 {
  color: blue;
  font-size: 32px;
}
```

#### 3. Render Tree

Combines DOM + CSSOM, excluding non-visible elements.

```javascript
// Render tree example (conceptual)
{
  node: 'body',
  styles: { fontSize: '16px' },
  children: [
    {
      node: 'div#app',
      styles: { padding: '20px' },
      children: [
        {
          node: 'h1',
          styles: { color: 'blue', fontSize: '32px' },
          content: 'Title'
        },
        {
          node: 'p',
          content: 'Content'
        }
      ]
    }
  ]
}
```

#### 4. Layout (Reflow)

Calculate position and size of each element.

```javascript
// Layout information
{
  element: 'h1',
  x: 20,
  y: 20,
  width: 760,
  height: 40,
  fontSize: 32,
  // ... more layout properties
}
```

#### 5. Paint

Fill in pixels (text, colors, images, borders, shadows).

#### 6. Composite

Combine layers and draw to screen.

### Optimizing Critical Rendering Path

```html
<!DOCTYPE html>
<html>
<head>
  <!-- Critical CSS inline -->
  <style>
    /* Above-the-fold styles */
    body { margin: 0; font-family: sans-serif; }
    .hero { height: 100vh; background: blue; }
  </style>
  
  <!-- Async load non-critical CSS -->
  <link rel="preload" href="styles.css" as="style" onload="this.onload=null;this.rel='stylesheet'">
  
  <!-- Defer JavaScript -->
  <script defer src="app.js"></script>
</head>
<body>
  <div class="hero">Hero Section</div>
  
  <!-- Rest of content -->
</body>
</html>
```

---

## JavaScript Engine Deep Dive

### V8 Engine Architecture

```
JavaScript Code
      ↓
   Parser
      ↓
  AST (Abstract Syntax Tree)
      ↓
  Interpreter (Ignition)
      ↓
  Bytecode
      ↓
  Compiler (TurboFan) ← Optimization
      ↓
  Machine Code
```

### Memory Management

#### 1. Memory Heap Structure

```
┌─────────────────────────────┐
│      New Space (Young)      │
│  (Short-lived objects)      │
│  - Scavenger GC             │
├─────────────────────────────┤
│      Old Space              │
│  (Long-lived objects)       │
│  - Mark-Sweep GC            │
│  - Mark-Compact GC          │
├─────────────────────────────┤
│      Large Object Space     │
│  (Objects > 1MB)            │
└─────────────────────────────┘
```

#### 2. Garbage Collection

```javascript
// Memory leak examples

// ❌ BAD: Accidental global
function leak() {
  message = "Oops"; // Creates global variable
}

// ❌ BAD: Forgotten timers
const data = fetchHugeData();
setInterval(() => {
  console.log(data); // data never freed
}, 1000);

// ❌ BAD: Detached DOM elements
let element = document.getElementById('button');
document.body.removeChild(element);
// element still in memory!

// ❌ BAD: Closures retaining memory
function outer() {
  const largeData = new Array(1000000);
  
  return function inner() {
    // Even if we don't use largeData,
    // it's retained in closure
    console.log("Hello");
  };
}

// ✅ GOOD: Clear references
const data = fetchHugeData();
const interval = setInterval(() => {
  console.log(data);
}, 1000);

// Clean up
clearInterval(interval);
data = null;

// ✅ GOOD: WeakMap for cache
const cache = new WeakMap();

function process(element) {
  if (!cache.has(element)) {
    cache.set(element, expensiveComputation(element));
  }
  return cache.get(element);
}
// When element is GC'd, cache entry is automatically removed
```

### Event Loop Deep Dive

```javascript
console.log('1: Script start');

setTimeout(() => {
  console.log('2: setTimeout');
}, 0);

Promise.resolve()
  .then(() => {
    console.log('3: Promise 1');
  })
  .then(() => {
    console.log('4: Promise 2');
  });

console.log('5: Script end');

// Output:
// 1: Script start
// 5: Script end
// 3: Promise 1
// 4: Promise 2
// 2: setTimeout
```

#### Event Loop Phases

```
   ┌───────────────────────────┐
┌─>│        Timers             │
│  │  (setTimeout, setInterval)│
│  └─────────────┬─────────────┘
│                │
│  ┌─────────────▼─────────────┐
│  │    Pending Callbacks      │
│  │  (I/O callbacks)          │
│  └─────────────┬─────────────┘
│                │
│  ┌─────────────▼─────────────┐
│  │        Poll               │
│  │  (Retrieve I/O events)    │
│  └─────────────┬─────────────┘
│                │
│  ┌─────────────▼─────────────┐
│  │        Check              │
│  │  (setImmediate)           │
│  └─────────────┬─────────────┘
│                │
│  ┌─────────────▼─────────────┐
│  │    Close Callbacks        │
│  │  (socket.on('close'))     │
│  └─────────────┬─────────────┘
│                │
└────────────────┘
     Microtasks (Promises, queueMicrotask)
     run after each phase
```

### Optimization Techniques

#### 1. Hidden Classes (V8)

```javascript
// ❌ BAD: Dynamic property addition
function Point(x, y) {
  this.x = x;
  this.y = y;
}

const p1 = new Point(1, 2);
const p2 = new Point(3, 4);
p2.z = 5; // Creates different hidden class!

// ✅ GOOD: Consistent structure
function Point(x, y, z = 0) {
  this.x = x;
  this.y = y;
  this.z = z; // Same hidden class
}
```

#### 2. Inline Caching

```javascript
// ❌ BAD: Polymorphic function
function getX(obj) {
  return obj.x; // Different object shapes
}

getX({ x: 1 });
getX({ x: 1, y: 2 });
getX({ x: 1, y: 2, z: 3 });

// ✅ GOOD: Monomorphic function
class Point {
  constructor(x) {
    this.x = x;
  }
}

function getX(point) {
  return point.x; // Always Point instances
}

getX(new Point(1));
getX(new Point(2));
```

#### 3. Deoptimization Traps

```javascript
// ❌ BAD: Type changes
function add(a, b) {
  return a + b;
}

add(1, 2);        // Optimized for numbers
add("1", "2");    // Deoptimized!

// ❌ BAD: arguments usage
function sum() {
  let total = 0;
  for (let i = 0; i < arguments.length; i++) {
    total += arguments[i];
  }
  return total;
}

// ✅ GOOD: Rest parameters
function sum(...numbers) {
  return numbers.reduce((a, b) => a + b, 0);
}
```

---

## Rendering Performance

### Understanding Layout, Paint, and Composite

```javascript
// Force reflow (expensive!)
element.style.width = '100px';  // Layout
const width = element.offsetWidth; // Forces reflow!
element.style.height = '100px'; // Layout again

// ✅ GOOD: Batch reads and writes
const width = element.offsetWidth;  // Read
const height = element.offsetHeight; // Read

element.style.width = width + 10 + 'px';   // Write
element.style.height = height + 10 + 'px'; // Write
```

### Composite-Only Properties

Properties that only trigger composite (GPU-accelerated):
- `transform`
- `opacity`

```javascript
// ❌ BAD: Triggers layout + paint
element.style.left = '100px';
element.style.top = '100px';

// ✅ GOOD: Only composite
element.style.transform = 'translate(100px, 100px)';
```

### RequestAnimationFrame

```javascript
// ❌ BAD: Not synced with display
setInterval(() => {
  element.style.transform = `translateX(${x}px)`;
  x += 1;
}, 16); // Might not match 60fps

// ✅ GOOD: Synced with browser paint
function animate() {
  element.style.transform = `translateX(${x}px)`;
  x += 1;
  
  if (x < 500) {
    requestAnimationFrame(animate);
  }
}
requestAnimationFrame(animate);
```

### Virtualization Pattern

```jsx
// Virtual list implementation
function VirtualList({ items, itemHeight = 50, containerHeight = 600 }) {
  const [scrollTop, setScrollTop] = useState(0);

  // Calculate visible range
  const startIndex = Math.floor(scrollTop / itemHeight);
  const endIndex = Math.ceil((scrollTop + containerHeight) / itemHeight);
  
  const visibleItems = items.slice(startIndex, endIndex);
  const totalHeight = items.length * itemHeight;
  const offsetY = startIndex * itemHeight;

  return (
    <div
      style={{ height: containerHeight, overflow: 'auto' }}
      onScroll={(e) => setScrollTop(e.target.scrollTop)}
    >
      <div style={{ height: totalHeight, position: 'relative' }}>
        <div style={{ transform: `translateY(${offsetY}px)` }}>
          {visibleItems.map((item, index) => (
            <div
              key={startIndex + index}
              style={{ height: itemHeight }}
            >
              {item}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

### Web Workers for Heavy Computation

```javascript
// main.js
const worker = new Worker('worker.js');

// Send data to worker
worker.postMessage({ numbers: [1, 2, 3, 4, 5] });

// Receive result
worker.addEventListener('message', (e) => {
  console.log('Result:', e.data);
});

// worker.js
self.addEventListener('message', (e) => {
  const { numbers } = e.data;
  
  // Heavy computation
  const result = numbers.reduce((sum, num) => {
    // Simulate heavy work
    for (let i = 0; i < 1000000; i++) {
      sum += num;
    }
    return sum;
  }, 0);
  
  // Send result back
  self.postMessage(result);
});
```

### React Performance Optimization

```jsx
// 1. useMemo - Expensive computations
function ExpensiveComponent({ data }) {
  const processedData = useMemo(() => {
    return data.map(item => {
      // Expensive processing
      return expensiveTransform(item);
    });
  }, [data]); // Only recompute when data changes

  return <div>{processedData}</div>;
}

// 2. useCallback - Stable function references
function Parent() {
  const [count, setCount] = useState(0);
  
  // Without useCallback, new function on every render
  const handleClick = useCallback(() => {
    setCount(c => c + 1);
  }, []); // Function never changes

  return <Child onClick={handleClick} />;
}

const Child = React.memo(({ onClick }) => {
  console.log('Child rendered');
  return <button onClick={onClick}>Click</button>;
});

// 3. React.memo - Prevent unnecessary re-renders
const ExpensiveChild = React.memo(({ value }) => {
  console.log('Rendering expensive child');
  return <div>{value}</div>;
}, (prevProps, nextProps) => {
  // Custom comparison
  return prevProps.value === nextProps.value;
});

// 4. Code splitting
const HeavyComponent = lazy(() => import('./HeavyComponent'));

function App() {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <HeavyComponent />
    </Suspense>
  );
}

// 5. Virtual scrolling for large lists
import { FixedSizeList } from 'react-window';

function LargeList({ items }) {
  return (
    <FixedSizeList
      height={600}
      itemCount={items.length}
      itemSize={50}
      width="100%"
    >
      {({ index, style }) => (
        <div style={style}>
          {items[index]}
        </div>
      )}
    </FixedSizeList>
  );
}
```

---

## Network Optimization

### Resource Hints

```html
<!-- DNS Prefetch: Resolve DNS early -->
<link rel="dns-prefetch" href="https://fonts.googleapis.com">

<!-- Preconnect: DNS + TCP + TLS -->
<link rel="preconnect" href="https://api.example.com">

<!-- Prefetch: Low priority future resource -->
<link rel="prefetch" href="/next-page.js">

<!-- Preload: High priority current resource -->
<link rel="preload" href="/critical.css" as="style">
<link rel="preload" href="/hero.jpg" as="image">

<!-- Prerender: Render entire page in background -->
<link rel="prerender" href="/next-page.html">
```

### HTTP/2 Server Push

```javascript
// server.js (Node.js with HTTP/2)
const http2 = require('http2');
const fs = require('fs');

const server = http2.createSecureServer({
  key: fs.readFileSync('key.pem'),
  cert: fs.readFileSync('cert.pem')
});

server.on('stream', (stream, headers) => {
  if (headers[':path'] === '/') {
    // Push critical resources
    stream.pushStream({ ':path': '/styles.css' }, (err, pushStream) => {
      pushStream.respondWithFile('styles.css');
    });
    
    stream.pushStream({ ':path': '/app.js' }, (err, pushStream) => {
      pushStream.respondWithFile('app.js');
    });

    // Send main HTML
    stream.respondWithFile('index.html');
  }
});
```

### Service Worker for Caching

```javascript
// sw.js
const CACHE_NAME = 'v1';
const ASSETS_TO_CACHE = [
  '/',
  '/styles.css',
  '/app.js',
  '/logo.png'
];

// Install - cache assets
self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then(cache => cache.addAll(ASSETS_TO_CACHE))
  );
});

// Fetch - serve from cache
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request)
      .then(response => {
        // Return cached response or fetch from network
        return response || fetch(event.request);
      })
  );
});

// Activate - clean old caches
self.addEventListener('activate', (event) => {
  event.waitUntil(
    caches.keys().then(keys => {
      return Promise.all(
        keys.filter(key => key !== CACHE_NAME)
          .map(key => caches.delete(key))
      );
    })
  );
});

// Register service worker (main.js)
if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('/sw.js')
    .then(reg => console.log('SW registered', reg))
    .catch(err => console.log('SW registration failed', err));
}
```

### Advanced Caching Strategies

```javascript
// 1. Cache First (for static assets)
async function cacheFirst(request) {
  const cached = await caches.match(request);
  return cached || fetch(request);
}

// 2. Network First (for dynamic content)
async function networkFirst(request) {
  try {
    const response = await fetch(request);
    const cache = await caches.open(CACHE_NAME);
    cache.put(request, response.clone());
    return response;
  } catch (err) {
    return caches.match(request);
  }
}

// 3. Stale While Revalidate (best of both)
async function staleWhileRevalidate(request) {
  const cached = await caches.match(request);
  
  const fetchPromise = fetch(request).then(response => {
    const cache = caches.open(CACHE_NAME);
    cache.then(c => c.put(request, response.clone()));
    return response;
  });

  return cached || fetchPromise;
}

// Service Worker with strategies
self.addEventListener('fetch', (event) => {
  const { request } = event;
  const url = new URL(request.url);

  // Choose strategy based on resource type
  if (url.pathname.startsWith('/api/')) {
    event.respondWith(networkFirst(request));
  } else if (url.pathname.match(/\.(js|css|png|jpg)$/)) {
    event.respondWith(cacheFirst(request));
  } else {
    event.respondWith(staleWhileRevalidate(request));
  }
});
```

### Image Optimization

```jsx
// Modern image formats with fallback
function OptimizedImage({ src, alt }) {
  return (
    <picture>
      {/* Modern format (WebP) */}
      <source
        srcSet={`${src}.webp 1x, ${src}@2x.webp 2x`}
        type="image/webp"
      />
      
      {/* Fallback (JPEG) */}
      <source
        srcSet={`${src}.jpg 1x, ${src}@2x.jpg 2x`}
        type="image/jpeg"
      />
      
      {/* Default */}
      <img
        src={`${src}.jpg`}
        alt={alt}
        loading="lazy"
        decoding="async"
      />
    </picture>
  );
}

// Responsive images
<img
  srcSet="
    small.jpg 300w,
    medium.jpg 600w,
    large.jpg 1200w
  "
  sizes="
    (max-width: 600px) 300px,
    (max-width: 1200px) 600px,
    1200px
  "
  src="medium.jpg"
  alt="Responsive image"
/>
```

---

## Advanced React Patterns

### Compound Components with Context

```tsx
import { createContext, useContext, useState } from 'react';

// Context for sharing state
const AccordionContext = createContext<any>(null);

// Root component
function Accordion({ children }: { children: React.ReactNode }) {
  const [openIndex, setOpenIndex] = useState<number | null>(null);

  return (
    <AccordionContext.Provider value={{ openIndex, setOpenIndex }}>
      <div className="accordion">{children}</div>
    </AccordionContext.Provider>
  );
}

// Item component
function AccordionItem({
  index,
  children,
}: {
  index: number;
  children: React.ReactNode;
}) {
  return (
    <div className="accordion-item" data-index={index}>
      {children}
    </div>
  );
}

// Header component
function AccordionHeader({
  index,
  children,
}: {
  index: number;
  children: React.ReactNode;
}) {
  const { openIndex, setOpenIndex } = useContext(AccordionContext);
  const isOpen = openIndex === index;

  return (
    <button
      className="accordion-header"
      onClick={() => setOpenIndex(isOpen ? null : index)}
    >
      {children}
      <span>{isOpen ? '−' : '+'}</span>
    </button>
  );
}

// Panel component
function AccordionPanel({
  index,
  children,
}: {
  index: number;
  children: React.ReactNode;
}) {
  const { openIndex } = useContext(AccordionContext);
  const isOpen = openIndex === index;

  return isOpen ? (
    <div className="accordion-panel">{children}</div>
  ) : null;
}

// Compose compound component
Accordion.Item = AccordionItem;
Accordion.Header = AccordionHeader;
Accordion.Panel = AccordionPanel;

// Usage
function App() {
  return (
    <Accordion>
      <Accordion.Item index={0}>
        <Accordion.Header index={0}>Section 1</Accordion.Header>
        <Accordion.Panel index={0}>Content 1</Accordion.Panel>
      </Accordion.Item>

      <Accordion.Item index={1}>
        <Accordion.Header index={1}>Section 2</Accordion.Header>
        <Accordion.Panel index={1}>Content 2</Accordion.Panel>
      </Accordion.Item>
    </Accordion>
  );
}
```

### Controlled vs Uncontrolled Components

```tsx
// Uncontrolled component
function UncontrolledInput() {
  const inputRef = useRef<HTMLInputElement>(null);

  const handleSubmit = () => {
    console.log(inputRef.current?.value);
  };

  return (
    <div>
      <input ref={inputRef} defaultValue="initial" />
      <button onClick={handleSubmit}>Submit</button>
    </div>
  );
}

// Controlled component
function ControlledInput() {
  const [value, setValue] = useState('initial');

  return (
    <div>
      <input
        value={value}
        onChange={(e) => setValue(e.target.value)}
      />
      <button onClick={() => console.log(value)}>Submit</button>
    </div>
  );
}

// Flexible component (both modes)
function FlexibleInput({
  value: controlledValue,
  defaultValue,
  onChange,
}: {
  value?: string;
  defaultValue?: string;
  onChange?: (value: string) => void;
}) {
  const [internalValue, setInternalValue] = useState(defaultValue || '');
  
  // Determine if controlled
  const isControlled = controlledValue !== undefined;
  const value = isControlled ? controlledValue : internalValue;

  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const newValue = e.target.value;
    
    if (!isControlled) {
      setInternalValue(newValue);
    }
    
    onChange?.(newValue);
  };

  return <input value={value} onChange={handleChange} />;
}
```

### Portals for Modals

```tsx
import { createPortal } from 'react-dom';
import { useEffect, useRef } from 'react';

function Modal({
  isOpen,
  onClose,
  children,
}: {
  isOpen: boolean;
  onClose: () => void;
  children: React.ReactNode;
}) {
  const modalRoot = useRef<HTMLElement | null>(null);

  useEffect(() => {
    // Get or create modal root
    let root = document.getElementById('modal-root');
    if (!root) {
      root = document.createElement('div');
      root.id = 'modal-root';
      document.body.appendChild(root);
    }
    modalRoot.current = root;
  }, []);

  useEffect(() => {
    if (isOpen) {
      // Prevent body scroll
      document.body.style.overflow = 'hidden';
      
      // Focus trap
      const focusableElements = modalRoot.current?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      
      const firstElement = focusableElements?.[0] as HTMLElement;
      firstElement?.focus();
      
      return () => {
        document.body.style.overflow = '';
      };
    }
  }, [isOpen]);

  if (!isOpen || !modalRoot.current) return null;

  return createPortal(
    <div className="modal-overlay" onClick={onClose}>
      <div
        className="modal-content"
        onClick={(e) => e.stopPropagation()}
        role="dialog"
        aria-modal="true"
      >
        <button
          className="modal-close"
          onClick={onClose}
          aria-label="Close modal"
        >
          ×
        </button>
        {children}
      </div>
    </div>,
    modalRoot.current
  );
}
```

---

## Web APIs

### Intersection Observer

```javascript
// Lazy load images
const imageObserver = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        const img = entry.target;
        img.src = img.dataset.src; // Load actual image
        imageObserver.unobserve(img);
      }
    });
  },
  {
    threshold: 0.1,
    rootMargin: '50px',
  }
);

document.querySelectorAll('img[data-src]').forEach((img) => {
  imageObserver.observe(img);
});

// Infinite scroll
const sentinelObserver = new IntersectionObserver(
  (entries) => {
    if (entries[0].isIntersecting) {
      loadMoreItems();
    }
  },
  { threshold: 1.0 }
);

const sentinel = document.querySelector('#sentinel');
sentinelObserver.observe(sentinel);
```

### Resize Observer

```jsx
function useResizeObserver(ref) {
  const [dimensions, setDimensions] = useState({ width: 0, height: 0 });

  useEffect(() => {
    const observeTarget = ref.current;
    
    const resizeObserver = new ResizeObserver((entries) => {
      entries.forEach((entry) => {
        setDimensions({
          width: entry.contentRect.width,
          height: entry.contentRect.height,
        });
      });
    });

    if (observeTarget) {
      resizeObserver.observe(observeTarget);
    }

    return () => {
      if (observeTarget) {
        resizeObserver.unobserve(observeTarget);
      }
    };
  }, [ref]);

  return dimensions;
}

// Usage
function ResponsiveComponent() {
  const ref = useRef(null);
  const { width, height } = useResizeObserver(ref);

  return (
    <div ref={ref}>
      Size: {width}x{height}
    </div>
  );
}
```

### Web Storage API

```javascript
// LocalStorage with expiration
class StorageWithExpiry {
  set(key, value, ttl) {
    const item = {
      value,
      expiry: Date.now() + ttl,
    };
    localStorage.setItem(key, JSON.stringify(item));
  }

  get(key) {
    const itemStr = localStorage.getItem(key);
    if (!itemStr) return null;

    const item = JSON.parse(itemStr);
    
    if (Date.now() > item.expiry) {
      localStorage.removeItem(key);
      return null;
    }

    return item.value;
  }

  remove(key) {
    localStorage.removeItem(key);
  }
}

const storage = new StorageWithExpiry();
storage.set('user', { name: 'John' }, 5 * 60 * 1000); // 5 minutes
```

### IndexedDB

```javascript
// Modern IndexedDB wrapper
class DB {
  constructor(dbName, version = 1) {
    this.dbName = dbName;
    this.version = version;
    this.db = null;
  }

  async open(storeName) {
    return new Promise((resolve, reject) => {
      const request = indexedDB.open(this.dbName, this.version);

      request.onerror = () => reject(request.error);
      request.onsuccess = () => {
        this.db = request.result;
        resolve(this.db);
      };

      request.onupgradeneeded = (event) => {
        const db = event.target.result;
        if (!db.objectStoreNames.contains(storeName)) {
          db.createObjectStore(storeName, { keyPath: 'id', autoIncrement: true });
        }
      };
    });
  }

  async add(storeName, data) {
    const tx = this.db.transaction(storeName, 'readwrite');
    const store = tx.objectStore(storeName);
    return store.add(data);
  }

  async get(storeName, id) {
    const tx = this.db.transaction(storeName, 'readonly');
    const store = tx.objectStore(storeName);
    return new Promise((resolve, reject) => {
      const request = store.get(id);
      request.onsuccess = () => resolve(request.result);
      request.onerror = () => reject(request.error);
    });
  }

  async getAll(storeName) {
    const tx = this.db.transaction(storeName, 'readonly');
    const store = tx.objectStore(storeName);
    return new Promise((resolve, reject) => {
      const request = store.getAll();
      request.onsuccess = () => resolve(request.result);
      request.onerror = () => reject(request.error);
    });
  }

  async delete(storeName, id) {
    const tx = this.db.transaction(storeName, 'readwrite');
    const store = tx.objectStore(storeName);
    return store.delete(id);
  }
}

// Usage
const db = new DB('myDatabase');
await db.open('users');
await db.add('users', { name: 'John', email: 'john@example.com' });
const users = await db.getAll('users');
```

---

## Build Tools & Bundlers

### Webpack Configuration

```javascript
// webpack.config.js
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');
const MiniCssExtractPlugin = require('mini-css-extract-plugin');
const TerserPlugin = require('terser-webpack-plugin');

module.exports = (env, argv) => {
  const isDevelopment = argv.mode === 'development';

  return {
    entry: './src/index.js',
    
    output: {
      path: path.resolve(__dirname, 'dist'),
      filename: isDevelopment
        ? '[name].js'
        : '[name].[contenthash].js',
      clean: true,
    },

    module: {
      rules: [
        // JavaScript/TypeScript
        {
          test: /\.(js|jsx|ts|tsx)$/,
          exclude: /node_modules/,
          use: {
            loader: 'babel-loader',
            options: {
              presets: [
                '@babel/preset-env',
                '@babel/preset-react',
                '@babel/preset-typescript'
              ],
            },
          },
        },
        
        // CSS
        {
          test: /\.css$/,
          use: [
            isDevelopment ? 'style-loader' : MiniCssExtractPlugin.loader,
            'css-loader',
            'postcss-loader',
          ],
        },
        
        // Images
        {
          test: /\.(png|jpg|gif|svg)$/,
          type: 'asset',
          parser: {
            dataUrlCondition: {
              maxSize: 8 * 1024, // 8kb
            },
          },
        },
      ],
    },

    optimization: {
      minimize: !isDevelopment,
      minimizer: [
        new TerserPlugin({
          terserOptions: {
            compress: {
              drop_console: !isDevelopment,
            },
          },
        }),
      ],
      
      splitChunks: {
        chunks: 'all',
        cacheGroups: {
          vendor: {
            test: /[\\/]node_modules[\\/]/,
            name: 'vendors',
            priority: 10,
          },
        },
      },
    },

    plugins: [
      new HtmlWebpackPlugin({
        template: './public/index.html',
      }),
      
      new MiniCssExtractPlugin({
        filename: isDevelopment
          ? '[name].css'
          : '[name].[contenthash].css',
      }),
    ],

    devServer: {
      port: 3000,
      hot: true,
      historyApiFallback: true,
    },

    resolve: {
      extensions: ['.js', '.jsx', '.ts', '.tsx'],
      alias: {
        '@': path.resolve(__dirname, 'src'),
      },
    },
  };
};
```

### Vite Configuration

```javascript
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import path from 'path';

export default defineConfig({
  plugins: [react()],
  
  resolve: {
    alias: {
      '@': path.resolve(__dirname, './src'),
    },
  },
  
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['react', 'react-dom'],
          ui: ['@mui/material'],
        },
      },
    },
    
    // Chunk size warnings
    chunkSizeWarningLimit: 1000,
  },
  
  server: {
    port: 3000,
    proxy: {
      '/api': {
        target: 'http://localhost:5000',
        changeOrigin: true,
        rewrite: (path) => path.replace(/^\/api/, ''),
      },
    },
  },
});
```

---

## Daily Quiz

### Quiz 1: Browser Internals

**Question 1:** What's the difference between reflow and repaint?
<details>
<summary>Answer</summary>

**Reflow (Layout):**
- Recalculates element positions and sizes
- Expensive operation
- Triggered by: changing width/height, adding/removing elements, changing font, window resize

**Repaint:**
- Redraws pixels (colors, visibility)
- Less expensive than reflow
- Triggered by: changing color, visibility, background

**Order:** Reflow always triggers repaint, but repaint doesn't trigger reflow.

**Most expensive:** Reflow > Repaint > Composite
</details>

**Question 2:** What triggers a forced synchronous layout (layout thrashing)?
<details>
<summary>Answer</summary>

Reading layout properties after modifying them:

```javascript
// ❌ BAD: Layout thrashing
for (let i = 0; i < 100; i++) {
  element.style.width = '100px';  // Write
  const width = element.offsetWidth; // Read (forces layout!)
}

// ✅ GOOD: Batch operations
const width = element.offsetWidth; // Read first
for (let i = 0; i < 100; i++) {
  element.style.width = (width + i) + 'px'; // Write
}
```

Layout properties that force reflow:
- offsetHeight, offsetWidth
- clientHeight, clientWidth
- scrollHeight, scrollWidth
- getComputedStyle()
</details>

### Quiz 2: JavaScript Engine

**Question 3:** Explain how V8's JIT compilation works.
<details>
<summary>Answer</summary>

**V8 JIT (Just-In-Time) Compilation:**

1. **Parse** → AST (Abstract Syntax Tree)
2. **Ignition (Interpreter)** → Bytecode
3. **Monitor execution** → Profile hot functions
4. **TurboFan (Compiler)** → Optimize hot code to machine code
5. **Deoptimize** → If assumptions break, back to bytecode

**Key concepts:**
- **Hot code**: Frequently executed functions
- **Inline caching**: Cache property lookups
- **Hidden classes**: Optimize object property access
- **Deoptimization**: Falls back when optimizations become invalid
</details>

### Quiz 3: Performance

**Question 4:** Which CSS properties can be animated cheaply (only composite)?
<details>
<summary>Answer</summary>

Only **transform** and **opacity** trigger composite (GPU-accelerated):

```css
/* ✅ GOOD: Only composite */
.element {
  transform: translateX(100px);
  opacity: 0.5;
}

/* ❌ BAD: Triggers layout */
.element {
  left: 100px;
  width: 200px;
}

/* ❌ BAD: Triggers paint */
.element {
  background: red;
  color: blue;
}
```

**Performance:** Composite > Paint > Layout
</details>

**Question 5:** When should you use Web Workers?
<details>
<summary>Answer</summary>

Use Web Workers for:
- ✅ Heavy computations (image processing, data parsing)
- ✅ Encryption/decryption
- ✅ Large dataset filtering/sorting
- ✅ Complex calculations

Don't use for:
- ❌ DOM manipulation (no DOM access)
- ❌ Quick operations (overhead > benefit)
- ❌ Tasks requiring immediate UI updates

**Trade-offs:**
- Communication overhead (postMessage)
- Cannot access DOM
- Extra memory usage
</details>

---

## Practice Projects

### Project 1: Performance Dashboard
Build a tool to measure:
- Largest Contentful Paint (LCP)
- First Input Delay (FID)
- Cumulative Layout Shift (CLS)
- Custom performance metrics
- Real-time monitoring

### Project 2: Virtual Scrolling Library
Create a reusable virtual scrolling library with:
- Dynamic item heights
- Horizontal and vertical scrolling
- Infinite scroll support
- Accessibility features

### Project 3: Service Worker Cache Manager
Build an advanced caching system with:
- Multiple caching strategies
- Cache versioning
- Background sync
- Push notifications

### Project 4: Build Tool Plugin
Create a custom webpack/vite plugin for:
- Bundle analysis
- Code optimization
- Asset processing
- Custom transformations

---

**Previous:** [← Architecture](../05-architecture/README.md) | **Next:** [Quizzes →](../07-quizzes/README.md)

