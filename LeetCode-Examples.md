This page is about demonstrating how to solve common Leetcode programming interview questions in Jai.

This page will describe:
* The problem
* Provide a solution in Jai to solve that problem

# Fizz Buzz
**Problem:** Fizz buzz is a group word game for children to teach them about division. Players take turns to count incrementally, replacing any number divisible by three with the word "fizz", and any number divisible by five with the word "buzz", and any number divisible by both three and five with the word "fizzbuzz". Fizz buzz has been used as an interview screening device for software engineers.

## While Loop Solution
```jai
main :: () {

    i := 1;
    while i < 100 {
        if (i % 5) == 0 && (i % 3) == 0 {
            print("FizzBuzz\n");
        } else if (i % 3) == 0 {
            print("Fizz\n");
        } else if (i % 5) == 0 {
            print("Buzz\n");
        } else {
            print("%\n", i);
        }
        i += 1;
    }
}

#import "Basic";
```

## For Loop Solution

```jai
main :: () {

    for i : 1..100 {
        if (i % 3) == 0 && (i % 5) == 0 {
            print("FizzBuzz\n");
        } else if (i % 3) == 0 {
            print("Fizz\n");
        } else if (i % 5) == 0 {
            print("Buzz\n");
        } else {
            print("%\n", i);
        }
    }


}

#import "Basic";
```

The output of both programs is the following:
```
1
2
Fizz
4
Buzz
Fizz
...
14
FizzBuzz
```

# Shuffle the Array
**Problem:** Given the array nums consisting of `2n` elements in the form `[x1,x2,...,xn,y1,y2,...,yn]`.

Return the array in the form `[x1,y1,x2,y2,...,xn,yn]`.

## Solution
```jai
shuffle :: (nums: [] int, n: int) -> [..] int {
    ans: [..] int;
    i := 0;
    j := 0;
    count := 0;;
    while count < nums.count {
        if (count % 2) == 0 {
            array_add(*ans, nums[i]);
            i += 1;
        } else {
            array_add(*ans, nums[n+j]);
            j += 1;
        }
        count += 1;
    }
    return ans;
}
```

# Xor Operation in an Array
**Problem:** Given an integer `n` and an integer `start`, define an array `nums` where `nums[i] = start + 2 * i` (0-indexed) and `n == nums.length`. Return the bitwise XOR of all elements of nums.

## Solution
```jai
xor_operation :: (n: int, start: int) -> int {
    value := 0;
    i := 0;
    while i < n {
        value ^= start;
        start += 2;
        i += 1;
    }
    return value;
}
```

# Nim Game
You are playing the following Nim Game with your friend:

Initially, there is a heap of stones on the table.
* You and your friend will alternate taking turns, and you go first.
* On each turn, the person whose turn it is will remove 1 to 3 stones from the heap.
* The one who removes the last stone is the winner.
Given n, the number of stones in the heap, return true if you can win the game assuming both you and your friend play optimally, otherwise return false.

## Naive Solution
One can simulate the entire game of nim and the turns and the possibilities using a variation of minimax. This will take exponential time to complete.
```jai
can_win_nim :: (n: int) -> bool {
    if n <= 1 {
        return n == 1;
    }
    return !can_win_nim(n - 1) || !can_win_nim(n - 2) || !can_win_nim(n - 3);
}
```

## Optimized Solution
Nim can be optimally solved by just figuring out whether `n` is divisible by 4 or not. This takes O(1) constant time.
```jai
can_win_nim :: (n: int) -> bool {
    return (n % 4) != 0;
}
```

# Remove Duplicates from Sorted Array
Given an integer array `nums` sorted in non-decreasing order, remove the duplicates in-place such that each unique element appears only once. The relative order of the elements should be kept the same.

Consider the number of unique elements in nums to be `k​​​​​​​​​​​​​​`. After removing duplicates, return the number of unique elements `k`.

The first k elements of nums should contain the unique numbers in sorted order. The remaining elements beyond index `k - 1` can be ignored.
## Solution
```jai
remove_duplicates :: (nums: [] int) -> int {
    unique := 1;
    number := nums[0];
    i := 1;
    while i < nums.count {
        if nums[i] != number {
            number = nums[i];
            nums[unique] = number;
            unique += 1;
        }
        i += 1;
    }
    return unique;
}
```

# Partitioning Into Minimum Number of Binary Numbers
**Problem:** A decimal number is called deci-binary if each of its digits is either `0` or `1` without any leading zeros. For example, `101` and `1100` are deci-binary, while `112` and `3001` are not.

Given a string n that represents a positive decimal integer, return the minimum number of positive deci-binary numbers needed so that they sum up to `n`.

## Solution
The minimum amount of partitions is equivalent to the largest digit in the string, so loop over the string and find the maximum digit.
```jai
min_partitions :: (n: string) -> int {
    numbers := 0;
    i := 0;
    while i < n.count {
        d := n[i] - #char "0";
        if d > numbers {
            numbers = d;
        }
        i += 1;
    }
    return numbers;
}
```

# Gray Code
**Problem:** An n-bit gray code sequence is a sequence of 2n integers where:
* Every integer is in the inclusive range [0, 2n - 1],
* The first integer is 0,
* An integer appears no more than once in the sequence,
* The binary representation of every pair of adjacent integers differs by exactly one bit
* The binary representation of the first and last integers differs by exactly one bit.

Given an integer n, return any valid n-bit gray code sequence.

## Solution

```jai
gray_code :: (n: int) -> [..] int {
    result: [..] int;
    totalCodes := (1 << n) - 1;
    for i: 0..totalCodes {
        grayValue := i ^ (i >> 1);
        array_add(*result, grayValue);
    }

    return result;
}
```

# Reverse Integer
**Problem:** Given a signed 32-bit integer x, return x with its digits reversed. If reversing x causes the value to go outside the signed 32-bit integer range then return 0.

## Solution

```jai
reverse :: (x: int) -> int {
    negative := 0;
    if x < 0 {
        if x == -2147483648 {
            return 0;
        }
        x = -x;
        negative = 1;
    }
    y := 0;
    while x > 0 {
        if y <= 214748364  {
            y *= 10;
        } else {
            return 0;
        }
        y += x % 10;
        x /= 10;
    }
    if negative == 1 {
        return -y;
    }
    return y;
}
```

# Check if Binary String Has At Most One Segment of Ones
Given a binary string `s` ​​​​​without leading zeros, return true​​​ if `s` contains at most one contiguous segment of ones. Otherwise, return false.

## Solution

```jai
check_ones_segment :: (s: string) -> bool {
    i := 0;
    while i < s.count {
        if s[i] == #char "0" {
            i += 1;
            break;
        }
        i += 1;
    }

    while i < s.count {
        if s[i] == #char "1" {
            return false;
        }
        i += 1;
    }

    return true;
}
```



# Ugly Number
**Problem:** An ugly number is a positive integer which does not have a prime factor other than 2, 3, and 5. Given an integer n, return true if n is an ugly number.

## Solution
If the number is less than or equal to 0, then it cannot have a prime factor other than 2, 3, and 5. A negative number must have a negative number as a factor, so this rules out all negative numbers. We keep dividing the number by 2, 3, 5 as long as the number is divisible by those elements. If the number is 1 at the end, we know it is an ugly number.
```jai
is_ugly :: (n: int) -> bool {
    if n >= 1 && n <= 3 {
        return true;
    }
    if n <= 0 {
        return false;
    }
    while (n % 5) == 0 {
        n /= 5;
    }
    while (n % 3) == 0 {
        n /= 3;
    }
    while (n % 2) == 0 {
        n /= 2;
    }
    return n == 1;
}
```

