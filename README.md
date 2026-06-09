# Tier 2. Module 7 - Design and Analysis of Algorithms

## Topic 3-4. Homework - Advanced structures for optimization and search

### Task 1 - Application of the maximum flow algorithm for goods logistics

Develop a program to model a flow network for the logistics of goods from warehouses to stores using the maximum flow algorithm. Analyze the results and compare them with theoretical knowledge.

#### Task description

Make a graph model representing the flow network in the following image:

![Graph](./graph.png)

The connections and bandwidths in the graph have the following form:

| From        | To          | Throughput (units) |
| ----------- | ----------- | ------------------ |
| Terminal 1  | Warehouse 1 | 25                 |
| Terminal 1  | Warehouse 2 | 20                 |
| Terminal 1  | Warehouse 3 | 15                 |
| Terminal 2  | Warehouse 3 | 15                 |
| Terminal 2  | Warehouse 4 | 30                 |
| Terminal 2  | Warehouse 2 | 10                 |
| Warehouse 1 | Store 1     | 15                 |
| Warehouse 1 | Store 2     | 10                 |
| Warehouse 1 | Store 3     | 20                 |
| Warehouse 2 | Store 4     | 15                 |
| Warehouse 2 | Store 5     | 10                 |
| Warehouse 2 | Store 6     | 25                 |
| Warehouse 3 | Store 7     | 20                 |
| Warehouse 3 | Store 8     | 15                 |
| Warehouse 3 | Store 9     | 10                 |
| Warehouse 4 | Store 10    | 20                 |
| Warehouse 4 | Store 11    | 10                 |
| Warehouse 4 | Store 12    | 15                 |
| Warehouse 4 | Store 13    | 5                  |
| Warehouse 4 | Store 14    | 10                 |

Apply the maximum flow algorithm to solve the problem. Write a program that implements the Edmonds-Karp algorithm, or use an already implemented version to find the maximum flow in the constructed graph. Analyze the result. Has the optimal flow been achieved, and what does this mean for the network under consideration?

Prepare a report with calculations and explanations. Explain which vertices and edges were chosen, how they correspond to real elements of the logistics system. Show the step-by-step calculation of the maximum flow and explain the logic of each step.

#### Specifications

1. Use the Edmonds-Karp algorithm to implement maximum flow.
2. The graph construction should conform to the given structure with 20 vertices and given throughputs.

#### Acceptance criteria

1. The program correctly calculates the maximum flow and returns accurate results.
2. The data is correctly added to the graph and corresponds to the given structure of the logistics network.
3. The explanations and analysis are clear and clearly reflect the logic of the algorithm.
4. The report includes an analysis of the obtained results.

The report with calculations and explanations should include a table with the results of flows between terminals and stores of the following form:

| Terminal   | Store    | Actual Flow (units) |
| ---------- | -------- | ------------------- |
| Terminal 1 | Store 1  | X                   |
| Terminal 1 | Store 2  | Y                   |
| ...        | ...      | ...                 |
| Terminal 2 | Store 14 | Z                   |

The table shows the summary values of flows between terminals and stores, calculated using the Edmonds-Karp algorithm. The data for each terminal and store reflects the volume of goods that were actually delivered.

After receiving the table, answer the following questions:

1. Which terminals provide the largest flow of goods to stores?
2. Which routes have the lowest throughput and how does this affect the overall flow?
3. Which stores received the least goods and can their supply be increased by increasing the throughput of certain routes?
4. Are there bottlenecks that can be eliminated to improve the efficiency of the logistics network?

### Task 2 - Extending the prefix tree functionality

#### Task description

Implement two additional methods for the `Trie` class:

- `count_words_with_suffix(pattern)` to count the number of words ending with a given pattern;
- `has_prefix(prefix)` to check for words with a given prefix.

#### Specifications

- The `Homework` class must extend the `Trie` base class.
- The methods must handle invalid input errors.
- The input parameters for both methods must be strings.
- The `count_words_with_suffix` method must return an integer.
- The `has_prefix` method must return a boolean.

#### Acceptance Criteria

1. The `count_words_with_suffix` method returns the number of words ending in a given `pattern`. If there are no words, it returns `0`. It is case-sensitive.
2. The `has_prefix` method returns `True` if there is at least one word with the given prefix. It returns `False` if there are no such words. It is case-sensitive.
3. The code passes all tests.
4. Incorrect input data is processed.
5. The methods work efficiently on large data sets.

#### Program template

```Python
from trie import Trie

class Homework(Trie):
    def count_words_with_suffix(self, pattern) -> int:
        pass

    def has_prefix(self, prefix) -> bool:
       pass

if __name__ == "__main__":
    trie = Homework()
    words = ["apple", "application", "banana", "cat"]
    for i, word in enumerate(words):
        trie.put(word, i)

    # Checking the number of words ending with a given suffix
    assert trie.count_words_with_suffix("e") == 1  # apple
    assert trie.count_words_with_suffix("ion") == 1  # application
    assert trie.count_words_with_suffix("a") == 1  # banana
    assert trie.count_words_with_suffix("at") == 1  # cat

    # Checking for the presence of a prefix
    assert trie.has_prefix("app") == True  # apple, application
    assert trie.has_prefix("bat") == False
    assert trie.has_prefix("ban") == True  # banana
    assert trie.has_prefix("ca") == True  # cat
```
