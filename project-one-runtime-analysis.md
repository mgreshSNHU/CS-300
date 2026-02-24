# CS 300 Project One: Runtime Analysis

## Vector

| Step | Operation                                | Cost per Execution | Executions |
|------|------------------------------------------|--------------------|------------|
| 1    | Open file                                | 1                  | 1          |
| 2    | For each line in file                    | 1                  | n          |
| 3    | Parse/Split line                         | 1                  | n          |
| 4    | Create Course object + set fields        | 1                  | n          |
| 5    | Add prerequisites                        | 1                  | p          |
| 6    | Push Course into vector                  | 1                  | n          |
| 7    | Close file                               | 1                  | 1          |

**Worst-case runtime:** O(n + p)  
**Memory usage:** O(n + p)

---

## Hash Table

| Step | Operation                                         | Cost per Execution | Executions |
|------|--------------------------------------------------|--------------------|------------|
| 1    | Open file                                        | 1                  | 1          |
| 2    | Clear table + initialize Set                     | 1                  | 1          |
| 3    | For each line in file                            | 1                  | n          |
| 4    | Parse/Trim/Normalize tokens                      | 1                  | n          |
| 5    | Duplicate check in Set                           | 1                  | n          |
| 6    | Create Course object + load prerequisites        | 1                  | n + p      |
| 7    | Insert into Set                                  | 1                  | n          |
| 8    | Insert into Hash Table (worst-case)              | O(n)               | n          |
| 9    | Validate prerequisites (second pass)             | 1                  | p          |

**Worst-case runtime:** O(n² + p) → O(n²)  
**Average-case runtime:** O(n + p)  
**Memory usage:** O(n + p) plus bucket overhead

---

## Binary Search Tree

| Step | Operation                                         | Cost per Execution | Executions |
|------|--------------------------------------------------|--------------------|------------|
| 1    | Open file                                        | 1                  | 1          |
| 2    | Clear tree + initialize Set + temp vector        | 1                  | 1          |
| 3    | For each line in file                            | 1                  | n          |
| 4    | Parse/Trim/Normalize tokens                      | 1                  | n          |
| 5    | Duplicate check in Set                           | 1                  | n          |
| 6    | Create Course object + load prerequisites        | 1                  | n + p      |
| 7    | Insert into Set + temp vector                    | 1                  | n          |
| 8    | Validate prerequisites (second pass)             | 1                  | p          |
| 9    | Insert into BST (worst-case)                     | O(n)               | n          |

**Worst-case runtime:** O(n² + p) → O(n²)  
**Average-case runtime (balanced):** O(n log n + p)  
**Memory usage:** O(n + p) plus pointer overhead

---

# Advantages and Disadvantages

## Vector

### Advantages
-	Simple and easy to implement.
-	Efficient load performance using push_back.
-	Minimal memory overhead due to contiguous storage.

### Disadvantages
-	Requires explicit sorting to print courses in alphanumeric order.
-	Searching for a single course requires linear traversal.
-	Performance declines as the number of courses increases.

---

## Hash Table

### Advantages
-	Fast average-case lookup for individual courses.
-	Efficient prerequisite validation using a Set.
-	Well suited for search-heavy operations.

### Disadvantages
-	Keys must be extracted/sorted to print courses and doesn’t maintain sorted order.
-	Worst-case insertion and lookup can degrade to O(n), resulting in O(n²) load time.
-	Additional memory overhead from bucket storage.

---

## Binary Search Tree

### Advantages
-	In-order traversal prints courses in ascending alphanumeric order without additional sorting.
-	Efficient average-case lookup (if reasonably balanced).
-	Allows the requirement to print courses in sorted order.

### Disadvantages
-	Unbalanced if the input data is already sorted, leading to O(n²) insertion time.
-	Left/right child pointers can suffer additional memory overhead.
-	Performance depends on tree balance without self-balancing mechanisms.

---

# Recommendation

The advisors require that courses be printed in alphanumeric order and that individual courses be searchable. For those reasons, we determine that a Binary Search Tree is the best option as it provides solid structural alignment with their needs.

Although the worst-case insertion time for an unbalanced tree is O(n²), the tree naturally maintains sorted order. This allows courses to be printed in ascending alphanumeric order using a simple in-order traversal. This also eliminates the need for an additional sorting step required by the vector and hash table. While the hash table offers the fastest average-case lookup time of the three implementations, it does not maintain the core requirement of sorting in alphanumeric order.