# Single Number
**Problem:** Given a non-empty array of integers `nums`, every element appears twice except for one. Find that single one. You must implement a solution with a linear runtime complexity and use only constant extra space.

## Solution
Using xor on the same number twice resets the value to zero. And using xor with a value and zero will set the answer to the value. By using bit manipulation, one can get the correct answer by looping over all array values and applying xor on all array values.
```jai
single_number :: (nums:[] int) -> int {
    value := 0;
    for num : nums {
        value ^= value;
    }
    return value;
}
```

# Single Number II
**Problem:** Given an integer array nums where every element appears three times except for one, which appears exactly once. Find the single element and return it. You must implement a solution with a linear runtime complexity and use only constant extra space.

## Solution
```jai
single_number :: (nums: [] int) -> int {
    ones := 0;
    twos := 0;
    for num : nums {
        ones = (ones ^ num) & ~twos;
        twos = (twos ^ num) & ~ones;
    }
    return ones;
}
```

# Array Partition

**Problem:** Given an integer array nums of `2n` integers, group these integers into `n` pairs (a1, b1), (a2, b2), ..., (an, bn) such that the sum of min(ai, bi) for all i is maximized. Return the maximized sum.

## Solution
```jai
array_pair_sum :: (nums: [] int) -> int {
    sort(nums);
    sum := 0;
    i := nums.count - 2;
    while i >= 0 {
        sum += nums[i];
        i -= 2;
    }
    return sum;
}
```

# Hamming Distance
The **Hamming distance** between two integers is the number of positions at which the corresponding bits are different.
 Given two integers `x` and `y`, return the Hamming distance between them.

## Solution

We can obtain the bits which are different by doing `x ^ y`. After using xor to find the bit differences between x and y, we can do a popcount on the bits to count the number of bits which are different.

```jai
hamming_distance :: (x: int, y: int) -> int {
    bits := x ^ y;
    count := 0;
    while bits {
        count += 1;
        bits &= bits - 1;
    }
    return count;
}
```

# Power of Two
**Problem:** Given an integer `n`, return true if it is a power of two. Otherwise, return false.
## Solution
A negative number cannot be a power of two, since two is a positive number and negative powers cannot be derived from positive numbers. A number that is a power of two has only a singular bit set and the rest of the bits of the number is zero. Therefore using `n &= n - 1;` is sufficient for figuring out whether a number is a power of two.
```jai
is_power_of_two :: (n: int) -> bool {
    if n <= 0 return false;
    n &= n-1;
    return n == 0;
}
```

# Count Primes
**Problem:** Given an integer n, return the number of prime numbers that are strictly less than n.

## Solution
We can use the Sieve of Eratosthenes to calculate the number of prime numbers.

```jai
count_primes :: (n: int) -> int {
    numbers := NewArray(n, bool);
    for i : 0..n-1 {
        numbers[i] = false;
    }
    count := 0;
    for i : 2..n-1 {
        if numbers[i] {
            continue;
        }
            
        count += 1;
        numbers[i] = true;

        y := i;
        while  y < n {
            numbers[y] = true;
            y += i;
        }
    }

    return count;
}
```

# Jump Game II
**Problem:** You are given a 0-indexed array of integers `nums` of length `n`. You are initially positioned at index 0.

Each element `nums[i]` represents the maximum length of a forward jump from index `i`. In other words, if you are at index `i`, you can jump to any index `(i + j)` where:

* `0 <= j <= nums[i]` and
* `i + j < n`
Return the minimum number of jumps to reach index n - 1. The test cases are generated such that you can reach index n - 1.

## Solution
```jai
jump :: (nums: [] int) -> int {
    res := 0;
    l := 0;
    r := 0;
    furthest := 0;

    while r < nums.count - 1 {
        for i : l..r {
            furthest = max(furthest, i + nums[i]);
        }

        l = r + 1;
        r = furthest;
        res += 1;
    }

    return res;
}
```

# Pascal's Triangle
Given an integer `num_rows`, return the first `num_rows` of Pascal's triangle. In Pascal's triangle, each number is the sum of the two numbers directly above it. Assume `1 <= num_rows <= 300`.
## Solution
The base case is that the top of the triangle has an array with a singular element `1`. For the rest of the triangle, set the beginning and end of the triangle arrays to 1, and calculate each value as the sum of two numbers from the previous row. Append the completed array to the triangle.
```jai
generate :: (num_rows: int) -> [][] int {
    pascal_triangle: [][] int = NewArray(num_rows, ([] int));
    first := NewArray(1, int);
    first[0] = 1;
    pascal_triangle[0] = first;

    previous := 0;
    numbers := 2;
    for i : 1..num_rows - 1 {
        next_row := NewArray(numbers, int);
        next_row[0] = 1;
        next_row[numbers - 1] = 1;
        for j : 1..numbers - 2 {
            next_row[j] = pascal_triangle[previous][j-1] + pascal_triangle[previous][j];
        }
        pascal_triangle[i] = next_row;
        previous += 1;
        numbers += 1;
    }

    return pascal_triangle;
}
```

# Count Equal and Divisible Pairs in an Array
Given a 0-indexed integer array nums of length n and an integer k, return the number of pairs (i, j) where 0 <= i < j < n, such that nums[i] == nums[j] and (i * j) is divisible by k.

## Solution
Use a nested loop to iterate over all the pairs of numbers and increment the count if (i * j) equals k.
```jai
count_pairs :: (nums: [] int, k: int) -> int {
    count := 0;
    i := 0;
    while i < nums.count {
        j := i + 1;
        while j < nums.count {
            multiply := i * j;
            if nums[i] == nums[j] && (multiply % k) == 0  {
                count += 1;
            }
            j += 1;
        }
        i += 1;
    }

    return count;
}
```

# Valid Parentheses
**Problem:** Given a string s containing just the characters '(', ')', '{', '}', '[' and ']', determine if the input string is valid.

An input string is valid if:
* Open brackets must be closed by the same type of brackets.
* Open brackets must be closed in the correct order.
* Every close bracket has a corresponding open bracket of the same type.
## Solution
Push the character into the stack if it is a '(', '{' or '['. Pop if it is not. Pop the character and check that there is a matching character.
```jai
is_valid :: (s: string) -> bool {
    braces: [..] u8;
    i := 0;
    while i < s.count {
        ch := s[i];
        if ch == #char ")" || ch == #char "}" || ch == #char "]" {
            if !braces return false;
            top := peek(braces);
            if ch == #char ")" && top == #char "(" {
                pop(*braces);
            } else if ch == #char "}" && top == #char "{" {
                pop(*braces);
            } else if ch == #char "]" && top == #char "[" {
                pop(*braces);
            } else {
                return false;
            }
        } else {
            array_add(*braces, ch);
        }
        i += 1;
    }
    return braces.count == 0;
}
```

# Missing Number

**Problem:** Given an array nums containing n distinct numbers in the range [0, n], return the only number in the range that is missing from the array.

## Dynamic Programming Solution

We can create an array of bools where each bool corresponds to whether a number is within the range [0, n]. If a boolean value of a particular index is not within the range, then return that index.

```jai
missing_number :: (nums: [] int) -> int {
    array := NewArray(nums.count + 1, bool);
    for * value : array {
        value.* = false;
    }
    for n : nums {
        array[n] = true;
    }
    for value, i : array {
        if(!value) {
            return i;
        }
    }
    return -1;
}
```

# Sort Integers by the Number of 1 Bits
**Problem:** You are given an integer array arr. Sort the integers in the array in ascending order by the number of 1's in their binary representation and in case of two or more integers have the same number of 1's you have to sort them in ascending order.

