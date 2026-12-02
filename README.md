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
