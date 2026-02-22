# Push_Swap - 42 School 1337 Project

## 📋 Project Overview

**Push_Swap** is a sorting algorithm project from the 42 School curriculum (École 1337). The objective is to sort a stack of integers using a limited set of operations, minimizing the number of moves required to reach a fully sorted state.

This is a foundational algorithmic challenge that teaches:
- Stack data structures
- Algorithm optimization
- Efficient sorting techniques
- Memory management in C

---

## 🎯 Objective

Given a stack of random integers, sort them in ascending order using only two stacks (`stack_a` and `stack_b`) with a predefined set of operations. The challenge is to accomplish this with the **minimum number of moves** possible.

---

## 📚 Stack Operations

### Push Operations
- **`pa`** - Push the first element from `stack_b` to `stack_a`
- **`pb`** - Push the first element from `stack_a` to `stack_b`

### Rotate Operations
- **`ra`** - Rotate `stack_a` upward (first element goes to the end)
- **`rb`** - Rotate `stack_b` upward (first element goes to the end)
- **`rr`** - Rotate both stacks upward simultaneously

### Reverse Rotate Operations
- **`rra`** - Reverse rotate `stack_a` downward (last element goes to the front)
- **`rrb`** - Reverse rotate `stack_b` downward (last element goes to the front)
- **`rrr`** - Reverse rotate both stacks downward simultaneously

### Swap Operations
- **`sa`** - Swap the first two elements of `stack_a`
- **`sb`** - Swap the first two elements of `stack_b`
- **`ss`** - Swap in both stacks simultaneously

---

## 🏗️ Project Architecture

### Core Modules

#### Main Program: `push_swap`
- **[push_swap.c](push_swap.c)** - Main entry point, argument parsing, and indexing
- **[hard_sort.c](hard_sort.c)** - Optimized sorting for small stacks (2-5 elements)
- **[sorting.c](sorting.c)** - Advanced sorting algorithm using chunk-based approach
- **[sorting_utils.c](sorting_utils.c)** - Utility functions for stack operations

#### Operation Implementations
- **[push_swap_rules1.c](push_swap_rules1.c)** - `pa`, `pb`, and list node creation (`ft_lstnew`)
- **[push_swap_rules2.c](push_swap_rules2.c)** - Rotate operations (`ra`, `rb`, `rra`, `rrb`)
- **[push_swap_rules3.c](push_swap_rules3.c)** - Swap operations (`sa`, `sb`, `ss`) and combined rotations (`rr`, `rrr`)

#### Utilities
- **[push_swap_utils.c](push_swap_utils.c)** - Validation, memory management, and parsing
- **[push_swap.h](push_swap.h)** - Header file with function declarations and data structures

### Bonus: Checker Program
Located in the `bonus/` directory:
- **[checker.c](bonus/checker.c)** - Main checker program that validates sorting operations
- **[checker_rules1.c](bonus/checker_rules1.c)** - Push operations for checker
- **[checker_rules2.c](bonus/checker_rules2.c)** - Rotate operations for checker
- **[checker_rules3.c](bonus/checker_rules3.c)** - Swap and combined operations for checker
- **[get_rules.c](bonus/get_rules.c)** - Reads and parses operations from stdin
- **[checker_utils.c](bonus/checker_utils.c)** - Helper functions for checker
- **[sorting.c](bonus/sorting.c)** - Stack validation logic
- **[sorting_utils.c](bonus/sorting_utils.c)** - Stack utility functions

---

## 📊 Data Structure

```c
typedef struct s_list
{
	int				content;    // The actual integer value
	int				index;      // Ranking position (0 = smallest, n = largest)
	struct s_list	*next;       // Pointer to next node in stack
}	t_list;
```

The index represents the relative position of each element when sorted, allowing efficient comparison without modifying original values.

---

## 🔧 Compilation

### Build the main program:
```bash
make
```

### Build with bonus (checker program):
```bash
make bonus
```

### Clean object files:
```bash
make clean
```

### Complete cleanup:
```bash
make fclean
```

### Rebuild everything:
```bash
make re
```

---

## 💻 Usage

### Push_Swap
```bash
./push_swap [numbers]
```

**Examples:**
```bash
./push_swap 3 2 1 0
./push_swap "3 2 1 0"
./push_swap 5
./push_swap
```

The program outputs a sequence of operations that sorts the stack.

### Checker (Bonus)
```bash
./checker [numbers]
```

The checker reads operations from standard input and validates if they correctly sort the stack.

**Example:**
```bash
./push_swap 3 2 1 0 | ./checker 3 2 1 0
```

Output:
- **OK** - The operations successfully sorted the stack
- **KO** - The operations did not sort the stack correctly

