# 📊 Data Structures in React

> Master data structures with React implementations and real-world use cases

## Table of Contents
1. [Arrays & Lists](#arrays--lists)
2. [Stacks & Queues](#stacks--queues)
3. [Linked Lists](#linked-lists)
4. [Trees](#trees)
5. [Graphs](#graphs)
6. [Hash Tables](#hash-tables)
7. [Heaps & Priority Queues](#heaps--priority-queues)
8. [Tries](#tries)
9. [Daily Quiz](#daily-quiz)

---

## Arrays & Lists

### Theory
Arrays are contiguous memory locations storing elements of the same type. In JavaScript, arrays are dynamic and can hold mixed types.

**Time Complexity:**
- Access: O(1)
- Search: O(n)
- Insert: O(n)
- Delete: O(n)

**Space Complexity:** O(n)

### React Use Cases

#### 1. Rendering Lists
```jsx
function TodoList({ todos }) {
  return (
    <ul>
      {todos.map((todo, index) => (
        <li key={todo.id}>{todo.text}</li>
      ))}
    </ul>
  );
}
```

#### 2. Virtual Scrolling (Optimization)
```jsx
import { useState, useEffect, useRef } from 'react';

function VirtualList({ items, itemHeight = 50 }) {
  const [visibleRange, setVisibleRange] = useState({ start: 0, end: 20 });
  const containerRef = useRef(null);

  const handleScroll = () => {
    const scrollTop = containerRef.current.scrollTop;
    const start = Math.floor(scrollTop / itemHeight);
    const end = start + 20;
    setVisibleRange({ start, end });
  };

  const visibleItems = items.slice(visibleRange.start, visibleRange.end);
  const offsetY = visibleRange.start * itemHeight;

  return (
    <div 
      ref={containerRef}
      style={{ height: '600px', overflow: 'auto' }}
      onScroll={handleScroll}
    >
      <div style={{ height: items.length * itemHeight, position: 'relative' }}>
        <div style={{ transform: `translateY(${offsetY}px)` }}>
          {visibleItems.map((item, index) => (
            <div key={visibleRange.start + index} style={{ height: itemHeight }}>
              {item}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

#### 3. Array Methods in React State
```jsx
function ShoppingCart() {
  const [items, setItems] = useState([]);

  // Add item (spread operator)
  const addItem = (item) => {
    setItems([...items, item]);
  };

  // Remove item by index
  const removeItem = (index) => {
    setItems(items.filter((_, i) => i !== index));
  };

  // Update item
  const updateItem = (index, newItem) => {
    setItems(items.map((item, i) => i === index ? newItem : item));
  };

  // Sort items
  const sortItems = () => {
    setItems([...items].sort((a, b) => a.price - b.price));
  };

  return (
    <div>
      {items.map((item, index) => (
        <div key={index}>
          {item.name} - ${item.price}
          <button onClick={() => removeItem(index)}>Remove</button>
        </div>
      ))}
    </div>
  );
}
```

### Advanced Array Patterns

#### 4. Two Pointer Technique
```jsx
function DualSlider({ min, max, onChange }) {
  const [range, setRange] = useState([min, max]);

  const handleChange = (index, value) => {
    const newRange = [...range];
    newRange[index] = value;
    
    // Two pointer validation
    if (newRange[0] <= newRange[1]) {
      setRange(newRange);
      onChange(newRange);
    }
  };

  return (
    <div>
      <input 
        type="range" 
        min={min} 
        max={max} 
        value={range[0]}
        onChange={(e) => handleChange(0, Number(e.target.value))}
      />
      <input 
        type="range" 
        min={min} 
        max={max} 
        value={range[1]}
        onChange={(e) => handleChange(1, Number(e.target.value))}
      />
      <p>Range: {range[0]} - {range[1]}</p>
    </div>
  );
}
```

---

## Stacks & Queues

### Stack (LIFO - Last In First Out)

**Time Complexity:**
- Push: O(1)
- Pop: O(1)
- Peek: O(1)

### React Use Cases

#### 1. Undo/Redo Functionality
```jsx
function useUndoRedo(initialState) {
  const [history, setHistory] = useState([initialState]);
  const [currentIndex, setCurrentIndex] = useState(0);

  const setState = (newState) => {
    const newHistory = history.slice(0, currentIndex + 1);
    setHistory([...newHistory, newState]);
    setCurrentIndex(newHistory.length);
  };

  const undo = () => {
    if (currentIndex > 0) {
      setCurrentIndex(currentIndex - 1);
    }
  };

  const redo = () => {
    if (currentIndex < history.length - 1) {
      setCurrentIndex(currentIndex + 1);
    }
  };

  return {
    state: history[currentIndex],
    setState,
    undo,
    redo,
    canUndo: currentIndex > 0,
    canRedo: currentIndex < history.length - 1
  };
}

// Usage
function TextEditor() {
  const { state, setState, undo, redo, canUndo, canRedo } = useUndoRedo('');

  return (
    <div>
      <button onClick={undo} disabled={!canUndo}>Undo</button>
      <button onClick={redo} disabled={!canRedo}>Redo</button>
      <textarea 
        value={state} 
        onChange={(e) => setState(e.target.value)}
      />
    </div>
  );
}
```

#### 2. Navigation Stack (Browser History)
```jsx
function useNavigationStack() {
  const [stack, setStack] = useState(['/']);
  const [currentIndex, setCurrentIndex] = useState(0);

  const push = (path) => {
    const newStack = stack.slice(0, currentIndex + 1);
    setStack([...newStack, path]);
    setCurrentIndex(newStack.length);
  };

  const goBack = () => {
    if (currentIndex > 0) {
      setCurrentIndex(currentIndex - 1);
      return stack[currentIndex - 1];
    }
    return null;
  };

  const goForward = () => {
    if (currentIndex < stack.length - 1) {
      setCurrentIndex(currentIndex + 1);
      return stack[currentIndex + 1];
    }
    return null;
  };

  return {
    currentPath: stack[currentIndex],
    push,
    goBack,
    goForward,
    canGoBack: currentIndex > 0,
    canGoForward: currentIndex < stack.length - 1
  };
}
```

### Queue (FIFO - First In First Out)

**Time Complexity:**
- Enqueue: O(1)
- Dequeue: O(1)
- Peek: O(1)

#### 3. Task Queue / Job Scheduler
```jsx
function useTaskQueue() {
  const [queue, setQueue] = useState([]);
  const [processing, setProcessing] = useState(false);

  const enqueue = (task) => {
    setQueue(prev => [...prev, task]);
  };

  const dequeue = () => {
    setQueue(prev => prev.slice(1));
  };

  const processNext = async () => {
    if (queue.length === 0 || processing) return;

    setProcessing(true);
    const currentTask = queue[0];
    
    try {
      await currentTask.execute();
      dequeue();
    } catch (error) {
      console.error('Task failed:', error);
    } finally {
      setProcessing(false);
    }
  };

  useEffect(() => {
    if (queue.length > 0 && !processing) {
      processNext();
    }
  }, [queue, processing]);

  return {
    enqueue,
    queueLength: queue.length,
    isProcessing: processing,
    currentTask: queue[0]
  };
}

// Usage
function FileUploadQueue() {
  const { enqueue, queueLength, isProcessing, currentTask } = useTaskQueue();

  const handleFileUpload = (file) => {
    enqueue({
      name: file.name,
      execute: async () => {
        // Upload logic
        await uploadFile(file);
      }
    });
  };

  return (
    <div>
      <input type="file" onChange={(e) => handleFileUpload(e.target.files[0])} />
      <p>Queue: {queueLength} files</p>
      {isProcessing && <p>Uploading: {currentTask?.name}</p>}
    </div>
  );
}
```

---

## Trees

### Binary Tree

**Types:**
- Binary Tree: Each node has at most 2 children
- Binary Search Tree (BST): Left < Parent < Right
- AVL Tree: Self-balancing BST
- Red-Black Tree: Self-balancing BST

**Time Complexity (BST):**
- Search: O(log n) average, O(n) worst
- Insert: O(log n) average, O(n) worst
- Delete: O(log n) average, O(n) worst

### React Use Cases

#### 1. Component Tree (React Fiber)
```jsx
// React's internal tree structure
const componentTree = {
  type: 'div',
  props: {
    children: [
      {
        type: 'header',
        props: { children: 'Header' }
      },
      {
        type: 'main',
        props: {
          children: [
            { type: 'article', props: { children: 'Content' } }
          ]
        }
      }
    ]
  }
};
```

#### 2. File Explorer Tree
```jsx
function TreeNode({ node, level = 0 }) {
  const [expanded, setExpanded] = useState(false);

  return (
    <div style={{ marginLeft: level * 20 }}>
      <div onClick={() => setExpanded(!expanded)}>
        {node.children && (expanded ? '📂' : '📁')} {node.name}
      </div>
      {expanded && node.children && (
        <div>
          {node.children.map(child => (
            <TreeNode key={child.id} node={child} level={level + 1} />
          ))}
        </div>
      )}
    </div>
  );
}

function FileExplorer({ fileSystem }) {
  return <TreeNode node={fileSystem} />;
}

// Usage
const fileSystem = {
  id: 1,
  name: 'root',
  children: [
    {
      id: 2,
      name: 'src',
      children: [
        { id: 3, name: 'components' },
        { id: 4, name: 'utils' }
      ]
    },
    { id: 5, name: 'public' }
  ]
};
```

#### 3. Comment Thread (Tree Traversal)
```jsx
function Comment({ comment, depth = 0 }) {
  const [showReplies, setShowReplies] = useState(true);

  return (
    <div style={{ marginLeft: depth * 30, borderLeft: '2px solid #ccc', paddingLeft: '10px' }}>
      <div>
        <strong>{comment.author}</strong>: {comment.text}
      </div>
      {comment.replies && comment.replies.length > 0 && (
        <>
          <button onClick={() => setShowReplies(!showReplies)}>
            {showReplies ? 'Hide' : 'Show'} {comment.replies.length} replies
          </button>
          {showReplies && (
            <div>
              {comment.replies.map(reply => (
                <Comment key={reply.id} comment={reply} depth={depth + 1} />
              ))}
            </div>
          )}
        </>
      )}
    </div>
  );
}
```

#### 4. Tree Traversal Algorithms
```jsx
// Depth-First Search (DFS)
function dfsSearch(node, targetId) {
  if (node.id === targetId) return node;
  
  if (node.children) {
    for (let child of node.children) {
      const result = dfsSearch(child, targetId);
      if (result) return result;
    }
  }
  
  return null;
}

// Breadth-First Search (BFS)
function bfsSearch(root, targetId) {
  const queue = [root];
  
  while (queue.length > 0) {
    const node = queue.shift();
    if (node.id === targetId) return node;
    
    if (node.children) {
      queue.push(...node.children);
    }
  }
  
  return null;
}

// React Hook for Tree Operations
function useTreeOperations(tree) {
  const findNode = (id) => dfsSearch(tree, id);
  
  const addNode = (parentId, newNode) => {
    const parent = findNode(parentId);
    if (parent) {
      parent.children = parent.children || [];
      parent.children.push(newNode);
    }
    return { ...tree };
  };
  
  const removeNode = (id) => {
    // Implementation for removing node
  };
  
  return { findNode, addNode, removeNode };
}
```

---

## Hash Tables

### Theory
Hash tables store key-value pairs with O(1) average lookup time using hash functions.

**Time Complexity:**
- Search: O(1) average, O(n) worst
- Insert: O(1) average, O(n) worst
- Delete: O(1) average, O(n) worst

**Space Complexity:** O(n)

### React Use Cases

#### 1. Normalized State (Redux Pattern)
```jsx
// Bad: Array with nested objects
const badState = [
  { id: 1, name: 'John', posts: [{ id: 101, title: 'Post 1' }] }
];

// Good: Normalized with hash tables
const normalizedState = {
  users: {
    byId: {
      1: { id: 1, name: 'John', postIds: [101] }
    },
    allIds: [1]
  },
  posts: {
    byId: {
      101: { id: 101, title: 'Post 1', userId: 1 }
    },
    allIds: [101]
  }
};

// Hook for normalized data
function useNormalizedData() {
  const [entities, setEntities] = useState({
    byId: {},
    allIds: []
  });

  const addEntity = (entity) => {
    setEntities({
      byId: { ...entities.byId, [entity.id]: entity },
      allIds: [...entities.allIds, entity.id]
    });
  };

  const removeEntity = (id) => {
    const { [id]: removed, ...rest } = entities.byId;
    setEntities({
      byId: rest,
      allIds: entities.allIds.filter(eid => eid !== id)
    });
  };

  const updateEntity = (id, updates) => {
    setEntities({
      ...entities,
      byId: {
        ...entities.byId,
        [id]: { ...entities.byId[id], ...updates }
      }
    });
  };

  return {
    entities,
    addEntity,
    removeEntity,
    updateEntity
  };
}
```

#### 2. Memoization with Map
```jsx
function useMemoizedCallback() {
  const cache = useRef(new Map());

  const expensiveCalculation = useCallback((input) => {
    if (cache.current.has(input)) {
      console.log('Cache hit!');
      return cache.current.get(input);
    }

    console.log('Computing...');
    const result = /* expensive operation */ input * 2;
    cache.current.set(input, result);
    return result;
  }, []);

  return expensiveCalculation;
}
```

#### 3. Frequency Counter Pattern
```jsx
function DuplicateChecker({ items }) {
  const frequencyMap = useMemo(() => {
    const map = new Map();
    items.forEach(item => {
      map.set(item, (map.get(item) || 0) + 1);
    });
    return map;
  }, [items]);

  const duplicates = Array.from(frequencyMap.entries())
    .filter(([_, count]) => count > 1);

  return (
    <div>
      <h3>Duplicates:</h3>
      {duplicates.map(([item, count]) => (
        <div key={item}>{item}: {count} times</div>
      ))}
    </div>
  );
}
```

---

## Graphs

### Theory
Graphs consist of vertices (nodes) and edges connecting them.

**Types:**
- Directed/Undirected
- Weighted/Unweighted
- Cyclic/Acyclic

**Representations:**
- Adjacency Matrix: O(V²) space
- Adjacency List: O(V + E) space

### React Use Cases

#### 1. Social Network Graph
```jsx
class Graph {
  constructor() {
    this.adjacencyList = new Map();
  }

  addVertex(vertex) {
    if (!this.adjacencyList.has(vertex)) {
      this.adjacencyList.set(vertex, []);
    }
  }

  addEdge(vertex1, vertex2) {
    this.adjacencyList.get(vertex1).push(vertex2);
    this.adjacencyList.get(vertex2).push(vertex1);
  }

  bfs(start) {
    const visited = new Set();
    const queue = [start];
    const result = [];

    visited.add(start);

    while (queue.length) {
      const vertex = queue.shift();
      result.push(vertex);

      this.adjacencyList.get(vertex).forEach(neighbor => {
        if (!visited.has(neighbor)) {
          visited.add(neighbor);
          queue.push(neighbor);
        }
      });
    }

    return result;
  }
}

function SocialNetwork() {
  const [graph] = useState(() => {
    const g = new Graph();
    ['Alice', 'Bob', 'Charlie', 'David'].forEach(name => g.addVertex(name));
    g.addEdge('Alice', 'Bob');
    g.addEdge('Alice', 'Charlie');
    g.addEdge('Bob', 'David');
    return g;
  });

  const [selectedUser, setSelectedUser] = useState('Alice');
  const connections = graph.bfs(selectedUser);

  return (
    <div>
      <h3>Friends of {selectedUser}:</h3>
      {connections.map(user => (
        <div key={user} onClick={() => setSelectedUser(user)}>
          {user}
        </div>
      ))}
    </div>
  );
}
```

#### 2. Dependency Graph (Build System)
```jsx
function useDependencyGraph() {
  const [graph] = useState(new Map());

  const addDependency = (module, dependency) => {
    if (!graph.has(module)) {
      graph.set(module, []);
    }
    graph.get(module).push(dependency);
  };

  // Topological Sort (for build order)
  const getBuildOrder = () => {
    const visited = new Set();
    const stack = [];

    const dfs = (node) => {
      if (visited.has(node)) return;
      visited.add(node);

      const dependencies = graph.get(node) || [];
      dependencies.forEach(dep => dfs(dep));
      
      stack.push(node);
    };

    graph.forEach((_, node) => dfs(node));
    return stack;
  };

  return { addDependency, getBuildOrder };
}
```

---

## Daily Quiz

### Quiz 1: Arrays & Lists
**Question 1:** What's the time complexity of rendering a list of 1000 items in React?
<details>
<summary>Answer</summary>
O(n) - React must iterate through each item to create virtual DOM nodes.
</details>

**Question 2:** Why should you avoid using index as key in React lists?
<details>
<summary>Answer</summary>
Index keys can cause incorrect component state when items are reordered, inserted, or deleted. React uses keys to identify which items have changed, and index-based keys break this identification when the array changes.
</details>

**Question 3:** Implement a function to remove duplicates from an array in O(n) time.
<details>
<summary>Answer</summary>

```javascript
function removeDuplicates(arr) {
  return [...new Set(arr)];
  // Or using hash map:
  const seen = new Set();
  return arr.filter(item => {
    if (seen.has(item)) return false;
    seen.add(item);
    return true;
  });
}
```
</details>

### Quiz 2: Stacks & Trees
**Question 4:** How does React's reconciliation algorithm use tree structure?
<details>
<summary>Answer</summary>
React uses a tree diffing algorithm to compare the previous and new virtual DOM trees. It performs a level-by-level comparison and updates only the changed nodes, making reconciliation O(n) instead of O(n³).
</details>

**Question 5:** Implement a function to find the maximum depth of a component tree.
<details>
<summary>Answer</summary>

```javascript
function maxDepth(node) {
  if (!node || !node.children || node.children.length === 0) {
    return 1;
  }
  
  const depths = node.children.map(child => maxDepth(child));
  return 1 + Math.max(...depths);
}
```
</details>

### Quiz 3: Hash Tables
**Question 6:** What's the advantage of normalized state in Redux?
<details>
<summary>Answer</summary>
Normalized state (using hash tables) provides:
- O(1) lookups by ID
- Prevents data duplication
- Easier updates (update in one place)
- Better performance for large datasets
</details>

---

## Practice Projects

### Project 1: Infinite Scroll Feed
Build an infinite scroll component using arrays and virtual scrolling.

### Project 2: Nested Comments System
Implement a threaded comments system using tree data structure.

### Project 3: Autocomplete with Trie
Create an autocomplete search using Trie data structure.

### Project 4: Friend Suggestions
Build a friend suggestion system using graph algorithms.

---

**Next:** [Algorithms →](../02-algorithms/README.md)

