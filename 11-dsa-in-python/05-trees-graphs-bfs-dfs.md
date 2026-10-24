# 05. Trees, Graphs, BFS and DFS

> **Why this matters:** Trees and graphs are the most feared interview topic, yet they reduce to two traversals (DFS and BFS) plus a handful of patterns. Master the traversal templates and most problems become variations.

---

## 1. Concepts at a glance

```mermaid
flowchart TD
    G["Graph: nodes (vertices) + edges"] --> T["Tree: connected graph with no cycles<br/>n nodes, n-1 edges, one root"]
    T --> BT["Binary tree: each node has at most 2 children"]
    BT --> BST["Binary Search Tree: left < node < right<br/>inorder traversal gives sorted order"]
    G --> D["Directed vs undirected"]
    G --> W["Weighted vs unweighted"]
    G --> C["Cyclic vs acyclic (DAG)"]
```

| Term | Meaning |
|---|---|
| Depth of node | edges from the root |
| Height of tree | longest root-to-leaf path |
| Leaf | node with no children |
| Balanced tree | height O(log n) |
| Complete tree | all levels full except maybe the last (heap shape) |

---

## 2. Binary tree basics and traversals

```python
class TreeNode:
    def __init__(self, val=0, left=None, right=None):
        self.val, self.left, self.right = val, left, right

#        1
#       / \
#      2   3
#     / \   \
#    4   5   6
root = TreeNode(1,
        TreeNode(2, TreeNode(4), TreeNode(5)),
        TreeNode(3, None, TreeNode(6)))
```

### Depth-first traversals (recursive)

```mermaid
flowchart LR
    A["Preorder: node, left, right"] 
    B["Inorder: left, node, right"]
    C["Postorder: left, right, node"]
```

```python
def preorder(n):  return [n.val] + preorder(n.left) + preorder(n.right) if n else []
def inorder(n):   return inorder(n.left) + [n.val] + inorder(n.right) if n else []
def postorder(n): return postorder(n.left) + postorder(n.right) + [n.val] if n else []

print(preorder(root))     # [1, 2, 4, 5, 3, 6]
print(inorder(root))      # [4, 2, 5, 1, 3, 6]
print(postorder(root))    # [4, 5, 2, 6, 3, 1]
```

| Traversal | Typical use |
|---|---|
| Preorder | copy/serialize a tree, prefix expressions |
| Inorder | sorted output from a BST |
| Postorder | delete a tree, compute subtree answers (height, size), postfix expressions |

### Iterative DFS with an explicit stack (avoids recursion limit)

```python
def inorder_iterative(root):
    res, stack, cur = [], [], root
    while cur or stack:
        while cur:                      # go as far left as possible
            stack.append(cur)
            cur = cur.left
        cur = stack.pop()
        res.append(cur.val)
        cur = cur.right
    return res

print(inorder_iterative(root))          # [4, 2, 5, 1, 3, 6]
```

### Breadth-first (level order) with a queue

```python
from collections import deque

def level_order(root):
    if not root:
        return []
    res, q = [], deque([root])
    while q:
        level = []
        for _ in range(len(q)):         # process exactly one level
            node = q.popleft()
            level.append(node.val)
            if node.left:  q.append(node.left)
            if node.right: q.append(node.right)
        res.append(level)
    return res

print(level_order(root))                # [[1], [2, 3], [4, 5, 6]]
```

```mermaid
flowchart LR
    Q["queue: [1]"] --> L1["pop 1, push 2 3<br/>level [1]"] --> L2["pop 2 3, push 4 5 6<br/>level [2,3]"] --> L3["pop 4 5 6<br/>level [4,5,6]"]
```

---

## 3. The recursive tree mindset

Most tree problems: **solve for the children, combine at the node.** Define what the function returns, handle the `None` base case, combine.

```python
def max_depth(n):
    if not n:
        return 0
    return 1 + max(max_depth(n.left), max_depth(n.right))

def count_nodes(n):
    return 0 if not n else 1 + count_nodes(n.left) + count_nodes(n.right)

def is_symmetric(n):
    def mirror(a, b):
        if not a and not b: return True
        if not a or not b:  return False
        return a.val == b.val and mirror(a.left, b.right) and mirror(a.right, b.left)
    return mirror(n.left, n.right) if n else True

def invert(n):
    if n:
        n.left, n.right = invert(n.right), invert(n.left)
    return n

def has_path_sum(n, target):
    if not n:
        return False
    if not n.left and not n.right:
        return n.val == target
    return has_path_sum(n.left, target - n.val) or has_path_sum(n.right, target - n.val)

print(max_depth(root), count_nodes(root), is_symmetric(root), has_path_sum(root, 7))   # 3 6 False True
```

