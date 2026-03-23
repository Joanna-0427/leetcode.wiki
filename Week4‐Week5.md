### 1. Subarray Sum Equals K

Given an array of integers nums and an integer k, return the total number of continuous subarrays whose sum equals to k.

Input: nums = [1,1,1], k = 2  
Output: 2
Input: nums = [1, 2, 3], k = 7  
Output: 0

### 2. Check if Array Is Sorted and Rotated

Given an array nums, return True if the array was originally sorted in non-decreasing order, then rotated some number of positions (including zero). Otherwise, return False.

There may be duplicates in the original array.
Note:
Rotating an array by a certain number of positions means shifting each element that many positions to the right (or left). When shifted one position to the right, the last element in the array becomes the first element in the array. Formally, an array A rotated by x positions results in an array B of the same length such that:

B[i] == A[(i + x) % A.length]

where % is the modulo operation.

Input: nums = [3,4,5,1,2]  
Output: True  
Explanation: [1,2,3,4,5] is the original sorted array.  
You can rotate the array by x = 3 positions to begin on the element of value 3: [3,4,5,1,2].

Input: nums = [2,1,3,4]  
Output: False  
Explanation: There is no sorted array once rotated that can make nums.