# Unit 8 Lab 2: Iterative Development

## GitHub Repository URL
https://github.com/pval-wq/cmsc115_unit8_lab2

## Iteration 1
**What the AI code does:**
The AI created a method that calculates the sum of all the numbers in the array.

**Which tests passed or failed:**
All 4 tests failed. It returned the sum instead of the maximum value.

**What surprised you:**
It was surprising how the AI confidently generated code without questioning the vague prompt.

**Commit message used:**
Iteration 1: AI-generated implementation

## Iteration 2
**What changed:**
The prompt was updated to explicitly ask for the largest integer in an array. 

**What improved:**
The method successfully finds the maximum value, so the tests for basic arrays, negative numbers, and single values now pass.

**What still failed and why:**
The empty array test still failed. The code tries to access `values[0]`, which causes an `ArrayIndexOutOfBoundsException`.

**Commit message used:**
Iteration 2: largest value implementation

## Iteration 3
**Final behavior of the program:**
The program now accurately finds the largest integer in any non-empty array and safely returns `Integer.MIN_VALUE` if the array is empty.

**What was fixed:**
An `if` statement was added at the beginning of the method to check if the array is null or has a length of 0 before trying to access the first element.

**What you learned:**
I learned that AI tools are highly dependent on the specificity of the prompt. If you don't explicitly mention edge cases (like empty arrays), the AI might overlook them. Iteration and testing are critical.

**Commit message used:**
Iteration 3: final version passing all tests

## Final Reflection
Using AI to generate code is a great starting point, but it requires a developer to guide it. The first prompt was too vague, resulting in the wrong logic. The second prompt fixed the main logic but missed an edge case. Only by combining clear prompts with JUnit tests and human oversight were we able to reach a fully working solution.