### Diameter of a tree (longest path between any two nodes)

At each node the best path through it is `left_height + right_height`. Compute heights bottom-up and track the best in a nonlocal variable.

```python
def diameter(root):
    best = 0
    def height(n):
        nonlocal best
        if not n:
            return 0
        l, r = height(n.left), height(n.right)
        best = max(best, l + r)
        return 1 + max(l, r)
    height(root)
    return best

print(diameter(root))                     # 4   (4-2-1-3-6)
```

### Lowest common ancestor (binary tree)

```python
def lca(n, p, q):
    if not n or n is p or n is q:
        return n
    left, right = lca(n.left, p, q), lca(n.right, p, q)
    return n if left and right else left or right

node4, node5 = root.left.left, root.left.right
print(lca(root, node4, node5).val)        # 2
print(lca(root, node4, root.right.right).val)    # 1
```

### Serialize and rebuild from traversals / construct from preorder + inorder

```python
def build_tree(preorder, inorder):
    if not preorder:
        return None
    root_val = preorder[0]
    mid = inorder.index(root_val)
    return TreeNode(root_val,
                    build_tree(preorder[1:mid + 1], inorder[:mid]),
                    build_tree(preorder[mid + 1:], inorder[mid + 1:]))

rebuilt = build_tree([1, 2, 4, 5, 3, 6], [4, 2, 5, 1, 3, 6])
print(level_order(rebuilt))               # [[1], [2, 3], [4, 5, 6]]
```

---

## 4. Binary Search Tree (BST)

Property: every node's left subtree < node < right subtree. Search/insert/delete are O(h): O(log n) if balanced, O(n) if degenerate (sorted insertions).

```python
def insert(root, val):
    if not root:
        return TreeNode(val)
    if val < root.val:
        root.left = insert(root.left, val)
    else:
        root.right = insert(root.right, val)
    return root

def search(root, val):
    while root and root.val != val:
        root = root.left if val < root.val else root.right
    return root

bst = None
for v in [8, 3, 10, 1, 6, 14, 4, 7]:
    bst = insert(bst, v)
print(inorder(bst))                       # [1, 3, 4, 6, 7, 8, 10, 14]   sorted!
print(bool(search(bst, 6)), bool(search(bst, 5)))     # True False

def is_valid_bst(n, lo=float("-inf"), hi=float("inf")):
    if not n:
        return True
    if not lo < n.val < hi:               # each node must fit within inherited bounds
        return False
    return is_valid_bst(n.left, lo, n.val) and is_valid_bst(n.right, n.val, hi)

print(is_valid_bst(bst), is_valid_bst(root))          # True False

def kth_smallest(root, k):                # inorder with early stop
    stack, cur = [], root
    while True:
        while cur:
            stack.append(cur); cur = cur.left
        cur = stack.pop()
        k -= 1
        if k == 0:
            return cur.val
        cur = cur.right

print(kth_smallest(bst, 3))               # 4

def sorted_array_to_bst(nums):            # balanced BST: pick the middle as root
    if not nums:
        return None
    mid = len(nums) // 2
    return TreeNode(nums[mid], sorted_array_to_bst(nums[:mid]), sorted_array_to_bst(nums[mid + 1:]))

print(max_depth(sorted_array_to_bst(list(range(15)))))      # 4
```

Common mistake in `is_valid_bst`: only comparing a node with its direct children. Bounds must propagate down.

Self-balancing trees (AVL, red-black) keep height O(log n); Python's stdlib has none (use `sortedcontainers.SortedList` or `bisect` on a list).

---

## 5. Graph representations

```mermaid
flowchart LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
```

| Representation | Space | Edge check | Neighbors | Use |
|---|---|---|---|---|
| **Adjacency list** `{node: [neighbors]}` | O(V + E) | O(degree) | O(degree) | default, sparse graphs |
| Adjacency matrix `[[0/1]]` | O(V²) | O(1) | O(V) | dense graphs |
| Edge list `[(u, v, w)]` | O(E) | O(E) | O(E) | Kruskal, Bellman-Ford |

