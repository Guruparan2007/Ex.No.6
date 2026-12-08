# Experiment 6: AI-Assisted Programming and Code Debugging

## Name: GURUPARAN G

## Register Number: 212224220030

## Date: 08-12-2026

## Aim

To study how AI tools can assist with programming tasks by generating
Python, C, and Java code, identifying bugs, optimizing code, explaining
time and space complexity, and generating unit tests. The experiment
also examines how multiple AI tools can be used to compare generated
solutions and produce actionable code-quality insights.

## Objective

-   Understand how to write effective prompts for AI-assisted coding.
-   Generate equivalent programming solutions in Python, C, and Java.
-   Use AI assistance to identify logical and syntax errors.
-   Improve code readability and efficiency.
-   Understand time and space complexity.
-   Generate and run unit tests.
-   Compare manual coding with AI-assisted coding.
-   Evaluate outputs from more than one AI tool, where API access is
    available.

## Tools Required

-   Python 3
-   C compiler (GCC or Clang)
-   Java Development Kit (JDK)
-   An AI assistant such as ChatGPT
-   A second AI assistant/API for comparison, if available
-   Code editor or IDE
-   Terminal or command prompt

> **Note:** API access to multiple AI services may require separate
> accounts and API keys. Keep keys in environment variables; do not
> commit them to a public repository. If a second API is unavailable,
> compare responses from two AI tools manually and record the
> limitation.

------------------------------------------------------------------------

## 1. Exercise Description

A small programming task is used throughout the experiment so that the
outputs from different languages and AI tools can be compared
consistently.

### Selected Programming Problem: Find the Second-Largest Distinct Element

Given a list or array of integers, find the second-largest **distinct**
value. If fewer than two distinct values exist, report that no
second-largest value is available.

### Input

`[12, 35, 1, 10, 34, 35]`

### Expected Output

`34`

### Edge Cases

  Input                       Expected result
  --------------------------- ----------------------------------
  `[12, 35, 1, 10, 34, 35]`   `34`
  `[5, 5, 5]`                 No second-largest distinct value
  `[-8, -2, -5]`              `-5`
  `[7]`                       No second-largest distinct value
  `[-4, 0, -1, 0]`            `-1`

------------------------------------------------------------------------

## 2. Base Prompt

**Prompt:**

> Write a program to find the second-largest number in an array.

This is a simple prompt. It does not specify the programming language,
whether duplicate values should be ignored, how invalid cases should be
handled, or what complexity is expected.

## 3. Improved Prompts

### Prompt 1 -- Role-Based Prompting

> Act as an experienced software engineer. Write a clear and reliable
> Python function that finds the second-largest distinct integer in a
> list. Handle duplicate values and lists containing fewer than two
> distinct values. Explain the approach and provide example outputs.

**Purpose:** Assigns the AI a relevant role and clarifies the expected
implementation.

### Prompt 2 -- Contextual / Constraint-Based Prompting

> Develop a solution to find the second-largest distinct element in an
> integer array. The solution must handle positive numbers, negative
> numbers, duplicate values, empty input, and arrays with fewer than two
> distinct elements. Avoid sorting the array. Provide implementations in
> Python, C, and Java, and explain the assumptions made.

**Purpose:** Supplies requirements and constraints to reduce ambiguity.

### Prompt 3 -- Few-Shot Prompting

> Find the second-largest distinct element in an integer array. Follow
> these examples:
>
> -   Input: `[4, 2, 9, 7]` → Output: `7`
> -   Input: `[6, 6, 3]` → Output: `3`
> -   Input: `[5, 5, 5]` → Output: `No second-largest distinct value`
> -   Input: `[-8, -2, -5]` → Output: `-5`
>
> Now write a Python function that follows the same behavior. Include
> additional edge-case tests.

**Purpose:** Shows the AI examples of the required input-output
behavior.

### Prompt 4 -- Step-by-Step / Structured Prompting

> Solve the second-largest distinct element problem in the following
> order: 1. State the assumptions and identify edge cases. 2. Describe
> an efficient algorithm without sorting. 3. Write the Python
> implementation. 4. Explain the time and space complexity. 5. Generate
> unit tests for normal, duplicate, negative, empty, and single-element
> inputs. 6. Review the implementation for possible bugs and suggest
> improvements.
>
> Keep each section separate.