Return the array after sorting it.

## Solution
We modify the bubble sort algorithm. Instead of the using the conventional comparison swap, we swap based off of the popcount.
```jai
popcount :: (x: int) -> int {
    answer := 0;
    while x  {
        answer += 1;
        x &= x - 1;
    }
    return answer;
}

sort_by_bits :: (arr: [] int) -> [] int {
    count := NewArray(arr.count, int);
    for *c, i : count {
        c.* = popcount(arr[i]);
    }
    while true  {
        flag := true;
        i := 0;
        j := 1;
        while j < arr.count  {
            if count[j] < count[i] || (count[j] == count[i] && arr[j] < arr[i])  {
                arr[i], arr[j] = arr[j], arr[i];
                count[i], count[j] = count[j], count[i];
                flag = false;
            }
            i += 1;
            j += 1;
        }
        if flag  {
            break;
        }
    }
    return arr;
}
```


# Integer to Roman
Roman numerals are formed by appending the conversions of decimal place values from highest to lowest. Converting a decimal place value into a Roman numeral has the following rules:

* If the value does not start with 4 or 9, select the symbol of the maximal value that can be subtracted from the input, append that symbol to the result, subtract its value, and convert the remainder to a Roman numeral.
* If the value starts with 4 or 9 use the subtractive form representing one symbol subtracted from the following symbol, for example, 4 is 1 (I) less than 5 (V): IV and 9 is 1 (I) less than 10 (X): IX. Only the following subtractive forms are used: 4 (IV), 9 (IX), 40 (XL), 90 (XC), 400 (CD) and 900 (CM).
* Only powers of 10 (I, X, C, M) can be appended consecutively at most 3 times to represent multiples of 10. You cannot append 5 (V), 50 (L), or 500 (D) multiple times. If you need to append a symbol 4 times use the subtractive form.

Given an integer, convert it to a Roman numeral.

## Solution
```jai
int_to_roman :: (num: int) -> string {
    ones := string.["","I","II","III","IV","V","VI","VII","VIII","IX"];
    tens := string.["","X","XX","XXX","XL","L","LX","LXX","LXXX","XC"];
    hrns := string.["","C","CC","CCC","CD","D","DC","DCC","DCCC","CM"];
    ths  := string.["","M","MM","MMM"];
    return join(ths[num/1000], hrns[(num%1000)/100], tens[(num%100)/10], ones[num%10]);
}
```

# Roman to Integer
**Problem:** Roman numerals are represented by seven different symbols: I, V, X, L, C, D and M.
```
Symbol       Value
I             1
V             5
X             10
L             50
C             100
D             500
M             1000
```
For example, `2` is written as `II` in Roman numeral, just two ones added together. `12` is written as `XII`, which is simply `X + II`. The number `27` is written as `XXVII`, which is `XX + V + II`.

Roman numerals are usually written largest to smallest from left to right. However, the numeral for four is not `IIII`. Instead, the number four is written as `IV`. Because the one is before the five we subtract it making four. The same principle applies to the number nine, which is written as IX. There are six instances where subtraction is used:

* `I` can be placed before `V` (5) and `X` (10) to make 4 and 9. 
* `X` can be placed before `L` (50) and `C` (100) to make 40 and 90. 
* `C` can be placed before `D` (500) and `M` (1000) to make 400 and 900.
Given a roman numeral, convert it to an integer.
## Solution
```jai
roman_to_int :: (s: string) -> int {
    sum := 0;
    i := 0;
    while i < s.count {
        if s[i] == #char "M" {
            sum += 1000;
        } else if s[i] == #char "D" {
            sum += 500;
        } else if s[i] == #char "I" && i < s.count-1 && s[i+1] == #char "V" {
            i += 1;
            sum += 4;
        } else if s[i]== #char "I" && i < s.count-1 && s[i+1] == #char "X" {
            i += 1;
            sum += 9;
        } else if s[i] == #char "X" && i < s.count-1 && s[i+1] == #char "L" {
            i += 1;
            sum += 40;
        } else if s[i] == #char "X" && i < s.count-1 && s[i+1] == #char "C" {
            i += 1;
            sum += 90;
        } else if s[i] == #char "C" && i < s.count-1 && s[i+1] == #char "D" {
            i += 1; 
            sum += 400;
        } else if s[i] == #char "C" && i < s.count-1 && s[i+1] == #char "M" {
            i += 1;
            sum += 900;
        } else if s[i] == #char "I" {
            sum += 1;
        } else if s[i] == #char "V" { 
            sum += 5;
        } else if s[i] == #char "X" {
            sum += 10;
        } else if s[i] == #char "L" {
            sum += 50;
        } else if s[i] == #char "C" {
            sum += 100;
        } else if s[i] == #char "D" {
            sum += 500;
        } else if s[i] == #char "L" {
            sum += 1000;
        }
        i += 1;
    }
        
    return sum;  
}
```

# Path Sum
**Problem:** Given the root of a binary tree and an integer `target_sum`, return `true` if the tree has a root-to-leaf path such that adding up all the values along the path equals `target_sum`. A leaf is a node with no children.
## Solution

```jai
has_path_sum :: (root: *TreeNode, target_sum: int) -> bool {
    if !root {
        return false;
    }

    if hasPathSum(root.left, targetSum - root.val) || hasPathSum(root.right, targetSum - root.val) {
        return true;
    }

    return !root.left && !root.right && root.val == targetSum;
}
```

# Concatenation of Consecutive Binary Numbers
**Problem:** Given an integer n, return the decimal value of the binary string formed by concatenating the binary representations of 1 to n in order, modulo 1_000_000_000 + 7.

## Solution
We concatenate the binary values together. If the binary string exceeds the 1_000_000_000 + 7 value, we do a modulus to keep the value from overflowing.
```jai
concatenated_binary :: (n: int) -> int {
    value := 1;
    shift := 1;
    answer := 0;
    while value <= n {
        answer <<= shift;
        answer |= value;
        if answer >= 1000000007 {
            answer %= 1000000007;
        }
        value += 1;
        if(value & (value - 1)) == 0 {
            shift += 1;
        }
    }
    return answer;
}
```

# Smallest Number with All Set Bits
**Problem:** You are given a positive number `n`. Return the smallest number `x` greater than or equal to `n`, such that the binary representation of `x` contains only set bits.

## Solution
Start with the smallest possible number with all set bits 1, and keep adding bits to the number in a loop until the number is greater or equal to `n`. When the number is `<= n`, return the value.
```jai
smallest_number :: (n: int) -> int {
    sum := 1;
    while sum < n {
        sum <<= 1;
        sum |= 1;
    }
    return sum;
}
```

# Maximum Subarray
**Problem:** Given an integer array `nums`, find the subarray with the largest sum, and return its sum.

## Solution
```jai
max_sub_array :: (nums: [] int) -> int {
    array := NewArray(nums.count, int);
    array[0] = nums[0];
    for i : 1..nums.count-1 {
        array[i] = max(nums[i], nums[i] + array[i-1]);
    }

    answer := array[0];
    for i : 1..nums.count-1 {
        answer = max(array[i], answer);
    }
    return answer;
}
```

# Complement of Base 10 Integer
The complement of an integer is the integer you get when you flip all the `0's` to `1's` and all the `1's` to `0's` in its binary representation.

* For example, The integer `5` is `"101"` in binary and its complement is "010" which is the integer 2.

Given an integer `n`, return its complement.

## Solution
```jai
bitwise_complement :: (n: int) -> int {
    if n == 0 return 1;

    bit := 0x80000000;
    while (n & bit) == 0 {
        bit >>= 1;
        bit |= 0x80000000;
    }

    return (~n) & (~bit);
}
```