```python
from collections import defaultdict, deque

edges = [("A", "B"), ("A", "C"), ("B", "D"), ("C", "D"), ("E", "F")]
graph = defaultdict(list)
for u, v in edges:
    graph[u].append(v)
    graph[v].append(u)                    # undirected: add both directions (skip for directed)
print(dict(graph))
# {'A': ['B', 'C'], 'B': ['A', 'D'], 'C': ['A', 'D'], 'D': ['B', 'C'], 'E': ['F'], 'F': ['E']}
```

---

## 6. Graph traversal: DFS and BFS

Graphs can have cycles, so keep a **visited** set.

```python
def dfs(graph, start):
    visited, order = set(), []
    def go(node):
        visited.add(node)
        order.append(node)
        for nxt in graph[node]:
            if nxt not in visited:
                go(nxt)
    go(start)
    return order

def dfs_iterative(graph, start):
    visited, order, stack = set(), [], [start]
    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        order.append(node)
        stack.extend(reversed(graph[node]))      # reversed to mimic recursive order
    return order

def bfs(graph, start):
    visited, order = {start}, []
    q = deque([start])
    while q:
        node = q.popleft()
        order.append(node)
        for nxt in graph[node]:
            if nxt not in visited:
                visited.add(nxt)                 # mark when ENQUEUED to avoid duplicates
                q.append(nxt)
    return order

print(dfs(graph, "A"))                    # ['A', 'B', 'D', 'C']
print(dfs_iterative(graph, "A"))          # ['A', 'B', 'D', 'C']
print(bfs(graph, "A"))                    # ['A', 'B', 'C', 'D']
```

| | DFS | BFS |
|---|---|---|
| Structure | stack / recursion | queue |
| Explores | as deep as possible first | level by level |
| Finds shortest path (unweighted) | no | **yes** |
| Memory | O(depth) | O(width) |
| Good for | cycle detection, topological sort, components, backtracking, path existence | shortest path, level order, minimum steps, "nearest" |

### Shortest path in an unweighted graph (BFS)

```python
def shortest_path(graph, src, dst):
    q = deque([(src, [src])])
    visited = {src}
    while q:
        node, path = q.popleft()
        if node == dst:
            return path
        for nxt in graph[node]:
            if nxt not in visited:
                visited.add(nxt)
                q.append((nxt, path + [nxt]))
    return None

print(shortest_path(graph, "A", "D"))     # ['A', 'B', 'D']
print(shortest_path(graph, "A", "F"))     # None   (different component)
```

### Connected components

```python
def components(graph, nodes):
    seen, count = set(), 0
    for n in nodes:
        if n not in seen:
            count += 1
            stack = [n]
            while stack:
                cur = stack.pop()
                if cur not in seen:
                    seen.add(cur)
                    stack.extend(graph[cur])
    return count

print(components(graph, list(graph)))     # 2
```

---

## 7. Grid problems (implicit graphs)

A 2D grid is a graph where each cell connects to its 4 neighbors. Typical: count islands, flood fill, shortest path in a maze, rotting oranges.

```python
def num_islands(grid):
    rows, cols = len(grid), len(grid[0])
    seen = set()

    def dfs(r, c):
        if not (0 <= r < rows and 0 <= c < cols) or grid[r][c] != "1" or (r, c) in seen:
            return
        seen.add((r, c))
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            dfs(r + dr, c + dc)

    count = 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == "1" and (r, c) not in seen:
                count += 1
                dfs(r, c)
    return count

grid = ["11000",
        "11000",
        "00100",
        "00011"]
print(num_islands(grid))                  # 3

def shortest_in_grid(grid, start, goal):  # BFS on a maze: 0 open, 1 wall
    rows, cols = len(grid), len(grid[0])
    q = deque([(*start, 0)])
    seen = {start}
    while q:
        r, c, d = q.popleft()
        if (r, c) == goal:
            return d
        for dr, dc in ((1, 0), (-1, 0), (0, 1), (0, -1)):
            nr, nc = r + dr, c + dc
            if 0 <= nr < rows and 0 <= nc < cols and grid[nr][nc] == 0 and (nr, nc) not in seen:
                seen.add((nr, nc))
                q.append((nr, nc, d + 1))
    return -1

maze = [[0, 0, 0],
        [1, 1, 0],
        [0, 0, 0]]
print(shortest_in_grid(maze, (0, 0), (2, 0)))     # 6
```

---

## 8. Cycle detection and topological sort

### Directed graph cycle detection / course schedule (Kahn's algorithm)

Topological order: for every edge u -> v, u comes before v. Only possible in a DAG. Repeatedly take nodes with **in-degree 0**.