**Purpose:** Breaks the task into smaller stages and requests a
structured result.

### Prompt 5 -- Debugging and Code-Review Prompting

> Review the following Python function. Identify the logical bug,
> explain why it fails, provide a corrected implementation, and create
> tests that expose the bug.
>
> ``` python
> def second_largest(values):
>     largest = max(values)
>     values.remove(largest)
>     return max(values)
> ```
>
> The required behavior is to return the second-largest distinct value.
> The function must not modify the caller's original list and must
> handle cases where no second-largest distinct value exists.

**Purpose:** Gives the AI code to inspect and asks for diagnosis,
correction, and tests.

------------------------------------------------------------------------

## 4. AI-Assisted Code Generation

The following reference implementations solve the same problem in three
languages.

### 4.1 Python

``` python
def second_largest(values):
    distinct = set(values)

    if len(distinct) < 2:
        return None

    largest = second = float("-inf")

    for value in distinct:
        if value > largest:
            second = largest
            largest = value
        elif value > second:
            second = value

    return second


numbers = [12, 35, 1, 10, 34, 35]
result = second_largest(numbers)

if result is None:
    print("No second-largest distinct value")
else:
    print(result)
```

**Output:**

``` text
34
```

### 4.2 C

``` c
#include <stdio.h>
#include <limits.h>

int main(void) {
    int values[] = {12, 35, 1, 10, 34, 35};
    int n = sizeof(values) / sizeof(values[0]);

    int largest = INT_MIN;
    int second = INT_MIN;
    int has_largest = 0;
    int has_second = 0;

    for (int i = 0; i < n; i++) {
        int value = values[i];

        if (!has_largest || value > largest) {
            if (has_largest && value != largest) {
                second = largest;
                has_second = 1;
            }
            largest = value;
            has_largest = 1;
        } else if (value < largest &&
                   (!has_second || value > second)) {
            second = value;
            has_second = 1;
        }
    }

    if (has_second) {
        printf("%d\n", second);
    } else {
        printf("No second-largest distinct value\n");
    }

    return 0;
}
```

**Output:**

``` text
34
```

### 4.3 Java

``` java
import java.util.HashSet;
import java.util.Set;

public class SecondLargest {
    public static Integer secondLargest(int[] values) {
        Set<Integer> distinct = new HashSet<>();

        for (int value : values) {
            distinct.add(value);
        }

        if (distinct.size() < 2) {
            return null;
        }

        Integer largest = null;
        Integer second = null;

        for (int value : distinct) {
            if (largest == null || value > largest) {
                second = largest;
                largest = value;
            } else if (second == null || value > second) {
                second = value;
            }
        }

        return second;
    }

    public static void main(String[] args) {
        int[] values = {12, 35, 1, 10, 34, 35};
        Integer result = secondLargest(values);

        if (result == null) {
            System.out.println("No second-largest distinct value");
        } else {
            System.out.println(result);
        }
    }
}
```

**Output:**

``` text
34
```

------------------------------------------------------------------------

## 5. Bug Identification and Debugging

### Initial Code

``` python
def second_largest(values):
    largest = max(values)
    values.remove(largest)
    return max(values)
```

### Identified Issues

1.  **Duplicate handling:** If the maximum occurs more than once,
    removing only one occurrence may return the same maximum.
2.  **Empty input:** Calling `max()` on an empty list raises an error.
3.  **Insufficient distinct values:** The function fails when the list
    contains only one distinct value.
4.  **Input modification:** `remove()` changes the original list
    supplied by the caller.

### Corrected Code

``` python
def second_largest(values):
    distinct = set(values)

    if len(distinct) < 2:
        return None

    ordered = sorted(distinct, reverse=True)
    return ordered[1]
```

This version is easy to understand and handles the identified cases. The
one-pass implementation in the Python section avoids sorting and is more
efficient for large inputs.

------------------------------------------------------------------------

## 6. Code Optimization

