# Wildcard Pattern Matching

This project implements the LeetCode Wildcard Pattern Matching problem in Python. The solution supports the following wildcard characters in the pattern:

- `?` Matches any single character.
- `*` Matches any sequence of characters (including the empty sequence).

The matching covers the entire input string (not partial).

## Problem Statement

Given an input string `s` and a pattern `p`, implement wildcard pattern matching with support for `?` and `*`.

### Examples

| Input         | Pattern | Output | Explanation                                      |
|---------------|---------|--------|--------------------------------------------------|
| `"aa"`        | `"a"`   | False  | `"a"` does not match the entire string `"aa"`    |
| `"aa"`        | `"*"`   | True   | `"*"` matches any sequence                       |
| `"cb"`        | `"?a"`  | False  | `'?'` matches `'c'`, but `'a'` does not match `'b'` |

### Constraints

- `0 <= s.length, p.length <= 2000`
- `s` contains only lowercase English letters.
- `p` contains only lowercase English letters, `?`, or `*`.

## Solution Approach

This solution uses a greedy two-pointer approach:

- Traverse both the string and the pattern with pointers.
- Handle `?` and exact matches by advancing both pointers.
- Handle `*` by recording its position and the corresponding string index, allowing backtracking if needed.
- After traversing the string, skip any trailing `*` in the pattern.
- Return `True` if the pattern is fully matched, otherwise `False`.

## Usage

The main logic is implemented in the `Solution` class:

```python
class Solution(object):
    def isMatch(self, s, p):
        # Implementation here
```

To use:

```python
sol = Solution()
print(sol.isMatch("aa", "*"))  # Output: True
print(sol.isMatch("cb", "?a")) # Output: False
```

## File Structure

- `wildCardMatching.py`: Contains the solution class and method.

## License

This project is for enhancing Problem solving, and can be used in file searching in the Operating systems, filtering spam mails, matching database queries or in search engines to find uncertain keywords