# Best Time to Buy and Sell Stock II
You are given an integer array prices where prices[i] is the price of a given stock on the ith day.

On each day, you may decide to buy and/or sell the stock. You can only hold at most one share of the stock at any time. However, you can sell and buy the stock multiple times on the same day, ensuring you never hold more than one share of the stock.

Find and return the maximum profit you can achieve.

## Solution
```jai
max_profit :: (prices: [] int) -> int {
    profit := 0;
    min := prices[0];
    for i : 1..prices.count-1 {
        if prices[i] < min || prices[i] < prices[i-1] {
            profit += (prices[i-1] - min);
            min = prices[i];
        }
    }

    l := prices.count - 1;
    p := prices[l] - min;
    if p > 0 {
        profit += p;
    }

    return profit;
}

```


# Number of Steps To Reduce a Binary Number to One

**Problem:** Given the binary representation of an integer as a string s, return the number of steps to reduce it to 1 under the following rules:

* If the current number is even, you have to divide it by 2.

* If the current number is odd, you have to add 1 to it.

It is guaranteed that you can always reach one for all test cases.

## Solution

```jai
num_steps :: (s: string) -> int {
    num := 0;
    carry := 0;
    i := s.count - 1;
    while i >= 1 {
        if s[i] != #char "0" {
            carry += 1;
        }
        if carry & 1 {
            num += 2;
        } else {
            num += 1;
        }
        if (carry & 1)
            carry += 1;
        carry >>= 1;
        i -= 1;
    }
    carry += 1;
    while (carry > 1)
    {
        if (carry & 1) {
            num += 2;
        } else {
            num += 1;
        }
        if (carry & 1)
            carry += 1;
        carry >>= 1;
    }
    return num;
}
```


# House Robber
**Problem:** You are a professional robber planning to rob houses along a street. Each house has a certain amount of money stashed, the only constraint stopping you from robbing each of them is that adjacent houses have security systems connected and it will automatically contact the police if two adjacent houses were broken into on the same night.

Given an integer array `nums` representing the amount of money of each house, return the maximum amount of money you can rob tonight without alerting the police.

## Solution
We can use dynamic programming to solve this problem.
```jai
rob :: (nums: [] int) -> int {
    if nums.count == 1 {
        return nums[0];
    }

    if(nums.count == 2) {
        return max(nums[0], nums[1]);
    }

    arr := NewArray(nums.count, int);
    arr[0] = nums[0];
    arr[1] = max(nums[1], nums[0]);
    for i : 2..nums.count-1 {
        value := nums[i] + arr[i-2];
        arr[i] = max(value, arr[i-1]);
    }
    answer := arr[arr.count-1];
    return answer;
}
```

# Sort Colors
**Problem:** Given an array nums with n objects colored red, white, or blue, sort them **in-place** so that objects of the same color are adjacent, with the colors in the order red, white, and blue.

We will use the integers 0, 1, and 2 to represent the color red, white, and blue, respectively.

You must solve this problem without using the library's sort function.
## Solution
```jai
sort_colors :: (nums: [] int) {
    colors: [3] int = .[0, 0, 0];
    for n : nums {
        colors[n] += 1;
    }

    index := 0;
    for i : 0..2 {
        for j : 0..(colors[i] - 1) {
            nums[index] = i;
            index += 1;
        }
    }
}
```

# Length of Last Word
Given a string s consisting of words and spaces, return the length of the **last** word in the string.

## Solution
Start with the last character of the string and decrement backwards until one gets the first non-space string. That is the ending point of the last word. Then keep decrementing an integer while the characters are not spaces. When there is a space, stop and that marks the beginning of the last word. The time complexity of this solution is linear time O(n).
```jai
length_of_last_word :: (s: string) -> int {
    endWordIndex := s.count - 1;
    while endWordIndex >= 0 && is_space(s[endWordIndex]) {
        endWordIndex -= 1;
    }

    beginWordIndex := endWordIndex;
    while(beginWordIndex >= 0 && !is_space(s[beginWordIndex])) {
        beginWordIndex -= 1;
    }

    return endWordIndex - beginWordIndex;
}
```

# Contains Duplicate II
Given an integer array `nums` and an integer `k`, return `true` if there are two distinct indices `i` and `j` in the array such that `nums[i] == nums[j]` and `abs(i - j) <= k`.
## Naive Solution
One can write a naive polynomial time solution to the problem using nested two nested for loops. This is the brute force approach.
```jai
contains_nearby_duplicate :: (nums: [] int, k: int) -> bool {
    N := nums.count - 1;
    for i : 0..N {
        for j : i + 1 .. N {
            if nums[i] == nums[j] && (j - i) <= k {
                return true;
            }
        }
    }
    return false;
}
```

## Optimized Hash Table Implementation
One can write an optimized hash table implementation. Store duplicate values in a hash table, and if a hash table hit occurs, compare if the index is such that `abs(j - i) <= k`.
```jai
contains_nearby_duplicate :: (nums: [] int, k: int) -> bool {
    values: Table(int, int);
    i := 0;
    while i < nums.count {
        j, success := table_find(*values, nums[i]);
        if success && abs(j - i) <= k {
            return true;
        }
        table_add(*values, nums[i], i);
        i += 1;
    }
    return false;
}
```

# Majority Element
**Problem:** Given an array nums of size `n`, return the majority element. The majority element is the element that appears more than `n / 2` times. You may assume that the majority element always exists in the array.

## Solution by sorting
To solve the majority element problem, one can sort the array in order from least to greatest. Because the majority element appears more the `n / 2` times, the middle element of a sorted array will always contain the majority. Due to the nature of quicksort, this algorithm runs in O(n log n) time complexity and uses O(1) space.
```jai
majority_element :: (nums: [] int) -> int {
    quicksort(nums);
    mid := nums.count / 2;
    return nums[mid];
}
```
Here is the relevant standard quicksort implementation to give more context to the solution above:
```jai
quicksort :: (array: [] int) {

    partition :: (array: [] int, low: int, high: int) -> int {
        pivot := array[high];

        i := low;
        j := low;
        while j < high {
            if array[j] < pivot {
                array[i], array[j] = array[j], array[i];
                i += 1;
            }
            j += 1;
        }
        array[i], array[high] = array[high], array[i];
        return i;
    }

    quicksort_helper :: (array: [] int, low: int, high: int) {
        if (low >= high || low < 0) {
            return;
        }

        p := partition(array, low, high);
        quicksort_helper(array, low, p - 1);
        quicksort_helper(array, p + 1, high);
    }

    quicksort_helper(array, 0, array.count - 1);
}
```

## Solution using a Hash Table
One can also solve this problem using a Hash Table. The Hash Table key can track the set of values of the array, and the Hash Table value can keep track of the number of times the element appears in the array. At the end, iterate over all key-value pairs and select the key with the highest value. This algorithm runs in linear time O(n), but uses up O(n) memory because the Hash Table has to keep track of all possible elements the array could hold.

```jai
majority_element :: (nums: [] int) -> int {
    table: Table(int, int);
    for n : nums {
        table_value, added := find_or_add(*table, n);
        if added {
            table_value.* = 1;
        } else {
            table_value.* += 1;
        }
    }

    count := 0;
    element := -1;
    for value, key : table {
        if(value > count) {
            count = value;
            element = key;
        }
    }
    return element;
}
```

# Majority Element II
**Problem:** Given an integer array of size `n`, find all elements that appear more than `n/3` times.