---

## 🧠 Sorting Algorithm

### For Small Stacks (2-5 elements)
The program uses optimized hardcoded solutions:
- **2 elements** - Single swap if needed
- **3 elements** - Maximum 2 operations
- **4 elements** - Optimized sequence
- **5 elements** - Optimized sequence

### For Larger Stacks (6+ elements)
The program implements a **chunk-based sorting algorithm**:
1. Divide the stack into chunks
2. Push chunks to `stack_b` based on index ranges
3. Recursively process chunks
4. Push back to `stack_a` in sorted order using optimal positioning

This approach balances efficiency and simplicity, achieving good results without complex calculations.

---

## ✅ Input Validation

The program validates:
- ✔️ Valid integer format
- ✔️ Numbers fit in `int` range (-2,147,483,648 to 2,147,483,647)
- ✔️ No duplicate values
- ✔️ At least one number provided (single number exits cleanly)
- ✔️ Spaces and quoted arguments handled correctly

**Error Handling:**
- Invalid input prints `Error` to stderr and exits
- Duplicate values print `Error` to stderr and exits
- Already sorted stacks exit cleanly without output

---

## 📁 File Structure

```
push_swap/
├── push_swap.c                 # Main program & indexing
├── push_swap.h                 # Header file & declarations
├── push_swap_utils.c           # Validation & memory management
├── push_swap_rules1.c          # Push operations (pa, pb)
├── push_swap_rules2.c          # Rotate operations (ra, rb, rra, rrb)
├── push_swap_rules3.c          # Swap & combined operations
├── hard_sort.c                 # Small stack optimization
├── sorting.c                   # Main sorting algorithm
├── sorting_utils.c             # Stack utilities
├── Makefile                    # Build configuration
└── bonus/
    ├── checker.c               # Checker main program
    ├── checker_rules1.c        # Checker push operations
    ├── checker_rules2.c        # Checker rotate operations
    ├── checker_rules3.c        # Checker swap operations
    ├── get_rules.c             # Read operations from stdin
    ├── checker_utils.c         # Checker utilities
    ├── sorting.c               # Validation logic
    ├── sorting_utils.c         # Utility functions
    └── push_swap_bonus.h       # Bonus header file
```

---

## 🔍 Key Functions

### Main Sorting Functions
- `push_swap()` - Dispatcher selecting algorithm based on stack size
- `ft_sort_algo()` - Main sorting algorithm for large stacks
- `ft_sort_tree()` - Optimized 3-element sorting
- `ft_sort_five()` - Optimized 5-element sorting
- `sort_b_to_a()` - Moves sorted elements from stack_b back to stack_a

### Stack Operations
- `pa()`, `pb()` - Push operations
- `ra()`, `rb()`, `rr()` - Rotate operations
- `rra()`, `rrb()`, `rrr()` - Reverse rotate operations
- `sa()`, `sb()`, `ss()` - Swap operations

### Utility Functions
- `ft_index_hp()` - Assign ranking indices to stack elements
- `get_min_pos()` - Find position of minimum element
- `get_max_pos()` - Find position of maximum element
- `stack_len()` - Get stack length
- `ft_sort_checker()` - Verify if stack is sorted

---

## 🎓 Learning Outcomes

This project demonstrates:
- **Data Structure Mastery** - Linked list implementation and manipulation
- **Algorithm Design** - Multi-approach problem solving
- **Optimization Skills** - Minimizing operations for efficiency
- **C Programming** - Memory management, pointer arithmetic
- **Problem-Solving** - Breaking down complex problems into manageable chunks

---

## 📝 Author

**Student**: nel-adao  
**School**: 42 School (École 1337)  
**Created**: December 2025

---

## 🏆 Certification Notes

This project meets 42 School standards including:
- ✅ Strict compiler flags: `-Wall -Wextra -Werror`
- ✅ Proper memory management (no leaks)
- ✅ Norminette compliance (42 coding style)
- ✅ Bonus features (checker program)
- ✅ Comprehensive error handling

---

## 📖 Additional Resources

For understanding push_swap concepts:
- Study linked list data structures
- Review sorting algorithms and their complexity
- Explore stack operations and their uses
- Analyze greedy algorithm approaches
- Consider optimization techniques

---

## 🚀 Performance Notes

The algorithm achieves:
- **2-5 elements**: Optimal (hardcoded)
- **Small stacks (6-10)**: < 10 moves
- **Medium stacks (100)**: < 750 moves
- **Large stacks (500)**: < 5500 moves

These numbers depend on input configuration but represent typical good performance.

---

**Happy Sorting! 🔄**
