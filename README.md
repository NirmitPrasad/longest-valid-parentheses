# Longest Valid Parentheses

Given a string containing only `'('` and `')'`, return the length of the longest well-formed (valid) parentheses substring.

## Approach

Use a stack initialized with `-1` as a base index marker to track the start of valid substrings:

1. Push `-1` onto `stack`.
2. Iterate through `(index, char)` in the string:
   - On `'('`, push its index onto `stack`.
   - On `')'`, pop the top element:
     - If `stack` becomes empty, push the current index as the new base marker.
     - Otherwise, update `max_len` with `current_index - stack[-1]`.

## Complexity

- **Time Complexity:** $O(n)$ — each index is pushed and popped at most once.
- **Space Complexity:** $O(n)$ — stack stores up to $n + 1$ indices in the worst case.

## Usage

```bash
python solution.py
```

## Sample Cases

| Input `s` | Output | Valid Substring |
| --- | --- | --- |
| `"(()"` | `2` | `"()"` |
| `")()())"` | `4` | `"()()"` |
| `""` | `0` | `""` |