## Solution
```jai
majority_element :: (nums: [] int) -> [] int {
    table: Table(int, int);
    for n : nums {
        value, newly_added := find_or_add(*table, n);
        if !newly_added {
            value.* += 1;
        } else {
            value.* = 1;
        }
    }

    n_div_3 := nums.count / 3;
    answer: [..] int;
    for value, key: table {
        if value > n_div_3 {
            array_add(*answer, key);
        }
    }

    return answer;
}
```

# Bitwise AND of Numbers Range
**Problem:** Given two integers `left` and `right` that represent the range `[left, right]`, return the bitwise AND of all numbers in this range, inclusive.

## Solution

```jai
range_bitwise_and :: (left: int, right: int) -> int {
    added := right & left;
    bit_mask := 1;
    for i : 0..31 {
        if added & bit_mask {
            right ^= bit_mask;
            if right >= left {
                added ^= bit_mask;
            }
            right ^= bit_mask;
        }
        bit_mask <<= 1;
    }
    return added;
}
```

# Final Value of Variable After Performing Operations

**Problem:** There is a programming language with only four operations and one variable X:

* ++X and X++ increments the value of the variable X by 1.
* --X and X-- decrements the value of the variable X by 1.
Initially, the value of X is 0.

Given an array of strings operations containing a list of operations, return the final value of X after performing all the operations.

## Solution
Loop through all operations and increment and decrement `x` based on the operation.
```jai
finalValueAfterOperations :: (operations: [] string) -> int {
    x := 0;
    for op : operations {
        if compare(op, "--X") == 0 || compare(op, "X--") == 0 {
            x -= 1;
        } else if compare(op, "++X") == 0 || compare(op, "X++") == 0 {
            x += 1;
        }
    }
    return x;
}
```

# Unique Paths
There is a robot on an `m x n` grid. The robot is initially located at the top-left corner (i.e., `grid[0][0]`). The robot tries to move to the bottom-right corner (i.e., `grid[m - 1][n - 1]`). The robot can only move either down or right at any point in time.

Given the two integers `m` and `n`, return the number of possible unique paths that the robot can take to reach the bottom-right corner.

## Solution

```jai
unique_paths :: ($M: int, $N: int) {
    a: [M][N] int;

    for i : 0..M-1 {
        a[i][0] = 1;
    }
    for i : 0..N-1 {
        a[0][i] = 1;
    }

    for i : 1..M-1 {
        for j : 1..N-1 {
            a[i][j] = a[i-1][j] + a[i][j-1];
        }
    }

    return a[M-1][N-1];
}
```

# Count Complete Tree Nodes
**Problem:** Given the root of a complete binary tree, return the number of the nodes in the tree. Design an algorithm that runs in O(n) time complexity.

The `TreeNode` data structure is defined as follows:
```jai
TreeNode :: struct {
    data: int;
    left:  *TreeNode;
    right: *TreeNode;
}
```

## Solution
At the base case, if the root is empty, we return 0. Else we count 1 node and recursively search the left and right branches of the tree node.
```jai
count_nodes :: (root: *TreeNode) -> int {
    if !root {
        return 0;
    }

    return 1 + count_nodes(root.left) + count_nodes(root.right);
}
```




# Same Tree
**Problem:** Given the roots of two binary trees `p` and `q`, write a function to check if they are the same or not. Two binary trees are considered the same if they are structurally identical, and the nodes have the same value.

```jai
TreeNode :: struct {
    val: int;
    left: *TreeNode;
    right: *TreeNode;
}
```

## Solution
Traverse the tree and its branches, checking if the values of each of the nodes are equivalent. Traverse the tree using recursion.
```jai
is_same_tree :: (p: *TreeNode, q: *TreeNode) -> bool {
    if !p && !q {
       return true;
    }
    if !p {
       return false;
    }
    if !q {
        return false;
    }
    if p.val != q.val {
        return false;
    }
    return is_same_tree(p.left, q.left) && is_same_tree(p.right, q.right);
}
```

# Symmetric Tree

**Problem:** Given the root of a binary tree, check whether it is a mirror of itself (i.e., symmetric around its center).

## Solution
```jai
is_symmetric :: (root: *TreeNode) -> bool {
    subtrees :: (left: *TreeNode, right: *TreeNode) -> bool {
        if !left && !right {
            return true;
        }

        if !left  {return false;}
        if !right {return false;}

        if left.val != right.val {
            return false;
        }

        return subtrees(left.left, right.right) && subtrees(left.right, right.left);
    }

    if !root {
        return true;
    }

    return subtrees(root.left, root.right);
}
```

# Linked List Cycle
**Problem:** Given head, the head of a linked list, determine if the linked list has a cycle in it.

There is a cycle in a linked list if there is some node in the list that can be reached again by continuously following the next pointer. Internally, pos is used to denote the index of the node that tail's next pointer is connected to. Note that pos is not passed as a parameter.

Return true if there is a cycle in the linked list. Otherwise, return false.


## Solution
We can add visited nodes to a hash table. If a newly visited node matches a node found in the hash table, then we found a cycle and return true. Else we return false.
```jai
has_cycle :: (head: *Node) -> bool {
    table: Table(*Node, void);
    while head {
        if table_contains(*table, head) {
            return true;
        }
        nothing: void;
        table_add(*table, head, nothing);
        head = head.next;
    }
    return false;
}
```


# Two Sum
**Problem:** Given an array of integers nums and an integer target, return indices of the two numbers such that they add up to target.
You may assume that each input would have exactly one solution, and you may not use the same element twice.
You can return the answer in any order.

## Naive Solution
We can use two nested loops to iterate over the array, examining all the possibilities and finding the two indices. This naive approach is slow and runs in polynomial time.
```jai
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

## Optimized Solution
We can use a hash table to store the values of the array and look up the difference. If the value is equivalent to the difference, then we have the solution to the two sum problem.
```jai
two_sum :: (nums: [] int, target: int) -> int, int {
    values: Table(int, int);
    for num, i : nums {
        difference := target - num;
        success, val := table_find(*values, difference);
        if success {
            return i, val;
        } else {
            table_set(*values, num, i);
        }
    }
    return -1, -1;
}
```
# Three Sum
**Problem:** Given an integer array nums, return all the triplets `[nums[i], nums[j], nums[k]]` such that `i != j`, `i != k`, and `j != k`, and `nums[i] + nums[j] + nums[k] == 0`.

Notice that the solution set must not contain duplicate triplets.

## Solution
```jai
sort :: (nums: [] int) {
    // sort the numbers...
}

three_sum :: (nums: [] int) -> [][] int {
    sort(nums);
    res: [..][] int;
    for i : 0..nums.count-1 {
        if nums[i] > 0 break;
        if i > 0 && nums[i] == nums[i - 1] continue;

        l := i + 1;
        r := nums.count - 1;
        while l < r {
            sum := nums[i] + nums[l] + nums[r];
            if sum > 0 {
                r -= 1;
            } else if sum < 0 {
                l += 1;
            } else {
                array_add(*res, int.[nums[i], nums[l], nums[r]]);
                l += 1;
                r -= 1;
                while l < r && nums[l] == nums[l - 1] {
                    l += 1;
                }
            }
        }
    }
    return res;
}
```

# Four Divisors
**Problem:** Given an integer array nums, return the sum of divisors of the integers in that array that have exactly four divisors. If there is no such integer in the array, return 0.

## Solution
Create a helper function to determine the number of factors and to sum up the factors. Filter out the numbers that do not have exactly four divisors and compute the sum.
```jai
has_four_divisors :: (num: int) -> bool, int {
    max := num;
    count := 2;
    i := count;
    sum := 1 + num;
    while i < max && count <= 4 {
        if (num % i) == 0 {
            max = num / i;
            sum += i;
            sum += max;
            if max == i {
                count += 1;
            } else {
                count += 2;
            }
        }
        i += 1;
    }

    return count == 4, sum;
}