The problem can be solved in two common ways:

  -----------------------------------------------------------------------
  Method             Time complexity     Auxiliary space Explanation
  -------------- ------------------- ------------------- ----------------
  Convert to a          `O(n log n)`              `O(n)` Removes
  set and sort                                           duplicates and
                                                         sorts the
                                                         remaining values

  One-pass       `O(n)` average with  `O(n)` with a set, Tracks the
  tracking            a hash set, or      or `O(1)` with largest and
                  `O(n)` with direct     direct tracking second-largest
                            tracking                     distinct values
  -----------------------------------------------------------------------

The direct one-pass approach maintains two values and does not need a
collection. It provides `O(n)` time and `O(1)` auxiliary space.

### Optimized Python Implementation

``` python
def second_largest(values):
    largest = None
    second = None

    for value in values:
        if largest is None or value > largest:
            if value != largest:
                second = largest
                largest = value
        elif value != largest and (
            second is None or value > second
        ):
            second = value

    return second
```

The function returns `None` when no second-largest distinct value
exists. It does not modify the input list.

------------------------------------------------------------------------

## 7. Complexity Analysis

For the optimized one-pass algorithm:

-   **Time Complexity:** `O(n)` -- Each array element is processed once.
-   **Space Complexity:** `O(1)` -- Only two tracking variables are
    used, excluding the input array.

Here, `n` represents the number of elements in the input array.

------------------------------------------------------------------------

## 8. Unit Test Generation

The following tests use Python's built-in `unittest` framework.

``` python
import unittest


def second_largest(values):
    largest = None
    second = None

    for value in values:
        if largest is None or value > largest:
            if value != largest:
                second = largest
                largest = value
        elif value != largest and (
            second is None or value > second
        ):
            second = value

    return second


class TestSecondLargest(unittest.TestCase):

    def test_normal_input(self):
        self.assertEqual(
            second_largest([12, 35, 1, 10, 34, 35]), 34
        )

    def test_duplicate_maximum(self):
        self.assertEqual(second_largest([6, 6, 3]), 3)

    def test_all_equal(self):
        self.assertIsNone(second_largest([5, 5, 5]))

    def test_negative_values(self):
        self.assertEqual(second_largest([-8, -2, -5]), -5)

    def test_empty_list(self):
        self.assertIsNone(second_largest([]))

    def test_single_element(self):
        self.assertIsNone(second_largest([7]))

    def test_input_is_not_modified(self):
        values = [4, 9, 2, 9]
        original = values.copy()
        second_largest(values)
        self.assertEqual(values, original)


if __name__ == "__main__":
    unittest.main()
```

**Expected result:** All seven test cases should pass.

------------------------------------------------------------------------

## 9. Multiple AI Tool Comparison

The same programming task and requirements should be submitted to two AI
tools, such as ChatGPT and Google Gemini. Their responses can then be
compared.

  -----------------------------------------------------------------------
  Evaluation criterion    ChatGPT                 Google Gemini
  ----------------------- ----------------------- -----------------------
  Correctness             Evaluate against the    Evaluate against the
                          expected outputs        expected outputs

  Bug identification      Check whether duplicate Check whether duplicate
                          and empty-input issues  and empty-input issues
                          are detected            are detected

  Code optimization       Check the proposed      Check the proposed
                          algorithm and           algorithm and
                          complexity              complexity

  Code clarity            Evaluate readability    Evaluate readability
                          and explanation         and explanation

  Unit testing            Check coverage of all   Check coverage of all
                          specified edge cases    specified edge cases
  -----------------------------------------------------------------------

> **Recording note:** Fill in the comparison after executing the same
> prompts in both tools. Do not treat this template as measured results.

### Suggested API-Based Workflow

1.  Prepare one common prompt containing the problem statement and
    constraints.
2.  Send the prompt to each AI service using its supported API.
3.  Store each response separately.
4.  Compare the responses against the same test cases.
5.  Record correctness, complexity, clarity, and test coverage.
6.  Summarize the differences and identify any recommendations.

API keys should be stored in environment variables. The actual API
request and response formats depend on the selected providers.

------------------------------------------------------------------------

