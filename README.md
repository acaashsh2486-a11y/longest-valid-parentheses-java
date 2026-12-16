# Longest Valid Parentheses – Java

## Problem Description
Given a string containing only '(' and ')', find the length of the longest valid (well-formed) parentheses substring.

## Examples
- Input: `(()` → Output: `2`
- Input: `)()())` → Output: `4`
- Input: `""` → Output: `0`

## Approach
The solution uses a Stack-based approach to identify valid parentheses substrings efficiently.

### Algorithm
1. Initialize a stack and push `-1` as the base index.
2. Traverse the string character by character.
3. If the character is `(`, push its index.
4. If the character is `)`, pop the stack.
5. If the stack becomes empty, push the current index as the new base.
6. Otherwise, calculate the valid substring length and update the maximum.

## Complexity Analysis
- Time Complexity: O(n)
- Space Complexity: O(n)

## Language
Java

## Execution
Compile and run:

```bash
javac Main.java
java Main
```

## Author
Acaash Arasan A