```mermaid
flowchart LR
    C1["Course 0"] --> C2["Course 1"] --> C3["Course 3"]
    C1 --> C4["Course 2"] --> C3
```

```python
def topo_sort(n, prerequisites):          # prerequisites: [course, prereq]
    graph = defaultdict(list)
    indegree = [0] * n
    for course, pre in prerequisites:
        graph[pre].append(course)
        indegree[course] += 1
    q = deque(i for i in range(n) if indegree[i] == 0)
    order = []
    while q:
        node = q.popleft()
        order.append(node)
        for nxt in graph[node]:
            indegree[nxt] -= 1
            if indegree[nxt] == 0:
                q.append(nxt)
    return order if len(order) == n else []       # shorter than n means a cycle

print(topo_sort(4, [[1, 0], [2, 0], [3, 1], [3, 2]]))     # [0, 1, 2, 3]
print(topo_sort(2, [[0, 1], [1, 0]]))                      # []   cycle: impossible
```

### Undirected cycle detection with Union-Find (Disjoint Set)

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n

    def find(self, x):
        while self.parent[x] != x:
            self.parent[x] = self.parent[self.parent[x]]     # path compression
            x = self.parent[x]
        return x

    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb:
            return False                                      # already connected: this edge forms a cycle
        if self.rank[ra] < self.rank[rb]:
            ra, rb = rb, ra
        self.parent[rb] = ra
        if self.rank[ra] == self.rank[rb]:
            self.rank[ra] += 1
        return True

uf = UnionFind(5)
print([uf.union(a, b) for a, b in [(0, 1), (1, 2), (3, 4), (2, 0)]])     # [True, True, True, False]
```

Near O(1) per operation (inverse Ackermann). Used for connected components, Kruskal's MST, "redundant connection".

---

## 9. Weighted shortest paths: Dijkstra

BFS handles equal weights. For non-negative weights use a **min-heap**.

```python
import heapq

def dijkstra(graph, src):                 # graph: {u: [(v, weight)]}
    dist = {src: 0}
    heap = [(0, src)]
    while heap:
        d, u = heapq.heappop(heap)
        if d > dist.get(u, float("inf")):
            continue                      # stale entry
        for v, w in graph[u]:
            nd = d + w
            if nd < dist.get(v, float("inf")):
                dist[v] = nd
                heapq.heappush(heap, (nd, v))
    return dist

wg = {"A": [("B", 1), ("C", 4)], "B": [("C", 2), ("D", 5)], "C": [("D", 1)], "D": []}
print(dijkstra(wg, "A"))                  # {'A': 0, 'B': 1, 'C': 3, 'D': 4}
```

O((V + E) log V). Negative edges need Bellman-Ford; all-pairs needs Floyd-Warshall (O(V³)); A* adds a heuristic.

---

## 10. Choosing the algorithm

```mermaid
flowchart TD
    Q{"Problem"} -->|"shortest path, equal weights / min steps"| B["BFS"]
    Q -->|"shortest path, weights >= 0"| D["Dijkstra"]
    Q -->|"negative weights"| BF["Bellman-Ford"]
    Q -->|"does a path exist / explore all / count components"| DF["DFS (or BFS, or Union-Find)"]
    Q -->|"ordering with dependencies"| T["Topological sort"]
    Q -->|"is it a cycle / connected pieces dynamically"| U["Union-Find"]
    Q -->|"all combinations / paths"| BK["DFS with backtracking"]
    Q -->|"cheapest way to connect all nodes"| M["MST: Kruskal / Prim"]