sum_four_divisors :: (nums: [] int) -> int {
    count := 0;
    for num : nums {
        success, sum := has_four_divisors(num);
        if success == true {
            count += sum;
        }
    }
    return count;
}
```

# Validate Binary Search Tree
**Problem:** Given the root of a binary tree, determine if it is a valid binary search tree (BST).

A valid BST is defined as follows:

* The left subtree of a node contains only nodes with keys strictly less than the node's key.
* The right subtree of a node contains only nodes with keys strictly greater than the node's key.
* Both the left and right subtrees must also be binary search trees.

## Solution

```jai
TreeNode :: struct {
    val: int;
    left: *TreeNode;
    right: *TreeNode;
}

isValidBSTHelper :: (root: *TreeNode, minimum: int, maximum: int) -> bool {
    if !root {
        return true;
    }

    val := root.val;
    if val <= minimum || val >= maximum {
        return false;
    }

    if !isValidBSTHelper(root.left, minimum, min(maximum, val)) {
        return false;
    }

    if(!isValidBSTHelper(root.right, max(minimum, val), maximum)) {
        return false;
    }

    return true;

}


isValidBST :: (root: *TreeNode) -> bool {
    return isValidBSTHelper(root, S64_MIN, S64_MAX);
}
```

## Hash Table Solution
This is a much more optimized two sum solution using a hash table to store input. This solution runs in linear time.
```jai
two_sum :: (nums: [] int, value: int) -> int, int {
    // Use the key to represent the array number.
    // Use the value to represent the array index.
    table: Table(int, int);
    for num, i : nums {
        difference := value - num;
        j, success := table_find(*table, difference);
        if success {
            return i, j;
        } else {
            table_add(*table, num, i);
        }
    }

    return -1, -1;
}
```

# Flip Square Submatrix Vertically
**Solution:** You are given an `m x n` integer matrix `grid`, and three integers `x`, `y`, and `k`.

The integers `x` and `y` represent the row and column indices of the top-left corner of a square submatrix and the integer `k` represents the size (side length) of the square submatrix.

Your task is to flip the submatrix by reversing the order of its rows vertically.

Return the updated matrix.

## Solution
```jai
reverse_submatrix :: (grid: [][] int, x: int, y: int, k: int) -> [][] int {
    i := 0;
    k_div_2 := k / 2;
    while i <  k_div_2 {
        j := 0;
        while j < k {
            temp := grid[x + i][y + j];
            grid[x + i][y + j] = grid[x + k - i - 1][y + j];
            grid[x + k - i - 1][y + j] = temp;
            j += 1;
        }
        i += 1;
    }

    return grid;
}
```


# Minimum Changes to Make Alternating Binary Strings
**Problem:** You are given a string s consisting only of the characters `'0'` and `'1'`. In one operation, you can change any `'0'` to `'1'` or vice versa.

The string is called alternating if no two adjacent characters are equal. For example, the string `"010"` is alternating, while the string `"0100"` is not.

Return the minimum number of operations needed to make `s` alternating.

## Solution
```jai
min_operations :: (s: string) -> int {
    c: u8 = #char "0";
    value1 := 0;
    i := 0;
    while i < s.count {
        if s[i] != c {
            value1 += 1;
        }
        c ^= 1;
        i += 1;
    }

    value2 := 0;
    c = #char "1";
    i = 0;
    while i < s.count {
        if s[i] != c {
            value2 += 1;
        }
        c ^= 1;
        i += 1;
    }
    return min(value1, value2);
}
```

# Successful Pairs of Spells and Potions
**Problem:** You are given two positive integer arrays spells and potions, of length `n` and `m` respectively, where `spells[i]` represents the strength of the `ith` spell and `potions[j]` represents the strength of the `jth` potion.

You are also given an integer success. A spell and potion pair is considered successful if the product of their strengths is at least success.

Return an integer array pairs of length `n` where `pairs[i]` is the number of potions that will form a successful pair with the `ith` spell.

## Naive Solution
We can solve this problem using the following brute force method.
```jai
successful_pairs(spells: [] int, potions: [] int, success: int) {
    answer: [..] int;
    for spell, spell_index : spells {
        pairs := 0;
        for potion, potion_index : potions {
            if (spell * potion) >= success {
                pairs += 1;
            }
        }
        array_add(*answer, pairs);
    }

    return answer;
}
```

# Isomorphic Strings

**Problem:**
Given two strings `s` and `t`, determine if they are isomorphic.

Two strings `s` and `t` are isomorphic if the characters in `s` can be replaced to get `t`.

All occurrences of a character must be replaced with another character while preserving the order of characters. No two characters may map to the same character, but a character may map to itself.

## Solution
Create two arrays, `array1` and `array2` to store mappings between individual characters from strings `s` to `t` and `t` to `s` respectively. If two characters map to the same character, then `return false`. Else `return true`.
```jai
is_isomorphic :: (s: string, t: string) -> bool {
    array1: [256] u8;
    array2: [256] u8;
    for i : 0..255 {
        array1[0] = 0;
        array2[0] = 0;
    }

    n := s.count - 1;
    for i : 0..n {
        if array1[s[i]] && array1[s[i]] != t[i] {
            return false;
        }
        if array2[t[i]] && array2[t[i]] != s[i] {
            return false;
        }
        array1[s[i]] = t[i];
        array2[t[i]] = s[i];
    }

    return true;
}
```

## Hash Table Solution
Same solution and functionality as the array version, but with the `Table` instead.
```jai
is_isomorphic :: (s: string, t: string) -> bool {
    table1: Table(u8, u8);
    table2: Table(u8, u8);
    n := s.count - 1;
    for i : 0..n {
        value1, success1 := table_find(*table1, s[i]);
        if success1 && value1 != t[i] {
            return false;
        }
        value2, success2 := table_find(*table2, t[i]);
        if success2 && value2 != s[i] {
            return false;
        }

        table_set(*table1, s[i], t[i]);
        table_set(*table2, t[i], s[i]);
    }
    return true;
}
```
# Container With Most Water
**Problem:** You are given an integer array height of length `n`. There are `n` vertical lines drawn such that the two endpoints of the ith line are `(i, 0)` and `(i, height[i])`.

Find two lines that together with the x-axis form a container, such that the container contains the most water.

Return the maximum amount of water a container can store.

## Naive Solution
One can naively simulate the solution to the problem in polynomial time. This is a basic solution that runs incredibly slow compared to a more optimized solution.
```jai
max_area :: (height: [] int) -> int {
    max_value := 0;
    i := 0;
    while i < height.count {
        j := i + 1;
        while j < height.count {
            min_value := ifx height[i] < height[j] then height[i] else height[j];
            area := min_value * (j - i);
            max_value = ifx area > max_value then area else max_value;
            j += 1;
        }
        i += 1;
    }
    return max_value;
}
```

## Optimized Solution
This is a highly optimized solution to the problem that runs in linear time. For this solution, we track two indices: one starting at the beginning of the array and one at the last element of the array. We always move the pointer that points to the lower line.
```jai
max_area :: (height: [] int) -> int {
    max_value := 0;
    i := 0;
    j := height.count - 1;
    while i <= j  {
        area := j - i;
        if height[i] < height[j]  {
            area *= height[i];
            i += 1;
        } else {
            area *= height[j];
            j += 1;
        }
        max_value = ifx area > max_value then area else max_value;
    }
    return max_value;
}
```

# Word Search
**Problem:** Given an `m x n` grid of characters `board` and a string `word`, return true if word exists in the grid. The word can be constructed from letters of sequentially adjacent cells, where adjacent cells are horizontally or vertically neighboring. The same letter cell may not be used more than once.
## Solution
Recursively traverse the board up, down, left, right using depth first search. Mark the board as being visited by setting the value to zero. If the path does not work out, reset the value back to the original value.
```jai
exist :: (board: [][] u8, word: string) -> bool {

    exist_helper :: (board: [][] u8, i: int, j: int, word: string) -> bool {
        m := board.count - 1;
        n := board[0].count - 1;
        if i < 0 || i >= m {
            return false;
        }
        if j < 0 || j >= n {
            return false;
        }
        if board[i][j] == 0 || board[i][j] != word[0] {
            return false;
        }

        if word.count == 1 {
            return true;
        }

        value := board[i][j];
        board[i][j] = 0;
        advance(*word, 1);
        if exist_helper(board, i - 1, j, word) {
            return true;
        }

        if exist_helper(board, i + 1, j, word) {
            return true;
        }

        if exist_helper(board, i, j - 1, word) {
            return true;
        }
        if exist_helper(board, i, j + 1, word) {
            return true;
        }

        board[i][j] = value;
        return false;
    }

    m := board.count - 1;
    n := board[0].count - 1;
    for i : 0..m {
        for j : 0..n {
            if exist_helper(board, i, j, word) {
                return true;
            }
        }
    }
    
    return false;
}
```

# Permutations
Given an array nums of distinct integers, return all the possible permutations. You can return the answer in any order.

## Solution
Utilize recursion to generate all possible permutations.
```jai
permute :: (nums: [] int) -> [][]int {
    permute_helper :: (values: *[..][] int, nums: [] int, l: int, r: int) {
        if l == r {
            array_add(values, array_copy(nums));
            return;
        }

        for i : l..r {
            nums[i], nums[l] = nums[l], nums[i];
            permute_helper(values, nums, l+1, r);
            nums[i], nums[l] = nums[l], nums[i];
        }
    }

    values: [..][] int;
    permute_helper(*values, nums, 0, nums.count-1);
    return values;
}
```

# Kth Lexicographical String of all N Length Happy Strings
**Problem:** A happy string is a string that:
* consists only of letters of the set `['a', 'b', 'c']`.
* `s[i] != s[i + 1]` for all values of `i` from `1` to `s.length - 1` (string is 1-indexed).

For example, strings "abc", "ac", "b" and "abcbabcbcb" are all happy strings and strings "aa", "baa" and "ababbc" are not happy strings.

Given two integers `n` and `k`, consider a list of all happy strings of length `n` sorted in lexicographical order.

Return the kth string of this list or return an empty string if there are less than `k` happy strings of length `n`.

## Solution
Use depth first search to iterate through all lexicographical happy strings, incrementing a counter when a happy string is computed. When the counter hits `k`, return the happy string corresponding to the counter.
```jai
get_happy_string :: (n: int, k: int) -> string {
    s := NewArray(n + 1, u8);
    i := 0;
    while(i <= n) {
        s[i] = 0;
        i += 1;
    }
    count := 0;
    return get_happy_string_helper(s, 0, n, k, *count);
}

