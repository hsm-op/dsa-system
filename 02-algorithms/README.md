# 🧮 Algorithms in React

> Master algorithmic thinking with real-world React implementations

## Table of Contents
1. [Time & Space Complexity](#time--space-complexity)
2. [Sorting Algorithms](#sorting-algorithms)
3. [Searching Algorithms](#searching-algorithms)
4. [Recursion](#recursion)
5. [Dynamic Programming](#dynamic-programming)
6. [Greedy Algorithms](#greedy-algorithms)
7. [String Algorithms](#string-algorithms)
8. [Optimization Techniques](#optimization-techniques)
9. [Daily Quiz](#daily-quiz)

---

## Time & Space Complexity

### Big O Notation

| Notation | Name | Example |
|----------|------|---------|
| O(1) | Constant | Array access |
| O(log n) | Logarithmic | Binary search |
| O(n) | Linear | Array iteration |
| O(n log n) | Linearithmic | Merge sort |
| O(n²) | Quadratic | Nested loops |
| O(2ⁿ) | Exponential | Recursive fibonacci |
| O(n!) | Factorial | Permutations |

### React Performance Analysis

```jsx
// O(1) - Constant Time
function ConstantComponent({ data }) {
  const firstItem = data[0]; // Always one operation
  return <div>{firstItem}</div>;
}

// O(n) - Linear Time
function LinearComponent({ items }) {
  return (
    <ul>
      {items.map(item => ( // Iterates through all items
        <li key={item.id}>{item.name}</li>
      ))}
    </ul>
  );
}

// O(n²) - Quadratic Time (AVOID!)
function QuadraticComponent({ users }) {
  return (
    <div>
      {users.map(user => (
        <div key={user.id}>
          {users.map(friend => ( // Nested loop
            <span key={friend.id}>{friend.name}</span>
          ))}
        </div>
      ))}
    </div>
  );
}

// Optimized O(n) version
function OptimizedComponent({ users, friendships }) {
  return (
    <div>
      {users.map(user => {
        const userFriends = friendships[user.id] || []; // O(1) lookup
        return (
          <div key={user.id}>
            {userFriends.map(friend => (
              <span key={friend.id}>{friend.name}</span>
            ))}
          </div>
        );
      })}
    </div>
  );
}
```

### Space Complexity in React

```jsx
// O(1) Space - Only using variables
function ConstantSpace({ value }) {
  const doubled = value * 2; // Single variable
  return <div>{doubled}</div>;
}

// O(n) Space - Creating new array
function LinearSpace({ items }) {
  const filtered = items.filter(item => item.active); // New array
  return <div>{filtered.length}</div>;
}

// Space optimization with useMemo
function OptimizedSpace({ items, filterFn }) {
  const filtered = useMemo(
    () => items.filter(filterFn),
    [items, filterFn]
  ); // Cached result
  
  return <div>{filtered.length}</div>;
}
```

---

## Sorting Algorithms

### Quick Sort Implementation

```jsx
function quickSort(arr) {
  if (arr.length <= 1) return arr;
  
  const pivot = arr[Math.floor(arr.length / 2)];
  const left = arr.filter(x => x < pivot);
  const middle = arr.filter(x => x === pivot);
  const right = arr.filter(x => x > pivot);
  
  return [...quickSort(left), ...middle, ...quickSort(right)];
}

// React Component with Sorting
function SortableList({ items: initialItems }) {
  const [items, setItems] = useState(initialItems);
  const [sortMethod, setSortMethod] = useState('none');

  const sortItems = (method) => {
    let sorted = [...items];
    
    switch(method) {
      case 'asc':
        sorted.sort((a, b) => a.price - b.price);
        break;
      case 'desc':
        sorted.sort((a, b) => b.price - a.price);
        break;
      case 'name':
        sorted.sort((a, b) => a.name.localeCompare(b.name));
        break;
      default:
        sorted = initialItems;
    }
    
    setItems(sorted);
    setSortMethod(method);
  };

  return (
    <div>
      <button onClick={() => sortItems('asc')}>Price: Low to High</button>
      <button onClick={() => sortItems('desc')}>Price: High to Low</button>
      <button onClick={() => sortItems('name')}>Name A-Z</button>
      
      <div>
        {items.map(item => (
          <div key={item.id}>
            {item.name} - ${item.price}
          </div>
        ))}
      </div>
    </div>
  );
}
```

### Visualizing Sort Algorithms

```jsx
function SortVisualizer() {
  const [array, setArray] = useState([64, 34, 25, 12, 22, 11, 90]);
  const [sorting, setSorting] = useState(false);
  const [currentStep, setCurrentStep] = useState([]);

  const bubbleSort = async () => {
    setSorting(true);
    const arr = [...array];
    
    for (let i = 0; i < arr.length; i++) {
      for (let j = 0; j < arr.length - i - 1; j++) {
        setCurrentStep([j, j + 1]); // Highlight comparing elements
        await new Promise(resolve => setTimeout(resolve, 300));
        
        if (arr[j] > arr[j + 1]) {
          [arr[j], arr[j + 1]] = [arr[j + 1], arr[j]];
          setArray([...arr]);
        }
      }
    }
    
    setCurrentStep([]);
    setSorting(false);
  };

  return (
    <div>
      <button onClick={bubbleSort} disabled={sorting}>
        Sort
      </button>
      <div style={{ display: 'flex', alignItems: 'flex-end', gap: '5px' }}>
        {array.map((value, index) => (
          <div
            key={index}
            style={{
              height: `${value * 3}px`,
              width: '40px',
              backgroundColor: currentStep.includes(index) ? 'red' : 'blue',
              transition: 'all 0.3s'
            }}
          >
            {value}
          </div>
        ))}
      </div>
    </div>
  );
}
```

---

## Searching Algorithms

### Binary Search

```jsx
function binarySearch(arr, target) {
  let left = 0;
  let right = arr.length - 1;
  
  while (left <= right) {
    const mid = Math.floor((left + right) / 2);
    
    if (arr[mid] === target) return mid;
    if (arr[mid] < target) left = mid + 1;
    else right = mid - 1;
  }
  
  return -1;
}

// React Searchable List
function SearchableList({ items }) {
  const [searchTerm, setSearchTerm] = useState('');
  
  // For large sorted datasets, use binary search
  const sortedItems = useMemo(
    () => [...items].sort((a, b) => a.name.localeCompare(b.name)),
    [items]
  );

  // For unsorted/small datasets, use filter
  const filteredItems = useMemo(() => {
    if (!searchTerm) return items;
    
    return items.filter(item =>
      item.name.toLowerCase().includes(searchTerm.toLowerCase())
    );
  }, [items, searchTerm]);

  return (
    <div>
      <input
        type="text"
        placeholder="Search..."
        value={searchTerm}
        onChange={(e) => setSearchTerm(e.target.value)}
      />
      
      <div>
        {filteredItems.map(item => (
          <div key={item.id}>{item.name}</div>
        ))}
      </div>
    </div>
  );
}
```

### Debounced Search (Optimization)

```jsx
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    return () => {
      clearTimeout(handler);
    };
  }, [value, delay]);

  return debouncedValue;
}

function OptimizedSearch({ onSearch }) {
  const [searchTerm, setSearchTerm] = useState('');
  const debouncedSearchTerm = useDebounce(searchTerm, 500);

  useEffect(() => {
    if (debouncedSearchTerm) {
      onSearch(debouncedSearchTerm);
    }
  }, [debouncedSearchTerm, onSearch]);

  return (
    <input
      type="text"
      value={searchTerm}
      onChange={(e) => setSearchTerm(e.target.value)}
      placeholder="Search..."
    />
  );
}
```

---

## Recursion

### Theory
Recursion is when a function calls itself. Every recursive function needs:
1. Base case (stopping condition)
2. Recursive case (function calling itself)

### React Use Cases

#### 1. Recursive Component Rendering

```jsx
// Nested menu structure
function MenuItem({ item }) {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <div>
      <div onClick={() => setIsOpen(!isOpen)}>
        {item.label}
        {item.children && (isOpen ? ' ▼' : ' ▶')}
      </div>
      
      {isOpen && item.children && (
        <div style={{ marginLeft: '20px' }}>
          {item.children.map(child => (
            <MenuItem key={child.id} item={child} />
          ))}
        </div>
      )}
    </div>
  );
}

const menuData = {
  id: 1,
  label: 'File',
  children: [
    {
      id: 2,
      label: 'New',
      children: [
        { id: 3, label: 'File' },
        { id: 4, label: 'Folder' }
      ]
    },
    { id: 5, label: 'Open' }
  ]
};
```

#### 2. Fibonacci Sequence

```jsx
// Basic recursion (exponential time)
function fibonacci(n) {
  if (n <= 1) return n;
  return fibonacci(n - 1) + fibonacci(n - 2);
}

// Memoized version (linear time)
function useFibonacci() {
  const cache = useRef(new Map());

  const fibonacci = useCallback((n) => {
    if (n <= 1) return n;
    
    if (cache.current.has(n)) {
      return cache.current.get(n);
    }
    
    const result = fibonacci(n - 1) + fibonacci(n - 2);
    cache.current.set(n, result);
    return result;
  }, []);

  return fibonacci;
}

function FibonacciCalculator() {
  const [n, setN] = useState(10);
  const fibonacci = useFibonacci();
  const result = useMemo(() => fibonacci(n), [n, fibonacci]);

  return (
    <div>
      <input
        type="number"
        value={n}
        onChange={(e) => setN(Number(e.target.value))}
      />
      <p>Fibonacci({n}) = {result}</p>
    </div>
  );
}
```

#### 3. Flatten Nested Arrays

```jsx
function flattenArray(arr) {
  return arr.reduce((flat, item) => {
    return flat.concat(
      Array.isArray(item) ? flattenArray(item) : item
    );
  }, []);
}

// React component for nested categories
function CategoryFlattener({ categories }) {
  const flatCategories = useMemo(
    () => flattenArray(categories),
    [categories]
  );

  return (
    <div>
      <h3>All Categories:</h3>
      {flatCategories.map(cat => (
        <div key={cat.id}>{cat.name}</div>
      ))}
    </div>
  );
}
```

---

## Dynamic Programming

### Theory
Dynamic Programming optimizes recursive solutions by:
1. Memoization (top-down)
2. Tabulation (bottom-up)

### React Use Cases

#### 1. Longest Common Subsequence

```jsx
function longestCommonSubsequence(text1, text2) {
  const m = text1.length;
  const n = text2.length;
  const dp = Array(m + 1).fill(null).map(() => Array(n + 1).fill(0));

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (text1[i - 1] === text2[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
      } else {
        dp[i][j] = Math.max(dp[i - 1][j], dp[i][j - 1]);
      }
    }
  }

  return dp[m][n];
}

// Text diff component
function TextDiff({ original, modified }) {
  const similarity = useMemo(() => {
    const lcs = longestCommonSubsequence(original, modified);
    const maxLength = Math.max(original.length, modified.length);
    return ((lcs / maxLength) * 100).toFixed(2);
  }, [original, modified]);

  return (
    <div>
      <p>Similarity: {similarity}%</p>
      <div>Original: {original}</div>
      <div>Modified: {modified}</div>
    </div>
  );
}
```

#### 2. Knapsack Problem (Resource Optimization)

```jsx
function knapsack(items, capacity) {
  const n = items.length;
  const dp = Array(n + 1).fill(null).map(() => Array(capacity + 1).fill(0));

  for (let i = 1; i <= n; i++) {
    for (let w = 1; w <= capacity; w++) {
      if (items[i - 1].weight <= w) {
        dp[i][w] = Math.max(
          dp[i - 1][w],
          dp[i - 1][w - items[i - 1].weight] + items[i - 1].value
        );
      } else {
        dp[i][w] = dp[i - 1][w];
      }
    }
  }

  return dp[n][capacity];
}

// Bundle size optimizer
function BundleOptimizer({ modules, maxSize }) {
  const optimalValue = useMemo(
    () => knapsack(modules, maxSize),
    [modules, maxSize]
  );

  return (
    <div>
      <h3>Bundle Optimization</h3>
      <p>Maximum value with {maxSize}KB: {optimalValue}</p>
    </div>
  );
}
```

---

## Greedy Algorithms

### Activity Selection

```jsx
function activitySelection(activities) {
  // Sort by end time
  const sorted = [...activities].sort((a, b) => a.end - b.end);
  const selected = [sorted[0]];

  for (let i = 1; i < sorted.length; i++) {
    if (sorted[i].start >= selected[selected.length - 1].end) {
      selected.push(sorted[i]);
    }
  }

  return selected;
}

// Meeting room scheduler
function MeetingScheduler({ meetings }) {
  const scheduled = useMemo(
    () => activitySelection(meetings),
    [meetings]
  );

  return (
    <div>
      <h3>Scheduled Meetings ({scheduled.length})</h3>
      {scheduled.map(meeting => (
        <div key={meeting.id}>
          {meeting.name}: {meeting.start} - {meeting.end}
        </div>
      ))}
    </div>
  );
}
```

---

## String Algorithms

### Pattern Matching

```jsx
// KMP Algorithm
function buildLPS(pattern) {
  const lps = [0];
  let len = 0;
  let i = 1;

  while (i < pattern.length) {
    if (pattern[i] === pattern[len]) {
      len++;
      lps[i] = len;
      i++;
    } else {
      if (len !== 0) {
        len = lps[len - 1];
      } else {
        lps[i] = 0;
        i++;
      }
    }
  }

  return lps;
}

function kmpSearch(text, pattern) {
  const lps = buildLPS(pattern);
  const matches = [];
  let i = 0; // text index
  let j = 0; // pattern index

  while (i < text.length) {
    if (pattern[j] === text[i]) {
      i++;
      j++;
    }

    if (j === pattern.length) {
      matches.push(i - j);
      j = lps[j - 1];
    } else if (i < text.length && pattern[j] !== text[i]) {
      if (j !== 0) {
        j = lps[j - 1];
      } else {
        i++;
      }
    }
  }

  return matches;
}

// Text highlighter component
function TextHighlighter({ text, searchTerm }) {
  const matches = useMemo(
    () => kmpSearch(text, searchTerm),
    [text, searchTerm]
  );

  const highlightedText = useMemo(() => {
    if (!searchTerm || matches.length === 0) return text;

    let result = '';
    let lastIndex = 0;

    matches.forEach(index => {
      result += text.slice(lastIndex, index);
      result += `<mark>${text.slice(index, index + searchTerm.length)}</mark>`;
      lastIndex = index + searchTerm.length;
    });

    result += text.slice(lastIndex);
    return result;
  }, [text, searchTerm, matches]);

  return (
    <div dangerouslySetInnerHTML={{ __html: highlightedText }} />
  );
}
```

---

## Optimization Techniques

### 1. Memoization

```jsx
// Expensive computation
function expensiveOperation(data) {
  console.log('Computing...');
  return data.reduce((acc, item) => acc + item.value, 0);
}

function OptimizedComponent({ data }) {
  // Only recomputes when data changes
  const result = useMemo(
    () => expensiveOperation(data),
    [data]
  );

  return <div>Total: {result}</div>;
}
```

### 2. Windowing/Virtualization

```jsx
function VirtualizedList({ items, itemHeight, containerHeight }) {
  const [scrollTop, setScrollTop] = useState(0);

  const startIndex = Math.floor(scrollTop / itemHeight);
  const endIndex = Math.min(
    startIndex + Math.ceil(containerHeight / itemHeight),
    items.length
  );

  const visibleItems = items.slice(startIndex, endIndex);
  const offsetY = startIndex * itemHeight;

  return (
    <div
      style={{ height: containerHeight, overflow: 'auto' }}
      onScroll={(e) => setScrollTop(e.target.scrollTop)}
    >
      <div style={{ height: items.length * itemHeight, position: 'relative' }}>
        <div style={{ transform: `translateY(${offsetY}px)` }}>
          {visibleItems.map((item, index) => (
            <div key={startIndex + index} style={{ height: itemHeight }}>
              {item}
            </div>
          ))}
        </div>
      </div>
    </div>
  );
}
```

### 3. Throttling

```jsx
function useThrottle(callback, delay) {
  const lastRan = useRef(Date.now());

  return useCallback((...args) => {
    const now = Date.now();
    
    if (now - lastRan.current >= delay) {
      callback(...args);
      lastRan.current = now;
    }
  }, [callback, delay]);
}

function ScrollTracker() {
  const [scrollPosition, setScrollPosition] = useState(0);

  const handleScroll = useThrottle(() => {
    setScrollPosition(window.scrollY);
  }, 100);

  useEffect(() => {
    window.addEventListener('scroll', handleScroll);
    return () => window.removeEventListener('scroll', handleScroll);
  }, [handleScroll]);

  return <div>Scroll Position: {scrollPosition}px</div>;
}
```

---

## Daily Quiz

### Quiz 1: Complexity
**Question 1:** What's the time complexity of Array.prototype.sort() in JavaScript?
<details>
<summary>Answer</summary>
O(n log n) - Modern JavaScript engines use Timsort (a hybrid of merge sort and insertion sort).
</details>

**Question 2:** Why is useMemo important for performance?
<details>
<summary>Answer</summary>
useMemo prevents expensive recalculations on every render by caching the result and only recomputing when dependencies change. Without it, expensive operations run on every render, even when inputs haven't changed.
</details>

### Quiz 2: Algorithms
**Question 3:** When should you use binary search vs linear search?
<details>
<summary>Answer</summary>
- Binary Search: O(log n) - Use when data is sorted and you need frequent searches
- Linear Search: O(n) - Use for unsorted data or single searches where sorting overhead isn't worth it
</details>

**Question 4:** Implement a function to find the second largest number in an array in O(n) time.
<details>
<summary>Answer</summary>

```javascript
function secondLargest(arr) {
  let first = -Infinity;
  let second = -Infinity;
  
  for (let num of arr) {
    if (num > first) {
      second = first;
      first = num;
    } else if (num > second && num < first) {
      second = num;
    }
  }
  
  return second;
}
```
</details>

### Quiz 3: Dynamic Programming
**Question 5:** What's the difference between memoization and tabulation?
<details>
<summary>Answer</summary>
- **Memoization** (top-down): Recursive approach that caches results of function calls
- **Tabulation** (bottom-up): Iterative approach that fills up a table from base cases

Memoization is easier to implement but uses recursion stack. Tabulation is more space-efficient.
</details>

---

## Practice Projects

### Project 1: Sort Visualizer
Build an interactive sorting algorithm visualizer showing bubble sort, quick sort, and merge sort.

### Project 2: Autocomplete Search
Implement an autocomplete with debouncing, highlighting, and fuzzy search.

### Project 3: Path Finding Visualizer
Create a grid-based pathfinding visualizer using Dijkstra's and A* algorithms.

### Project 4: Text Editor with Undo/Redo
Build a text editor with unlimited undo/redo using dynamic programming.

---

**Previous:** [← Data Structures](../01-data-structures/README.md) | **Next:** [Design Patterns →](../03-design-patterns/README.md)