```

Complexity: DFS/BFS are O(V + E) time and O(V) space.

---

## 11. Common gotchas

| Gotcha | Explanation / Fix |
|---|---|
| Forgetting a `visited` set in graphs | infinite loops on cycles |
| Marking visited when popping in BFS | duplicates in the queue; mark when enqueuing |
| Recursion depth for deep/skewed trees | default limit 1000; use an iterative stack |
| `None` base case missing | `AttributeError` on leaves |
| BST validation by comparing only to children | pass min/max bounds down |
| Using DFS for shortest path in an unweighted graph | not guaranteed; use BFS |
| Disconnected graphs | loop over all nodes and start a traversal from unvisited ones |
| Undirected graph edges added one way | add both directions |
| Mutating the grid vs using `seen` | either is fine; mutate only if allowed |
| Dijkstra with negative weights | wrong results; use Bellman-Ford |
| Heap entries becoming stale in Dijkstra | skip if `d > dist[u]` |
| `path + [nxt]` copies in BFS | O(path) per push; store parents instead for big graphs |
| Using list `.pop(0)` for BFS | O(n); use `deque` |
| Off-by-one in grid bounds | check `0 <= r < rows` first |
| Tree "height" counted in nodes vs edges | clarify with the interviewer |

---

## 12. Cheat sheet

```text
Tree recursion: if not node: base ; combine(left, right) ; DFS orders: pre/in/post ; BFS: deque + level loop
BST: inorder = sorted ; validate with (lo, hi) bounds ; search O(h)
Graph: adjacency list (defaultdict(list)) ; visited set ; undirected -> add both ways
DFS: recursion/stack  -> paths, components, cycles, backtracking
BFS: deque (mark visited when enqueued) -> shortest path unweighted, levels
Grid: 4 directions ((1,0),(-1,0),(0,1),(0,-1)) with bounds check
Topo sort: Kahn (indegree) ; Union-Find: find with path compression ; Dijkstra: heap, stale check
Complexity: traversal O(V+E) ; Dijkstra O((V+E) log V)
```

---

## 13. Interview Questions

<details>
<summary><b>Q1.</b> Preorder vs inorder vs postorder?</summary>

Preorder visits node then children, inorder visits left, node, right (sorted for a BST), postorder visits children before the node (useful for bottom-up computations and deletion).
</details>

<details>
<summary><b>Q2.</b> DFS vs BFS: when to use which?</summary>

BFS for shortest path in unweighted graphs and level-order problems (queue). DFS for exhaustive exploration, cycle detection, topological sort, backtracking and path existence (stack/recursion).
</details>

<details>
<summary><b>Q3.</b> How do you validate a BST?</summary>

Recurse with allowed (min, max) bounds, narrowing them at each step; or check that the inorder traversal is strictly increasing.
</details>

<details>
<summary><b>Q4.</b> How do you find the lowest common ancestor?</summary>

Recurse: if the current node is `p` or `q` return it; if both subtrees return a node, the current node is the LCA; otherwise return the non-null result. For a BST, walk down comparing values.
</details>

<details>
<summary><b>Q5.</b> How does topological sort detect a cycle?</summary>

Kahn's algorithm processes nodes with in-degree zero; if fewer than all nodes are processed, a cycle prevents completion.
</details>

<details>
<summary><b>Q6.</b> Why mark nodes visited when enqueuing in BFS?</summary>

Otherwise the same node can be added to the queue multiple times before being processed, wasting time and potentially breaking distance counts.
</details>

<details>
<summary><b>Q7.</b> What is Union-Find and what are its optimizations?</summary>

A structure tracking disjoint sets with `find` and `union`. Path compression and union by rank make operations nearly O(1) amortized. Used for components, cycle detection and Kruskal.
</details>

<details>
<summary><b>Q8.</b> Dijkstra's algorithm: how does it work and what are its limits?</summary>

Greedily expand the closest unvisited node using a min-heap of (distance, node), relaxing edges. It requires non-negative weights; complexity O((V + E) log V).
</details>

<details>
<summary><b>Q9.</b> How do you treat a grid as a graph?</summary>

Each cell is a node connected to up/down/left/right neighbors (within bounds and not blocked); use BFS for shortest path or DFS to flood-fill and count regions.
</details>

<details>
<summary><b>Q10.</b> Adjacency list vs matrix?</summary>

List uses O(V + E) space and iterates neighbors efficiently (sparse graphs). Matrix uses O(V²) space but gives O(1) edge checks (dense graphs).
</details>

<details>
<summary><b>Q11.</b> How do you get the diameter of a binary tree?</summary>

At every node the longest path through it is left height plus right height; compute heights bottom-up and track the maximum. O(n).
</details>

<details>
<summary><b>Q12.</b> What is the time and space complexity of DFS/BFS?</summary>

Time O(V + E). Space O(V) for visited plus the stack depth (DFS) or queue width (BFS).
</details>

<details>
<summary><b>Q13.</b> How do you avoid recursion limit problems on deep trees?</summary>

Convert to an iterative traversal with an explicit stack, or (carefully) raise `sys.setrecursionlimit`.
</details>

---

**Previous:** [04. Stacks, Queues, Heap and bisect](04-stacks-queues-heap-bisect.md) | **Next:** [06. Recursion, DP and Backtracking](06-recursion-dp-backtracking.md)