# 📝 Comprehensive Quizzes

> Test your knowledge across all frontend topics

## Table of Contents

1. [Data Structures Quizzes](#data-structures-quizzes)
2. [Algorithms Quizzes](#algorithms-quizzes)
3. [Design Patterns Quizzes](#design-patterns-quizzes)
4. [Design Systems Quizzes](#design-systems-quizzes)
5. [Architecture Quizzes](#architecture-quizzes)
6. [Frontend Deep Dive Quizzes](#frontend-deep-dive-quizzes)
7. [Mixed Topic Challenges](#mixed-topic-challenges)
8. [Interview Questions](#interview-questions)

---

## Data Structures Quizzes

### Quiz 1: Arrays & Strings

**Q1:** Implement a function to determine if a string has all unique characters.

<details>
<summary>Solution</summary>

```javascript
// O(n) time, O(1) space (assuming ASCII)
function hasUniqueCharacters(str) {
  if (str.length > 128) return false; // ASCII has 128 chars
  
  const charSet = new Array(128).fill(false);
  
  for (let i = 0; i < str.length; i++) {
    const val = str.charCodeAt(i);
    if (charSet[val]) return false;
    charSet[val] = true;
  }
  
  return true;
}

// Alternative: O(n) time, O(n) space
function hasUniqueChars(str) {
  return new Set(str).size === str.length;
}

console.log(hasUniqueCharacters('abcdef')); // true
console.log(hasUniqueCharacters('hello')); // false
```
</details>

**Q2:** Rotate a matrix 90 degrees clockwise in-place.

<details>
<summary>Solution</summary>

```javascript
function rotateMatrix(matrix) {
  const n = matrix.length;
  
  // Transpose
  for (let i = 0; i < n; i++) {
    for (let j = i; j < n; j++) {
      [matrix[i][j], matrix[j][i]] = [matrix[j][i], matrix[i][j]];
    }
  }
  
  // Reverse each row
  for (let i = 0; i < n; i++) {
    matrix[i].reverse();
  }
  
  return matrix;
}

const matrix = [
  [1, 2, 3],
  [4, 5, 6],
  [7, 8, 9]
];

rotateMatrix(matrix);
// Result:
// [7, 4, 1]
// [8, 5, 2]
// [9, 6, 3]
```
</details>

### Quiz 2: Linked Lists

**Q3:** Detect and remove a cycle in a linked list.

<details>
<summary>Solution</summary>

```javascript
class Node {
  constructor(value) {
    this.value = value;
    this.next = null;
  }
}

function detectCycle(head) {
  let slow = head;
  let fast = head;
  
  // Find if cycle exists
  while (fast && fast.next) {
    slow = slow.next;
    fast = fast.next.next;
    
    if (slow === fast) {
      break; // Cycle detected
    }
  }
  
  // No cycle
  if (!fast || !fast.next) return null;
  
  // Find cycle start
  slow = head;
  while (slow !== fast) {
    slow = slow.next;
    fast = fast.next;
  }
  
  return slow; // Start of cycle
}

function removeCycle(head) {
  const cycleStart = detectCycle(head);
  
  if (!cycleStart) return; // No cycle
  
  // Find node before cycle start
  let current = cycleStart;
  while (current.next !== cycleStart) {
    current = current.next;
  }
  
  current.next = null; // Break the cycle
}
```
</details>

**Q4:** Reverse a linked list in groups of k.

<details>
<summary>Solution</summary>

```javascript
function reverseKGroup(head, k) {
  // Check if we have k nodes
  let current = head;
  for (let i = 0; i < k; i++) {
    if (!current) return head;
    current = current.next;
  }
  
  // Reverse first k nodes
  let prev = null;
  current = head;
  let next = null;
  
  for (let i = 0; i < k; i++) {
    next = current.next;
    current.next = prev;
    prev = current;
    current = next;
  }
  
  // Recursively reverse next groups
  head.next = reverseKGroup(current, k);
  
  return prev; // New head
}

// Example: 1->2->3->4->5->6, k=3
// Result: 3->2->1->6->5->4
```
</details>

### Quiz 3: Trees

**Q5:** Find the lowest common ancestor (LCA) of two nodes in a binary tree.

<details>
<summary>Solution</summary>

```javascript
class TreeNode {
  constructor(value) {
    this.value = value;
    this.left = null;
    this.right = null;
  }
}

function lowestCommonAncestor(root, p, q) {
  if (!root || root === p || root === q) {
    return root;
  }
  
  const left = lowestCommonAncestor(root.left, p, q);
  const right = lowestCommonAncestor(root.right, p, q);
  
  // If both found in different subtrees, root is LCA
  if (left && right) return root;
  
  // Return non-null side
  return left || right;
}

// Example:
//       3
//      / \
//     5   1
//    / \ / \
//   6  2 0  8
//     / \
//    7   4

// LCA(5, 1) = 3
// LCA(5, 4) = 5
```
</details>

**Q6:** Serialize and deserialize a binary tree.

<details>
<summary>Solution</summary>

```javascript
function serialize(root) {
  if (!root) return 'null';
  
  return `${root.value},${serialize(root.left)},${serialize(root.right)}`;
}

function deserialize(data) {
  const values = data.split(',');
  
  function buildTree() {
    const val = values.shift();
    
    if (val === 'null') return null;
    
    const node = new TreeNode(parseInt(val));
    node.left = buildTree();
    node.right = buildTree();
    
    return node;
  }
  
  return buildTree();
}

// Example:
//     1
//    / \
//   2   3
//      / \
//     4   5

const tree = new TreeNode(1);
tree.left = new TreeNode(2);
tree.right = new TreeNode(3);
tree.right.left = new TreeNode(4);
tree.right.right = new TreeNode(5);

const serialized = serialize(tree);
// "1,2,null,null,3,4,null,null,5,null,null"

const deserialized = deserialize(serialized);
```
</details>

---

## Algorithms Quizzes

### Quiz 4: Sorting & Searching

**Q7:** Implement merge sort.

<details>
<summary>Solution</summary>

```javascript
function mergeSort(arr) {
  if (arr.length <= 1) return arr;
  
  const mid = Math.floor(arr.length / 2);
  const left = mergeSort(arr.slice(0, mid));
  const right = mergeSort(arr.slice(mid));
  
  return merge(left, right);
}

function merge(left, right) {
  const result = [];
  let i = 0, j = 0;
  
  while (i < left.length && j < right.length) {
    if (left[i] <= right[j]) {
      result.push(left[i++]);
    } else {
      result.push(right[j++]);
    }
  }
  
  return result.concat(left.slice(i)).concat(right.slice(j));
}

console.log(mergeSort([64, 34, 25, 12, 22, 11, 90]));
// [11, 12, 22, 25, 34, 64, 90]
```
</details>

**Q8:** Find the kth largest element in an array.

<details>
<summary>Solution</summary>

```javascript
// Quick Select: O(n) average, O(n²) worst
function findKthLargest(nums, k) {
  k = nums.length - k; // Convert to kth smallest
  
  function quickSelect(left, right) {
    let pivot = nums[right];
    let p = left;
    
    for (let i = left; i < right; i++) {
      if (nums[i] <= pivot) {
        [nums[p], nums[i]] = [nums[i], nums[p]];
        p++;
      }
    }
    
    [nums[p], nums[right]] = [nums[right], nums[p]];
    
    if (p > k) return quickSelect(left, p - 1);
    else if (p < k) return quickSelect(p + 1, right);
    else return nums[p];
  }
  
  return quickSelect(0, nums.length - 1);
}

// Using Min Heap: O(n log k)
function findKthLargestHeap(nums, k) {
  const minHeap = new MinHeap();
  
  for (const num of nums) {
    minHeap.insert(num);
    if (minHeap.size() > k) {
      minHeap.extractMin();
    }
  }
  
  return minHeap.peek();
}

console.log(findKthLargest([3, 2, 1, 5, 6, 4], 2)); // 5
```
</details>

### Quiz 5: Dynamic Programming

**Q9:** Longest Increasing Subsequence.

<details>
<summary>Solution</summary>

```javascript
// O(n²) DP solution
function lengthOfLIS(nums) {
  if (nums.length === 0) return 0;
  
  const dp = new Array(nums.length).fill(1);
  
  for (let i = 1; i < nums.length; i++) {
    for (let j = 0; j < i; j++) {
      if (nums[i] > nums[j]) {
        dp[i] = Math.max(dp[i], dp[j] + 1);
      }
    }
  }
  
  return Math.max(...dp);
}

// O(n log n) Binary Search solution
function lengthOfLISOptimized(nums) {
  const tails = [];
  
  for (const num of nums) {
    let left = 0, right = tails.length;
    
    while (left < right) {
      const mid = Math.floor((left + right) / 2);
      if (tails[mid] < num) {
        left = mid + 1;
      } else {
        right = mid;
      }
    }
    
    if (left === tails.length) {
      tails.push(num);
    } else {
      tails[left] = num;
    }
  }
  
  return tails.length;
}

console.log(lengthOfLIS([10, 9, 2, 5, 3, 7, 101, 18])); // 4: [2,3,7,101]
```
</details>

**Q10:** Word Break problem.

<details>
<summary>Solution</summary>

```javascript
function wordBreak(s, wordDict) {
  const wordSet = new Set(wordDict);
  const dp = new Array(s.length + 1).fill(false);
  dp[0] = true;
  
  for (let i = 1; i <= s.length; i++) {
    for (let j = 0; j < i; j++) {
      if (dp[j] && wordSet.has(s.substring(j, i))) {
        dp[i] = true;
        break;
      }
    }
  }
  
  return dp[s.length];
}

// Return all possible sentences
function wordBreakII(s, wordDict) {
  const wordSet = new Set(wordDict);
  const memo = new Map();
  
  function backtrack(start) {
    if (memo.has(start)) return memo.get(start);
    
    const result = [];
    
    if (start === s.length) {
      result.push('');
      return result;
    }
    
    for (let end = start + 1; end <= s.length; end++) {
      const word = s.substring(start, end);
      
      if (wordSet.has(word)) {
        const nextWords = backtrack(end);
        
        for (const next of nextWords) {
          result.push(word + (next ? ' ' + next : ''));
        }
      }
    }
    
    memo.set(start, result);
    return result;
  }
  
  return backtrack(0);
}

console.log(wordBreak('leetcode', ['leet', 'code'])); // true
console.log(wordBreakII('catsanddog', ['cat', 'cats', 'and', 'sand', 'dog']));
// ['cats and dog', 'cat sand dog']
```
</details>

### Quiz 6: Graphs

**Q11:** Implement Dijkstra's Algorithm.

<details>
<summary>Solution</summary>

```javascript
class PriorityQueue {
  constructor() {
    this.values = [];
  }
  
  enqueue(val, priority) {
    this.values.push({ val, priority });
    this.sort();
  }
  
  dequeue() {
    return this.values.shift();
  }
  
  sort() {
    this.values.sort((a, b) => a.priority - b.priority);
  }
}

function dijkstra(graph, start) {
  const distances = {};
  const previous = {};
  const pq = new PriorityQueue();
  
  // Initialize
  for (let vertex in graph) {
    distances[vertex] = vertex === start ? 0 : Infinity;
    previous[vertex] = null;
  }
  
  pq.enqueue(start, 0);
  
  while (pq.values.length) {
    const { val: current } = pq.dequeue();
    
    for (let neighbor in graph[current]) {
      const distance = distances[current] + graph[current][neighbor];
      
      if (distance < distances[neighbor]) {
        distances[neighbor] = distance;
        previous[neighbor] = current;
        pq.enqueue(neighbor, distance);
      }
    }
  }
  
  return { distances, previous };
}

// Example graph
const graph = {
  A: { B: 4, C: 2 },
  B: { E: 3 },
  C: { D: 2, F: 4 },
  D: { E: 3, F: 1 },
  E: { F: 1 },
  F: {}
};

console.log(dijkstra(graph, 'A'));
// distances: { A: 0, B: 4, C: 2, D: 4, E: 7, F: 5 }
```
</details>

**Q12:** Detect cycle in directed graph.

<details>
<summary>Solution</summary>

```javascript
function hasCycle(graph) {
  const WHITE = 0, GRAY = 1, BLACK = 2;
  const colors = {};
  
  // Initialize all vertices as WHITE
  for (let vertex in graph) {
    colors[vertex] = WHITE;
  }
  
  function dfs(vertex) {
    colors[vertex] = GRAY;
    
    for (let neighbor of graph[vertex]) {
      if (colors[neighbor] === GRAY) {
        return true; // Back edge found - cycle!
      }
      
      if (colors[neighbor] === WHITE && dfs(neighbor)) {
        return true;
      }
    }
    
    colors[vertex] = BLACK;
    return false;
  }
  
  for (let vertex in graph) {
    if (colors[vertex] === WHITE) {
      if (dfs(vertex)) return true;
    }
  }
  
  return false;
}

const graphWithCycle = {
  A: ['B'],
  B: ['C'],
  C: ['A'] // Cycle: A -> B -> C -> A
};

console.log(hasCycle(graphWithCycle)); // true
```
</details>

---

## Design Patterns Quizzes

### Quiz 7: Creational Patterns

**Q13:** Implement a thread-safe Singleton in JavaScript.

<details>
<summary>Solution</summary>

```javascript
// JavaScript is single-threaded, but we can prevent race conditions
class Singleton {
  static #instance = null;
  static #isCreating = false;
  
  constructor() {
    if (Singleton.#instance) {
      throw new Error('Use Singleton.getInstance()');
    }
    
    if (!Singleton.#isCreating) {
      throw new Error('Cannot create instance directly');
    }
    
    // Initialize
    this.data = {};
  }
  
  static getInstance() {
    if (!Singleton.#instance) {
      Singleton.#isCreating = true;
      Singleton.#instance = new Singleton();
      Singleton.#isCreating = false;
    }
    
    return Singleton.#instance;
  }
  
  setData(key, value) {
    this.data[key] = value;
  }
  
  getData(key) {
    return this.data[key];
  }
}

// Usage
const instance1 = Singleton.getInstance();
const instance2 = Singleton.getInstance();

console.log(instance1 === instance2); // true

// This throws error
// const instance3 = new Singleton();
```
</details>

**Q14:** Create an Abstract Factory for UI components.

<details>
<summary>Solution</summary>

```javascript
// Abstract Products
class Button {
  render() {
    throw new Error('Method not implemented');
  }
}

class Input {
  render() {
    throw new Error('Method not implemented');
  }
}

// Concrete Products - Material Design
class MaterialButton extends Button {
  render() {
    return '<button class="mdc-button">Material Button</button>';
  }
}

class MaterialInput extends Input {
  render() {
    return '<input class="mdc-text-field__input" />';
  }
}

// Concrete Products - Bootstrap
class BootstrapButton extends Button {
  render() {
    return '<button class="btn btn-primary">Bootstrap Button</button>';
  }
}

class BootstrapInput extends Input {
  render() {
    return '<input class="form-control" />';
  }
}

// Abstract Factory
class UIFactory {
  createButton() {
    throw new Error('Method not implemented');
  }
  
  createInput() {
    throw new Error('Method not implemented');
  }
}

// Concrete Factories
class MaterialFactory extends UIFactory {
  createButton() {
    return new MaterialButton();
  }
  
  createInput() {
    return new MaterialInput();
  }
}

class BootstrapFactory extends UIFactory {
  createButton() {
    return new BootstrapButton();
  }
  
  createInput() {
    return new BootstrapInput();
  }
}

// Usage
function createUI(factory) {
  const button = factory.createButton();
  const input = factory.createInput();
  
  return {
    button: button.render(),
    input: input.render(),
  };
}

const materialUI = createUI(new MaterialFactory());
const bootstrapUI = createUI(new BootstrapFactory());
```
</details>

### Quiz 8: Behavioral Patterns

**Q15:** Implement a Command pattern with undo/redo.

<details>
<summary>Solution</summary>

```javascript
// Command interface
class Command {
  execute() {
    throw new Error('Execute not implemented');
  }
  
  undo() {
    throw new Error('Undo not implemented');
  }
}

// Receiver
class TextEditor {
  constructor() {
    this.text = '';
  }
  
  write(text) {
    this.text += text;
  }
  
  delete(length) {
    this.text = this.text.slice(0, -length);
  }
  
  getText() {
    return this.text;
  }
}

// Concrete Commands
class WriteCommand extends Command {
  constructor(editor, text) {
    super();
    this.editor = editor;
    this.text = text;
  }
  
  execute() {
    this.editor.write(this.text);
  }
  
  undo() {
    this.editor.delete(this.text.length);
  }
}

class DeleteCommand extends Command {
  constructor(editor, length) {
    super();
    this.editor = editor;
    this.length = length;
    this.deletedText = '';
  }
  
  execute() {
    const text = this.editor.getText();
    this.deletedText = text.slice(-this.length);
    this.editor.delete(this.length);
  }
  
  undo() {
    this.editor.write(this.deletedText);
  }
}

// Invoker
class CommandManager {
  constructor() {
    this.history = [];
    this.currentIndex = -1;
  }
  
  execute(command) {
    // Remove commands after current index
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

// Usage
const editor = new TextEditor();
const manager = new CommandManager();

manager.execute(new WriteCommand(editor, 'Hello '));
manager.execute(new WriteCommand(editor, 'World'));
console.log(editor.getText()); // "Hello World"

manager.undo();
console.log(editor.getText()); // "Hello "

manager.redo();
console.log(editor.getText()); // "Hello World"
```
</details>

---

## Design Systems Quizzes

### Quiz 9: Design Tokens

**Q16:** Create a token system with theme switching.

<details>
<summary>Solution</summary>

```javascript
// Design tokens
const baseTokens = {
  spacing: {
    xs: '4px',
    sm: '8px',
    md: '16px',
    lg: '24px',
    xl: '32px',
  },
  
  borderRadius: {
    sm: '2px',
    md: '4px',
    lg: '8px',
    full: '9999px',
  },
  
  fontSize: {
    sm: '12px',
    md: '14px',
    lg: '16px',
    xl: '20px',
  },
};

const lightTheme = {
  ...baseTokens,
  colors: {
    primary: '#2196f3',
    secondary: '#757575',
    background: '#ffffff',
    text: '#000000',
    border: '#e0e0e0',
  },
};

const darkTheme = {
  ...baseTokens,
  colors: {
    primary: '#90caf9',
    secondary: '#bdbdbd',
    background: '#121212',
    text: '#ffffff',
    border: '#424242',
  },
};

// Theme Manager
class ThemeManager {
  constructor(defaultTheme = 'light') {
    this.themes = { light: lightTheme, dark: darkTheme };
    this.currentTheme = defaultTheme;
    this.listeners = [];
  }
  
  getTheme() {
    return this.themes[this.currentTheme];
  }
  
  setTheme(themeName) {
    if (!this.themes[themeName]) {
      throw new Error(`Theme ${themeName} not found`);
    }
    
    this.currentTheme = themeName;
    this.applyTheme();
    this.notifyListeners();
  }
  
  applyTheme() {
    const theme = this.getTheme();
    const root = document.documentElement;
    
    // Apply colors
    for (let [key, value] of Object.entries(theme.colors)) {
      root.style.setProperty(`--color-${key}`, value);
    }
    
    // Apply spacing
    for (let [key, value] of Object.entries(theme.spacing)) {
      root.style.setProperty(`--spacing-${key}`, value);
    }
  }
  
  subscribe(listener) {
    this.listeners.push(listener);
    
    return () => {
      this.listeners = this.listeners.filter(l => l !== listener);
    };
  }
  
  notifyListeners() {
    this.listeners.forEach(listener => listener(this.currentTheme));
  }
}

// Usage in React
function useTheme() {
  const [theme, setTheme] = useState('light');
  const manager = useRef(new ThemeManager()).current;
  
  useEffect(() => {
    return manager.subscribe((newTheme) => {
      setTheme(newTheme);
    });
  }, [manager]);
  
  const toggleTheme = () => {
    manager.setTheme(theme === 'light' ? 'dark' : 'light');
  };
  
  return { theme, toggleTheme, tokens: manager.getTheme() };
}
```
</details>

### Quiz 10: Accessibility

**Q17:** Create an accessible modal component.

<details>
<summary>Solution</summary>

```jsx
import { useEffect, useRef } from 'react';
import { createPortal } from 'react-dom';

function AccessibleModal({ isOpen, onClose, title, children }) {
  const modalRef = useRef(null);
  const previousFocusRef = useRef(null);
  
  useEffect(() => {
    if (isOpen) {
      // Store previously focused element
      previousFocusRef.current = document.activeElement;
      
      // Prevent body scroll
      document.body.style.overflow = 'hidden';
      
      // Focus first focusable element
      const focusableElements = modalRef.current?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      );
      
      focusableElements?.[0]?.focus();
      
      // Setup focus trap
      const handleTab = (e) => {
        if (e.key !== 'Tab') return;
        
        const firstElement = focusableElements[0];
        const lastElement = focusableElements[focusableElements.length - 1];
        
        if (e.shiftKey && document.activeElement === firstElement) {
          e.preventDefault();
          lastElement.focus();
        } else if (!e.shiftKey && document.activeElement === lastElement) {
          e.preventDefault();
          firstElement.focus();
        }
      };
      
      document.addEventListener('keydown', handleTab);
      
      return () => {
        // Restore focus
        previousFocusRef.current?.focus();
        
        // Restore body scroll
        document.body.style.overflow = '';
        
        document.removeEventListener('keydown', handleTab);
      };
    }
  }, [isOpen]);
  
  // Handle Escape key
  useEffect(() => {
    const handleEscape = (e) => {
      if (e.key === 'Escape') {
        onClose();
      }
    };
    
    if (isOpen) {
      document.addEventListener('keydown', handleEscape);
      return () => document.removeEventListener('keydown', handleEscape);
    }
  }, [isOpen, onClose]);
  
  if (!isOpen) return null;
  
  return createPortal(
    <div
      className="modal-overlay"
      onClick={onClose}
      role="dialog"
      aria-modal="true"
      aria-labelledby="modal-title"
      aria-describedby="modal-description"
    >
      <div
        ref={modalRef}
        className="modal-content"
        onClick={(e) => e.stopPropagation()}
      >
        <div className="modal-header">
          <h2 id="modal-title">{title}</h2>
          <button
            onClick={onClose}
            aria-label="Close modal"
            className="modal-close"
          >
            <span aria-hidden="true">×</span>
          </button>
        </div>
        
        <div id="modal-description" className="modal-body">
          {children}
        </div>
      </div>
    </div>,
    document.body
  );
}

// Usage
function App() {
  const [isOpen, setIsOpen] = useState(false);
  
  return (
    <>
      <button onClick={() => setIsOpen(true)}>
        Open Modal
      </button>
      
      <AccessibleModal
        isOpen={isOpen}
        onClose={() => setIsOpen(false)}
        title="Accessible Modal"
      >
        <p>This is an accessible modal with:</p>
        <ul>
          <li>Focus trap</li>
          <li>Keyboard navigation</li>
          <li>ARIA attributes</li>
          <li>Escape key support</li>
        </ul>
      </AccessibleModal>
    </>
  );
}
```
</details>

---

## Architecture Quizzes

### Quiz 11: Micro-Frontends

**Q18:** Implement a simple micro-frontend container.

<details>
<summary>Solution</summary>

```javascript
// Micro-Frontend Registry
class MicroFrontendRegistry {
  constructor() {
    this.apps = new Map();
  }
  
  register(name, { mount, unmount, routes }) {
    this.apps.set(name, { mount, unmount, routes });
  }
  
  get(name) {
    return this.apps.get(name);
  }
  
  getByRoute(route) {
    for (let [name, app] of this.apps) {
      if (app.routes.some(r => route.startsWith(r))) {
        return { name, app };
      }
    }
    return null;
  }
}

// Container App
class MicroFrontendContainer {
  constructor(registry) {
    this.registry = registry;
    this.currentApp = null;
    this.container = document.getElementById('mfe-container');
  }
  
  async loadApp(name, data = {}) {
    // Unmount current app
    if (this.currentApp) {
      const currentMFE = this.registry.get(this.currentApp);
      await currentMFE.unmount(this.container);
    }
    
    // Mount new app
    const mfe = this.registry.get(name);
    if (!mfe) {
      throw new Error(`Micro-frontend ${name} not found`);
    }
    
    await mfe.mount(this.container, data);
    this.currentApp = name;
  }
  
  navigateTo(route) {
    const match = this.registry.getByRoute(route);
    
    if (match) {
      this.loadApp(match.name, { route });
      window.history.pushState({}, '', route);
    }
  }
}

// Micro-Frontend 1: Header
const headerMFE = {
  mount: (container, data) => {
    const header = document.createElement('header');
    header.innerHTML = '<h1>My App Header</h1>';
    container.appendChild(header);
  },
  
  unmount: (container) => {
    container.innerHTML = '';
  },
  
  routes: ['/header'],
};

// Micro-Frontend 2: Products
const productsMFE = {
  mount: async (container, data) => {
    const products = await fetch('/api/products').then(r => r.json());
    
    const div = document.createElement('div');
    div.innerHTML = `
      <h2>Products</h2>
      <ul>
        ${products.map(p => `<li>${p.name}</li>`).join('')}
      </ul>
    `;
    
    container.appendChild(div);
  },
  
  unmount: (container) => {
    container.innerHTML = '';
  },
  
  routes: ['/products'],
};

// Setup
const registry = new MicroFrontendRegistry();
registry.register('header', headerMFE);
registry.register('products', productsMFE);

const container = new MicroFrontendContainer(registry);

// Navigation
document.querySelectorAll('[data-route]').forEach(link => {
  link.addEventListener('click', (e) => {
    e.preventDefault();
    container.navigateTo(link.dataset.route);
  });
});
```
</details>

---

## Frontend Deep Dive Quizzes

### Quiz 12: Browser Internals

**Q19:** Explain and optimize this slow code.

<details>
<summary>Solution</summary>

```javascript
// ❌ BAD: Causes layout thrashing
function badAnimate() {
  for (let i = 0; i < 100; i++) {
    const element = document.getElementById(`item-${i}`);
    element.style.top = element.offsetTop + 1 + 'px'; // Read, then write!
  }
}

// ✅ GOOD: Batch reads and writes
function goodAnimate() {
  const elements = [];
  
  // Read phase
  for (let i = 0; i < 100; i++) {
    const element = document.getElementById(`item-${i}`);
    elements.push({
      element,
      top: element.offsetTop,
    });
  }
  
  // Write phase
  elements.forEach(({ element, top }) => {
    element.style.top = top + 1 + 'px';
  });
}

// ✅ BEST: Use transform (composite-only)
function bestAnimate() {
  for (let i = 0; i < 100; i++) {
    const element = document.getElementById(`item-${i}`);
    const currentTransform = element.style.transform || 'translateY(0px)';
    const match = currentTransform.match(/translateY\((\d+)px\)/);
    const currentY = match ? parseInt(match[1]) : 0;
    
    element.style.transform = `translateY(${currentY + 1}px)`;
  }
}

// ✅ ULTIMATE: RequestAnimationFrame + transform
function ultimateAnimate() {
  let y = 0;
  
  function animate() {
    for (let i = 0; i < 100; i++) {
      const element = document.getElementById(`item-${i}`);
      element.style.transform = `translateY(${y}px)`;
    }
    
    y++;
    
    if (y < 500) {
      requestAnimationFrame(animate);
    }
  }
  
  requestAnimationFrame(animate);
}
```
</details>

**Q20:** Implement debounce and throttle.

<details>
<summary>Solution</summary>

```javascript
// Debounce: Wait until action stops
function debounce(func, delay) {
  let timeoutId;
  
  return function(...args) {
    clearTimeout(timeoutId);
    
    timeoutId = setTimeout(() => {
      func.apply(this, args);
    }, delay);
  };
}

// Throttle: Execute at most once per interval
function throttle(func, limit) {
  let inThrottle;
  
  return function(...args) {
    if (!inThrottle) {
      func.apply(this, args);
      inThrottle = true;
      
      setTimeout(() => {
        inThrottle = false;
      }, limit);
    }
  };
}

// Advanced throttle with leading and trailing
function throttleAdvanced(func, limit, options = {}) {
  let timeout;
  let previous = 0;
  const { leading = true, trailing = true } = options;
  
  return function(...args) {
    const now = Date.now();
    
    if (!previous && !leading) {
      previous = now;
    }
    
    const remaining = limit - (now - previous);
    
    if (remaining <= 0 || remaining > limit) {
      if (timeout) {
        clearTimeout(timeout);
        timeout = null;
      }
      
      previous = now;
      func.apply(this, args);
    } else if (!timeout && trailing) {
      timeout = setTimeout(() => {
        previous = leading ? Date.now() : 0;
        timeout = null;
        func.apply(this, args);
      }, remaining);
    }
  };
}

// Usage examples
const handleSearch = debounce((query) => {
  console.log('Searching for:', query);
}, 300);

const handleScroll = throttle(() => {
  console.log('Scroll event');
}, 100);

// Input: user types "hello"
// Without debounce: 5 API calls (h, e, l, l, o)
// With debounce(300ms): 1 API call after user stops typing

// Scroll event (fires 100 times/sec)
// Without throttle: 100 logs/sec
// With throttle(100ms): 10 logs/sec
```
</details>

---

## Mixed Topic Challenges

### Challenge 1: Build a Custom React Hook

**Q21:** Create a `useLocalStorage` hook with sync across tabs.

<details>
<summary>Solution</summary>

```jsx
import { useState, useEffect, useCallback } from 'react';

function useLocalStorage(key, initialValue) {
  // Get initial value
  const [storedValue, setStoredValue] = useState(() => {
    try {
      const item = window.localStorage.getItem(key);
      return item ? JSON.parse(item) : initialValue;
    } catch (error) {
      console.error(error);
      return initialValue;
    }
  });

  // Update localStorage when value changes
  const setValue = useCallback(
    (value) => {
      try {
        // Allow value to be a function (like useState)
        const valueToStore =
          value instanceof Function ? value(storedValue) : value;

        setStoredValue(valueToStore);
        window.localStorage.setItem(key, JSON.stringify(valueToStore));

        // Trigger storage event manually for same window
        window.dispatchEvent(
          new StorageEvent('storage', {
            key,
            newValue: JSON.stringify(valueToStore),
            oldValue: JSON.stringify(storedValue),
          })
        );
      } catch (error) {
        console.error(error);
      }
    },
    [key, storedValue]
  );

  // Sync across tabs
  useEffect(() => {
    const handleStorageChange = (e) => {
      if (e.key === key && e.newValue !== null) {
        try {
          setStoredValue(JSON.parse(e.newValue));
        } catch (error) {
          console.error(error);
        }
      }
    };

    window.addEventListener('storage', handleStorageChange);
    return () => window.removeEventListener('storage', handleStorageChange);
  }, [key]);

  return [storedValue, setValue];
}

// Usage
function ThemeToggle() {
  const [theme, setTheme] = useLocalStorage('theme', 'light');

  return (
    <button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
      Current theme: {theme}
    </button>
  );
}
// Opens in multiple tabs - all stay synced!
```
</details>

### Challenge 2: Implement Virtual DOM

**Q22:** Create a simple Virtual DOM implementation.

<details>
<summary>Solution</summary>

```javascript
// Virtual DOM node
function createElement(type, props = {}, ...children) {
  return {
    type,
    props,
    children: children.flat(),
  };
}

// Convert vDOM to real DOM
function render(vNode) {
  if (typeof vNode === 'string' || typeof vNode === 'number') {
    return document.createTextNode(vNode);
  }

  const el = document.createElement(vNode.type);

  // Set properties
  Object.entries(vNode.props || {}).forEach(([key, value]) => {
    if (key.startsWith('on')) {
      const event = key.slice(2).toLowerCase();
      el.addEventListener(event, value);
    } else {
      el.setAttribute(key, value);
    }
  });

  // Render children
  vNode.children.forEach((child) => {
    el.appendChild(render(child));
  });

  return el;
}

// Diff algorithm
function diff(oldVNode, newVNode) {
  // Different types - replace
  if (oldVNode.type !== newVNode.type) {
    return { type: 'REPLACE', newVNode };
  }

  // Props changed
  const propsPatches = diffProps(oldVNode.props, newVNode.props);
  if (propsPatches.length > 0) {
    return { type: 'UPDATE_PROPS', patches: propsPatches };
  }

  // Children changed
  const childrenPatches = diffChildren(oldVNode.children, newVNode.children);
  if (childrenPatches.length > 0) {
    return { type: 'UPDATE_CHILDREN', patches: childrenPatches };
  }

  return null;
}

function diffProps(oldProps, newProps) {
  const patches = [];

  // Check for changed or removed props
  Object.keys(oldProps).forEach((key) => {
    if (!(key in newProps)) {
      patches.push({ type: 'REMOVE', key });
    } else if (oldProps[key] !== newProps[key]) {
      patches.push({ type: 'UPDATE', key, value: newProps[key] });
    }
  });

  // Check for added props
  Object.keys(newProps).forEach((key) => {
    if (!(key in oldProps)) {
      patches.push({ type: 'ADD', key, value: newProps[key] });
    }
  });

  return patches;
}

function diffChildren(oldChildren, newChildren) {
  const patches = [];
  const maxLen = Math.max(oldChildren.length, newChildren.length);

  for (let i = 0; i < maxLen; i++) {
    patches.push(diff(oldChildren[i], newChildren[i]));
  }

  return patches;
}

// Patch real DOM
function patch(parent, patches, index = 0) {
  if (!patches) return;

  const el = parent.childNodes[index];

  switch (patches.type) {
    case 'REPLACE':
      parent.replaceChild(render(patches.newVNode), el);
      break;

    case 'UPDATE_PROPS':
      patches.patches.forEach((propPatch) => {
        if (propPatch.type === 'REMOVE') {
          el.removeAttribute(propPatch.key);
        } else {
          el.setAttribute(propPatch.key, propPatch.value);
        }
      });
      break;

    case 'UPDATE_CHILDREN':
      patches.patches.forEach((childPatch, i) => {
        patch(el, childPatch, i);
      });
      break;
  }
}

// Usage
const oldVDOM = createElement(
  'div',
  { class: 'container' },
  createElement('h1', {}, 'Hello'),
  createElement('p', {}, 'World')
);

const newVDOM = createElement(
  'div',
  { class: 'container' },
  createElement('h1', {}, 'Hello'),
  createElement('p', {}, 'React!') // Changed
);

const patches = diff(oldVDOM, newVDOM);
// Apply patches to real DOM
patch(document.getElementById('root'), patches);
```
</details>

---

## Interview Questions

### Coding Interview Questions

**Q23:** Implement Promise.all()

<details>
<summary>Solution</summary>

```javascript
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    if (!Array.isArray(promises)) {
      return reject(new TypeError('Argument must be an array'));
    }

    const results = [];
    let completedCount = 0;

    if (promises.length === 0) {
      return resolve(results);
    }

    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then((value) => {
          results[index] = value;
          completedCount++;

          if (completedCount === promises.length) {
            resolve(results);
          }
        })
        .catch((error) => {
          reject(error);
        });
    });
  });
}

// Test
const p1 = Promise.resolve(1);
const p2 = new Promise((resolve) => setTimeout(() => resolve(2), 1000));
const p3 = Promise.resolve(3);

promiseAll([p1, p2, p3]).then(console.log); // [1, 2, 3] after 1 second
```
</details>

**Q24:** Deep clone an object.

<details>
<summary>Solution</summary>

```javascript
function deepClone(obj, hash = new WeakMap()) {
  // Handle primitives and null
  if (obj === null || typeof obj !== 'object') {
    return obj;
  }

  // Handle circular references
  if (hash.has(obj)) {
    return hash.get(obj);
  }

  // Handle Date
  if (obj instanceof Date) {
    return new Date(obj);
  }

  // Handle RegExp
  if (obj instanceof RegExp) {
    return new RegExp(obj.source, obj.flags);
  }

  // Handle Array
  if (Array.isArray(obj)) {
    const arrCopy = [];
    hash.set(obj, arrCopy);

    obj.forEach((item, index) => {
      arrCopy[index] = deepClone(item, hash);
    });

    return arrCopy;
  }

  // Handle Object
  const objCopy = {};
  hash.set(obj, objCopy);

  Object.keys(obj).forEach((key) => {
    objCopy[key] = deepClone(obj[key], hash);
  });

  return objCopy;
}

// Test
const original = {
  name: 'John',
  address: {
    city: 'New York',
  },
  hobbies: ['reading', 'coding'],
  date: new Date(),
};

original.self = original; // Circular reference

const cloned = deepClone(original);
console.log(cloned === original); // false
console.log(cloned.address === original.address); // false
console.log(cloned.self === cloned); // true (circular preserved)
```
</details>

**Q25:** Flatten a nested array.

<details>
<summary>Solution</summary>

```javascript
// Recursive solution
function flattenRecursive(arr) {
  const result = [];

  arr.forEach((item) => {
    if (Array.isArray(item)) {
      result.push(...flattenRecursive(item));
    } else {
      result.push(item);
    }
  });

  return result;
}

// Iterative solution
function flattenIterative(arr) {
  const stack = [...arr];
  const result = [];

  while (stack.length) {
    const item = stack.pop();

    if (Array.isArray(item)) {
      stack.push(...item);
    } else {
      result.unshift(item);
    }
  }

  return result;
}

// Using reduce
function flattenReduce(arr) {
  return arr.reduce((acc, item) => {
    return acc.concat(Array.isArray(item) ? flattenReduce(item) : item);
  }, []);
}

// Depth-limited flatten
function flattenDepth(arr, depth = 1) {
  if (depth === 0) return arr;

  return arr.reduce((acc, item) => {
    return acc.concat(
      Array.isArray(item) ? flattenDepth(item, depth - 1) : item
    );
  }, []);
}

// Test
const nested = [1, [2, [3, [4]], 5]];
console.log(flattenRecursive(nested)); // [1, 2, 3, 4, 5]
console.log(flattenDepth(nested, 1)); // [1, 2, [3, [4]], 5]
console.log(flattenDepth(nested, 2)); // [1, 2, 3, [4], 5]
```
</details>

---

## Final Challenge

### Build a Complete Feature

**Q26:** Create a complete autocomplete component with:
- Debounced search
- Loading states
- Keyboard navigation
- Accessibility
- Caching

<details>
<summary>Full Solution</summary>

```jsx
import { useState, useEffect, useRef, useCallback } from 'react';

// Debounce hook
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}

// Cache manager
class SearchCache {
  constructor(maxSize = 50) {
    this.cache = new Map();
    this.maxSize = maxSize;
  }

  get(key) {
    return this.cache.get(key);
  }

  set(key, value) {
    if (this.cache.size >= this.maxSize) {
      const firstKey = this.cache.keys().next().value;
      this.cache.delete(firstKey);
    }
    this.cache.set(key, value);
  }

  clear() {
    this.cache.clear();
  }
}

const searchCache = new SearchCache();

// Autocomplete component
function Autocomplete({ fetchSuggestions, placeholder, onSelect }) {
  const [inputValue, setInputValue] = useState('');
  const [suggestions, setSuggestions] = useState([]);
  const [loading, setLoading] = useState(false);
  const [isOpen, setIsOpen] = useState(false);
  const [selectedIndex, setSelectedIndex] = useState(-1);

  const inputRef = useRef(null);
  const listRef = useRef(null);

  const debouncedQuery = useDebounce(inputValue, 300);

  // Fetch suggestions
  useEffect(() => {
    if (!debouncedQuery.trim()) {
      setSuggestions([]);
      setIsOpen(false);
      return;
    }

    // Check cache
    const cached = searchCache.get(debouncedQuery);
    if (cached) {
      setSuggestions(cached);
      setIsOpen(true);
      setLoading(false);
      return;
    }

    // Fetch from API
    setLoading(true);

    fetchSuggestions(debouncedQuery)
      .then((results) => {
        setSuggestions(results);
        searchCache.set(debouncedQuery, results);
        setIsOpen(true);
      })
      .catch((error) => {
        console.error('Search error:', error);
        setSuggestions([]);
      })
      .finally(() => {
        setLoading(false);
      });
  }, [debouncedQuery, fetchSuggestions]);

  // Keyboard navigation
  const handleKeyDown = useCallback(
    (e) => {
      if (!isOpen) return;

      switch (e.key) {
        case 'ArrowDown':
          e.preventDefault();
          setSelectedIndex((prev) =>
            prev < suggestions.length - 1 ? prev + 1 : prev
          );
          break;

        case 'ArrowUp':
          e.preventDefault();
          setSelectedIndex((prev) => (prev > 0 ? prev - 1 : -1));
          break;

        case 'Enter':
          e.preventDefault();
          if (selectedIndex >= 0) {
            handleSelect(suggestions[selectedIndex]);
          }
          break;

        case 'Escape':
          setIsOpen(false);
          setSelectedIndex(-1);
          break;

        default:
          break;
      }
    },
    [isOpen, suggestions, selectedIndex]
  );

  // Scroll selected item into view
  useEffect(() => {
    if (selectedIndex >= 0 && listRef.current) {
      const selectedElement = listRef.current.children[selectedIndex];
      selectedElement?.scrollIntoView({
        block: 'nearest',
      });
    }
  }, [selectedIndex]);

  const handleSelect = (item) => {
    setInputValue(item.label);
    setIsOpen(false);
    setSelectedIndex(-1);
    onSelect?.(item);
    inputRef.current?.focus();
  };

  // Close on outside click
  useEffect(() => {
    const handleClickOutside = (e) => {
      if (inputRef.current && !inputRef.current.contains(e.target)) {
        setIsOpen(false);
      }
    };

    document.addEventListener('mousedown', handleClickOutside);
    return () => document.removeEventListener('mousedown', handleClickOutside);
  }, []);

  return (
    <div className="autocomplete-container" ref={inputRef}>
      <div className="input-wrapper">
        <input
          type="text"
          value={inputValue}
          onChange={(e) => setInputValue(e.target.value)}
          onKeyDown={handleKeyDown}
          placeholder={placeholder}
          aria-autocomplete="list"
          aria-controls="autocomplete-listbox"
          aria-expanded={isOpen}
          aria-activedescendant={
            selectedIndex >= 0 ? `option-${selectedIndex}` : undefined
          }
          className="autocomplete-input"
        />
        {loading && <span className="loading-spinner">⏳</span>}
      </div>

      {isOpen && (
        <ul
          ref={listRef}
          id="autocomplete-listbox"
          role="listbox"
          className="suggestions-list"
        >
          {suggestions.length === 0 ? (
            <li className="no-results">No results found</li>
          ) : (
            suggestions.map((item, index) => (
              <li
                key={item.id}
                id={`option-${index}`}
                role="option"
                aria-selected={index === selectedIndex}
                className={`suggestion-item ${
                  index === selectedIndex ? 'selected' : ''
                }`}
                onClick={() => handleSelect(item)}
                onMouseEnter={() => setSelectedIndex(index)}
              >
                {item.label}
              </li>
            ))
          )}
        </ul>
      )}
    </div>
  );
}

// Usage
function App() {
  const fetchSuggestions = async (query) => {
    const response = await fetch(`/api/search?q=${query}`);
    return response.json();
  };

  const handleSelect = (item) => {
    console.log('Selected:', item);
  };

  return (
    <div>
      <h1>Search</h1>
      <Autocomplete
        fetchSuggestions={fetchSuggestions}
        placeholder="Search..."
        onSelect={handleSelect}
      />
    </div>
  );
}

export default App;
```

```css
/* Styles */
.autocomplete-container {
  position: relative;
  width: 300px;
}

.input-wrapper {
  position: relative;
}

.autocomplete-input {
  width: 100%;
  padding: 10px 40px 10px 10px;
  border: 2px solid #e0e0e0;
  border-radius: 4px;
  font-size: 16px;
  outline: none;
  transition: border-color 0.2s;
}

.autocomplete-input:focus {
  border-color: #2196f3;
}

.loading-spinner {
  position: absolute;
  right: 10px;
  top: 50%;
  transform: translateY(-50%);
}

.suggestions-list {
  position: absolute;
  top: 100%;
  left: 0;
  right: 0;
  margin: 4px 0 0 0;
  padding: 0;
  list-style: none;
  background: white;
  border: 1px solid #e0e0e0;
  border-radius: 4px;
  max-height: 300px;
  overflow-y: auto;
  box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
  z-index: 1000;
}

.suggestion-item {
  padding: 10px;
  cursor: pointer;
  transition: background-color 0.2s;
}

.suggestion-item:hover,
.suggestion-item.selected {
  background-color: #f5f5f5;
}

.suggestion-item.selected {
  background-color: #e3f2fd;
}

.no-results {
  padding: 10px;
  color: #757575;
  text-align: center;
}
```

</details>

---

## Scoring Guide

- **Data Structures (10 points)**: 2 points per correct implementation
- **Algorithms (15 points)**: 2-3 points per problem
- **Design Patterns (10 points)**: 2 points per pattern implementation
- **System Design (15 points)**: Full component architecture
- **Performance (10 points)**: Optimization techniques
- **Total: 60 points**

### Levels:
- **Beginner**: 0-20 points
- **Intermediate**: 21-35 points
- **Advanced**: 36-50 points
- **Expert**: 51-60 points

---

**Previous:** [← Frontend Deep Dive](../06-frontend-deep-dive/README.md) | **Home:** [Main README](../README.md)

