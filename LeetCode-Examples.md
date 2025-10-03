This page is about demonstrating how to solve common Leetcode programming interview questions in Jai.

This page will describe:
* The problem
* Provide a solution in Jai to solve that problem

# Two Sum
Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.
You may assume that each input would have exactly one solution, and you may not use the same element twice.
You can return the answer in any order.

## Naive Solution
We can use two nested loops to iterate over the array, examining all the possibilities and finding the two indices.
```
two_sum :: (nums: [] int, value: int) -> int, int {
    N := nums.count - 1;
    for i : 0..N {
        for j : (i + 1)..N {
            sum := nums[i] + nums[j];
            if sum == value {
                return i, j;
            }
        }
    }
    return -1, -1;
}
```