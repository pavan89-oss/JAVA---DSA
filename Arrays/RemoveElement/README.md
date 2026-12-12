# LeetCode 27 – Remove Element

**Topic:** Arrays | Two Pointers  
**Language:** Java  
**Difficulty:** Easy

### Problem
Given an integer array `nums` and an integer `val`, remove all occurrences of `val` in-place and return the number of elements that are not equal to `val`.

### Example

**Input:**
```text
nums = [4, 7, 4, 9, 2, 4]
val = 4
```

**Output:**
```text
k = 3
Modified array = [7, 9, 2]
```

### Approach: Two Pointers

- `i` traverses the entire array.
- `k` tracks the position where the next valid element should be placed.
- If `nums[i] != val`, copy the element to `nums[k]` and increment `k`.
- Finally, return `k`.

### Complexity Analysis
- **Time Complexity:** O(n) – We traverse the array once.
- **Space Complexity:** O(1) – We modify the array in-place.

### Key Learning
Understood how two pointers moving in the same direction can remove unwanted elements without creating another array.