get_happy_string_helper :: (s: [] u8, i: int, n: int, k: int, count: *int) -> string {
    if n == 0 {
        count.* += 1;
        if count.* == k {
            return to_string(s);
        } else {
            return "";
        }
    }

    array := u8.[#char "a", #char "b", #char "c"];
    for c : array {
        if i > 0 && c == s[i - 1] {
            continue;
        }

        s[i] = c;
        answer := get_happy_string_helper(s, i + 1, n - 1, k, count);
        if answer {
            return answer;
        }
        s[i] = 0;
    }

    return "";
}
```


# String to Integer (atoi)
Implement the `my_atoi(s: string)` function, which converts a string to an integer.

The algorithm for `my_atoi(s: string)` is as follows:

1.) **Whitespace:** Ignore any leading whitespace (" ").

2.) **Signedness:** Determine the sign by checking if the next character is '-' or '+', assuming positivity if neither present.

3.) **Conversion:** Read the integer by skipping leading zeros until a non-digit character is encountered or the end of the string is reached. If no digits were read, then the result is 0.

Return the integer as the final result.
## Solution
In this solution, we skip leading whitespace, handle the optional sign, and convert digits.
```jai
my_atoi :: (s: string) -> int {

    i := 0;
    n := s.count;
    result := 0; // use long to detect overflow
    sign := 1;


    // 1. Skip leading whitespaces
    while i < n && is_space(s[i]) i += 1;

    // 2. Handle optional sign
    if i < n && (s[i] == #char "+" || s[i] == #char "-") {
        sign = ifx s[i] == #char "-" then -1 else 1;
        i += 1;
    }

    // 3. Convert digits
    while i < n && is_digit(s[i]) {
        digit := s[i] - #char "0";
        result = result * 10 + digit;
        i += 1;
    }

    return (sign * result);
}
```

# Sum of Root To Leaf Binary Numbers

**Problem:** You are given the root of a binary tree where each node has a value 0 or 1. Each root-to-leaf path represents a binary number starting with the most significant bit.

* For example, if the path is 0 -> 1 -> 1 -> 0 -> 1, then this could represent 01101 in binary, which is 13.

For all leaves in the tree, consider the numbers represented by the path from the root to that leaf. Return the sum of these numbers.

The test cases are generated so that the answer fits in a 32-bits integer.

Use the following binary tree definition:
```jai
TreeNode :: struct {
    val: int;
    left: *TreeNode;
    right: *TreeNode;
}
```

## Solution
If the tree node is empty, then return immediately. Then calculate the root-to-node path by left shifting 1 and bitwise or on the node value. If it is a leaf node and both left or right node pointers are null, then add the number to the sum of the root-to-left path. Else recursively calculate the left and right branches of the tree.
```jai
sum_root_to_leaf :: (root: *TreeNode) -> int {
    if !root  {
        return 0;
    }

    sum := 0;
    sum_tree(root, *sum, 0);
    return sum;
}

sum_tree :: (root: *TreeNode, sum: *int, number: int) {
    if(!root) {
        return;
    }

    number <<= 1;
    number |= root.val;
    if !root.left && !root.right {
        sum.* += number;
        return;
    }

    sum_tree(root.left, sum, number);
    sum_tree(root.right, sum, number);
}
```

# Climbing Stairs
**Problem:** You are climbing a staircase. It takes `n` steps to reach the top.

Each time you can either climb `1` or `2` steps. In how many distinct ways can you climb to the top?

## Solution
Apply the dynamic programming methodology to solve the problem.
```jai
climb_stairs :: (n: int) -> int {
    if n <= 2 {
        return n;
    }

    steps := NewArray(n, int);
    steps[0] = 1;
    steps[1] = 2;

    i := 2;
    while i < n {
        steps[i] = steps[i-1] + steps[i-2];
        i += 1;
    }

    answer := steps[n-1];
    return answer;
}
```

# Coin Change
**Problem:** You are given an integer array coins representing coins of different denominations and an integer amount representing a total amount of money. Return the fewest number of coins that you need to make up that amount. If that amount of money cannot be made up by any combination of the coins, return -1. You may assume that you have an infinite number of each kind of coin.

## Solution
```jai
coin_change :: (coins: [] int, amount: int) -> int {
    array := NewArray(amount+1, int);
    array[0] = 0;
    for c : coins {
        if amount < c {
            continue;
        }
        array[c] = 1;
    }
        
    for i : 1..amount {
        if array[i] == 1 {
            continue;
        }
        min := 1000000;
        for c : coins {
            sub := i - c;
            if sub <= 0 || array[sub] <= 0 {
                continue;
            }
            value := (1 + array[sub]);
            min = ifx value < min then value else min;
        }
        if min != 1000000 {
            array[i] = min;
        } else {
            array[i] = -1;
        }
    }
    return array[amount];
}
```

# Coin Change II
**Problem:** You are given an integer array coins representing coins of different denominations and an integer amount representing a total amount of money. Return the number of combinations that make up that amount. If that amount of money cannot be made up by any combination of the coins, return 0. You may assume that you have an infinite number of each kind of coin. The answer is guaranteed to fit into a signed 32-bit integer.

## Naive Solution Brute Force
A naive way to solve this problem is using recursion, where we try to take or skip each coin recursively. The time complexity is exponential, since it recalculates the same subproblems multiple times.
```jai
change :: (amount: int, coins: [] int) -> int {

    change_recursive :: (amount: int, coins: [] int, index: int) -> int {
        if amount < 0 {
            return 0;
        }
        if amount == 0 {
            return 1;
        }

        sum := 0;
        i := index;
        while i < coins.count {
            sum += change_recursive(amount - coins[i], coins, i);
            i += 1;
        }

        return sum;
    }

    return change_recursive(amount, coins, 0);
}
```

## Solution with Bottom Up Dynamic Programming
Use a 1 dimensional dynamic programming array to store the values bottom up. Iterate through the coins first, then amount, ensuring correct order of combinations.
```jai
change :: (amount: int, coins: [] int) -> int {
    //return change_recursive(amount, coins, 0);
    values := NewArray(int, amount + 1);
    values[0] = 1;
    for coin : coins {
        for j : coin..amount {
            values[j] += values[j-coin];
        }
    }
    return values[amount];
}
```
# Maximum Depth of Binary Tree
**Problem:** Given the root of a binary tree, return its *maximum* depth. A binary tree's **maximum depth** is the number of nodes along the longest path from the root node down to the farthest leaf node.

Assume the following definition of a tree:
```jai
TreeNode :: struct {
    val: int;
    left: *TreeNode;
    right: *TreeNode;
}
```

## Solution
Recursive iterate over the left and right subtrees to find the maximum depth of a tree. If the tree is empty, then the depth is 0. 
```jai
max_depth :: (root: *TreeNode) -> int {
    if !root {
        return 0;
    }

    left := max_depth(root.left);
    right := max_depth(root.right);
    maximum := ifx left > right then left else right;
    return 1 + maximum;
}
```

# Find Kth Bit in Nth Binary String
**Problem:** Given two positive integers `n` and `k`, the binary string `Sn` is formed as follows:
* `S1 = "0"`
* `Si = Si - 1 + "1" + reverse(invert(Si - 1))` for `i > 1`

Where `+` denotes the concatenation operation, `reverse(x)` returns the reversed string `x`, and `invert(x)` inverts all the bits in `x` (0 changes to 1 and 1 changes to 0).

For example, the first four strings in the above sequence are:
```
    S1 = "0"
    S2 = "011"
    S3 = "0111001"
    S4 = "011100110110001"
```
Return the kth bit in Sn. It is guaranteed that k is valid for the given n.

## Solution
```jai
invert :: (s: string) -> string {
    for i : 0..s.count-1 {
        s[i] ^= 1;
    }
    return s;
}

reverse :: (s: string) -> string {
    i := 0;
    j := s.count - 1;
    while(i < j) {
        s[i], s[j] = s[j], s[i];
        i += 1;
        j -= 1;
    }
    return s;
}

findKthBit :: (n: int, k: int) -> u8 {
    s: string = "0";
    i := 1;
    while i < n {
        s = join(s, "1", reverse(invert(s)));
        i += 1;
    }

    k -= 1;
    return s[k];
}
```

# Trapping Rain Water
**Problem:** Given n non-negative integers representing an elevation map where the width of each bar is 1, compute how much water it can trap after raining.

## Solution
```jai
trap :: (height: [] int) -> int {
    if !height return 0;

    l := 0;
    r := height.count - 1;
    left_max := height[l];
    right_max := height[r];
    answer := 0;
    while l < r {
        if left_max < right_max {
            l += 1;
            left_max = max(left_max, height[l]);
            answer += left_max - height[l];
        } else {
            r -= 1;
            right_max = max(right_max, height[r]);
            answer += right_max - height[r];
        }
    }

    return answer;
}
```

# Next Permutation
**Problem** A permutation of an array of integers is an arrangement of its members into a sequence or linear order.

* For example, for `arr = [1,2,3]`, the following are all the permutations of arr: `[1,2,3], [1,3,2], [2, 1, 3], [2, 3, 1], [3,1,2], [3,2,1]`.

The next permutation of an array of integers is the next lexicographically greater permutation of its integer. More formally, if all the permutations of the array are sorted in one container according to their lexicographical order, then the next permutation of that array is the permutation that follows it in the sorted container. If such arrangement is not possible, the array must be rearranged as the lowest possible order (i.e., sorted in ascending order).

* For example, the next permutation of `arr = [1,2,3]` is `[1,3,2]`.
* Similarly, the next permutation of `arr = [2,3,1]` is `[3,1,2]`.
* While the next permutation of `arr = [3,2,1]` is `[1,2,3]` because `[3,2,1]` does not have a lexicographical larger rearrangement.

Given an array of integers nums, find the next permutation of nums.

## Solution
```jai
next_permutation :: (nums: [] int) {
    i := nums.count - 2;
    while i >= 0 && nums[i] >= nums[i + 1] {
        i -= 1;
    }

    if i >= 0  {
        j := nums.count - 1;
        while j > i  {
            if nums[j] > nums[i]  {
                nums[i], nums[j] = nums[j], nums[i];
                break;
            }
            j -= 1;
        }
    }

    begin := i + 1;
    end := nums.count - 1;
    while begin < end {
        nums[begin], nums[end] = nums[end], nums[begin];
        begin += 1;
        end -= 1;
    }
}
```

# Number of Digit One
**Problem:** Given an integer n, count the total number of digit 1 appearing in all non-negative integers less than or equal to n.

## Solution
```jai
count_digit_one :: (n: int) -> int {
    if n <= 0 {
        return 0;
    }

    count := 0;
    i := 1;  // Use long long to avoid overflow

    while i <= n {
        // Calculate the count of 1's at current digit position
        divider   := i * 10;
        quotient  := n / divider;
        remainder := n % divider;

        // Count complete groups of 1's
        count += quotient * i;

        // Count additional 1's in the current digit
        if remainder >= i * 2 - 1 {
            count += i;
        } else if remainder >= i {
            count += remainder - i + 1;
        }

        i *= 10;
    }

    return count;
}
```

# Count Submatrices with Top Left Element and Sum Less Than K
**Problem:** You are given a 0-indexed integer matrix `grid` and an integer `k`.

Return the number of that contain the top-left element of the `grid`, and have a sum less than or equal to `k`.

## Solution
```jai
count_sub_matrices :: (grid: [$M][$N] int, k: int) -> int {
    array: [M][N] int;
    array[0][0] = grid[0][0];
    for i : 1..M-1 {
        array[i][0] = array[i-1][0] + grid[i][0];
    }
    for j : 1..N-1 {
        array[0][j] = array[0][j-1] + grid[0][j];
    }

    for i : 1..M-1 {
        for j : 1..N-1 {
            array[i][j] = array[i-1][j] + array[i][j-1] + grid[i][j] - array[i-1][j-1];
        }
    }

    count := 0;
    for i : 0..M-1 {
        for j : 0..N-1 {
            if array[i][j] <= k {
                count += 1;
            }
        }
    }
    return count;
}
```