## 10. Manual Coding vs AI-Assisted Coding

  -----------------------------------------------------------------------
  Parameter               Manual Coding           AI-Assisted Coding
  ----------------------- ----------------------- -----------------------
  Code generation         Written by the          Suggested by an AI tool
                          programmer              

  Development effort      Requires independent    Can reduce initial
                          implementation          implementation effort

  Debugging               Programmer investigates AI can suggest possible
                          errors                  causes and fixes

  Optimization            Requires algorithmic    AI can propose
                          knowledge               alternative approaches

  Unit testing            Tests are written       AI can generate
                          manually                test-case suggestions

  Verification            Programmer tests the    Programmer must
                          implementation          independently verify AI
                                                  output
  -----------------------------------------------------------------------

AI-generated code should not be accepted without review. The programmer
remains responsible for correctness, security, performance, and
maintainability.

------------------------------------------------------------------------

## 11. Code Quality Analysis

The generated implementations can be evaluated using the following
criteria:

  ---------------------------------------------------------------------
  Criterion                          What to verify
  ---------------------------------- ----------------------------------
  Correctness                        Produces the correct
                                     second-largest distinct value

  Readability                        Uses meaningful variable names and
                                     clear logic

  Efficiency                         Uses an appropriate algorithm

  Robustness                         Handles duplicates, negative
                                     values, and insufficient input

  Maintainability                    Is modular and easy to modify

  Testability                        Can be verified using independent
                                     test cases
  ---------------------------------------------------------------------

### Observations

-   A vague prompt may produce code that does not handle duplicate
    values correctly.
-   Adding constraints makes the required behavior clearer.
-   Examples help communicate edge-case expectations.
-   Structured prompts encourage the AI to provide explanations,
    implementations, and tests separately.
-   Debugging prompts are useful when existing code is supplied.
-   AI-generated code must be compiled or executed and tested before it
    is considered correct.

------------------------------------------------------------------------

## 12. Final Selected Prompting Technique

**Selected technique: Contextual and Step-by-Step Prompting**

Combining clear requirements with an ordered set of tasks helps obtain a
more complete programming response. The prompt specifies the expected
behavior, constraints, language implementations, complexity analysis,
debugging, and testing.

### Refined / Final Prompt

> Act as a senior software engineer and programming mentor. Develop a
> reliable solution for finding the second-largest distinct element in
> an integer array.
>
> Requirements: 1. Provide implementations in Python, C, and Java. 2.
> Handle duplicate values, negative numbers, empty arrays, and arrays
> with fewer than two distinct values. 3. Do not modify the original
> input. 4. Explain the algorithm and its time and space complexity. 5.
> Identify common bugs and provide corrected code. 6. Optimize the
> solution where possible. 7. Generate unit tests covering normal and
> edge-case inputs. 8. Explain the expected output for each test. 9.
> Present the results in clearly separated sections.
>
> Ensure that all three implementations follow the same problem
> definition and produce consistent results.

------------------------------------------------------------------------

## 13. Engineering Validation

The solution should be validated through actual execution rather than
relying only on AI explanations.

### Validation Checklist

-   [ ] Run the Python implementation.
-   [ ] Compile and execute the C implementation.
-   [ ] Compile and execute the Java implementation.
-   [ ] Verify the expected output for the sample input.
-   [ ] Test duplicate maximum values.
-   [ ] Test negative numbers.
-   [ ] Test empty and single-element inputs.
-   [ ] Run all Python unit tests.
-   [ ] Compare the outputs of the selected AI tools.
-   [ ] Review the generated code for correctness and readability.

### Expected Validation

For the input:

``` text
[12, 35, 1, 10, 34, 35]
```

Expected output:

``` text
34
```

The same output should be obtained from the Python, C, and Java
implementations.

------------------------------------------------------------------------

## Conclusion

This experiment demonstrates how AI-assisted programming and debugging
can support software development. Different prompting techniques were
applied to generate code, identify bugs, optimize algorithms, explain
complexity, and create unit tests. The exercise also establishes a
structured method for comparing outputs from multiple AI tools and
manual programming.

AI assistance can improve development efficiency and provide useful
suggestions; however, generated code must be independently executed,
tested, and reviewed before practical use.

## Result

The experiment is completed successfully
