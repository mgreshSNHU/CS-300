# CS 300 – Data Structures and Algorithms  
This repository contains the following selected works from this course:
- **Project One:** Run-time and memory usage analysis comparing three data structures: Vector, Hash Table, and Binary Search Tree.
- **Project Two:** C++ program script that loads the course data from a CSV file, stores it, and prints the Computer Science course list in alphanumeric order. A Binary Search Tree structure was chosen for the program build.

## What Problem Was Being Solved?
The core problem across both projects was building an advising assistance system for a university’s Computer Science program.

The system needed to:
- Load course data from a CSV file  
- Store the data efficiently  
- Support searching for individual courses  
- Print the full course list in alphanumeric order  
- Handle prerequisite relationships  

Throughout this course, we explored the various data structure models to identify each structure's strengths and weaknesses. The resulting information assisted in identifying which of the three structures would serve best to not only display the data, but which was most appropriate for storing and retrieving structured academic data.

## Approaching the Problem

I tackled this project at both the structural and algorithmic level. As data structures aren't interchangeable, we needed to identify one structure that would work best for the program's needs.

- **Vector:** simple and memory-efficient but requires sorting for ordered output.  
- **Hash Table:** offers fast lookup but does not maintain order.  
- **Binary Search Tree:** maintains sorted structure but requires careful insertion logic.

With this, I determined that a **Binary Search Tree** would be the best approach. 

Rather than just coding one solution, I evaluated insertion and search complexities, sorting requirements, memory overhead, and maintainability. This required me to focus more on scaling and limitation tradeoffs, and changed how I've typically approached making past architectural decisions.

## Overcoming Roadblocks

The main constraints I encountered were:

- CSV parsing and data validation
- Pointer-based tree structure management
- Ensuring correctly-sorted output using in-order traversal
- Memory or data leak issues

I overcame these by:

- Breaking the problem into smaller, testable functions
- Testing incremental datasets before scaling
- Writing clean helper functions
- Reviewing edge cases

Instead of patching bugs reactively, I rebuilt logic when necessary to make potential errors more predictable.

## How This Expanded My Approach to Software Design

Before this course, I tended to think in terms of features and functionality. This course has expanded my view of software development to focus more on the overall architectural of the design. This project reinforced that selecting the right data structure early on is a necessity, and should not be an afterthought. The way the program handles and stores data defines overall system performance, complexity, and long-term maintainability.

## How My Future Code Will Evolve

This course has revised how I plan to write maintainable and readable programs in the future. One of the biggest takeaways was learning to clearly separate responsibilities, especially distinguishing between data structure logic and user interface logic. I became more intentional about using explicit constructors and destructors, applying defensive programming techniques with proper validation, and avoiding unnecessary global state. I also placed greater emphasis on meaningful naming conventions and writing controlled recursion with predictable base cases.

As a result, I intend to put more effort into creating code that is easier to read, debug, maintain, and scale.

## Final Reflection

CS-300 was not just about implementing data structures. It was about understanding why they exist and when to use them. Moving from designing data structures in pseudocode to implementing fully working programs made it clear how critical upfront planning really is. Writing the pseudocode first forced me to think through the architecture, data flow, and edge cases before touching the keyboard. That process showed me that solid design work is not optional, and shapes the structure of the entire project and prevents problems that would otherwise surface during implementation. Planning the architecture before writing a single line of code leads to cleaner logic, fewer rewrites, and a more stable final product.
