# HW3: Average Function Testing

## HW3-PartA: Functional Description
The `average` function takes an integer `k` and an array of integers (`list`) as parameters. This function calculates the average value of the first `k` elements in the array. 

Key behaviors:
- If `k` is valid (greater than 0) and the array has at least one element:
  - When `k` is less than the array size, returns the average of the first `k` elements
  - When `k` is greater than the array size, returns the average of all elements
- Returns 0 for invalid inputs (k ≤ 0 or empty array)

## HW3-PartB: Functional Test Cases

| Test Case | Description | Input (k, list) | Expected Output |
|-----------|-------------|-----------------|------------------|
| TC1 | k < list.length | 4, [2,4,3,3,5,3] | 3 |
| TC2 | k > list.length | 20, [2,4,3,3,5,3] | 3 |
| TC3 | k = list.length | 4, [2,4,3,3] | 3 |
| TC4 | k = 0 | 0, [2,4,3,3] | 0 |
| TC5 | k negative | -10, [2,4,3,3] | 0 |
| TC6 | Empty array | 4, [] | 0 |

## HW3-PartC: Partitions and Partition Test Cases

**Partitions:**
1. By k value:
   - k < 0
   - k = 0
   - 0 < k < list.length
   - k = list.length
   - k > list.length
2. By array:
   - Empty array
   - Non-empty array

**Partition Test Cases:**

| ID | Partition | k | list | Expected Output |
|----|-----------|---|------|------------------|
| P1 | k < 0 | -5 | [-1,2,-3,4] | 0 |
| P2 | k = 0 | 0 | [1,2,3,4] | 0 |
| P3 | 0<k<len | 2 | [1,2,3,4] | 1 |
| P4 | k>len | 5 | [1,2,3,4] | 2 |
| P5 | Empty array | 5 | [] | 0 |
| P6 | Non-empty | 3 | [1,2,3,4] | 2 |

## HW3-PartD: Boundary Value Test Cases

| ID | Boundary Condition | k | list | Expected Output |
|----|---------------------|---|------|------------------|
| B1 | k ≤ 0 | -1, 0 | [2,4,6] | 0 |
| B2 | k = 1 | 1 | [2,4,6] | 2 |
| B3 | k = len | 3 | [2,4,6] | 4 |
| B4 | k = len+1 | 4 | [2,4,6] | 4 |
| B5 | Empty array | 2 | [] | 0 |
| B6 | Single element | 1 | [2] | 2 |




## HW3-Part: JUnit Test Cases

![Screenshot 2025-05-05 005720](https://github.com/user-attachments/assets/7e6b2964-498f-4bc8-8e86-33dd5697775d)

Part G Code Coverage
<img width="307" alt="Screenshot 2025-05-08 210317" src="https://github.com/user-attachments/assets/c5a51ba7-eb11-4d2f-b8b9-4de934fb943e" />

## HW3-PartE: Java Implementation and JUnit Tests
**Average.java:**
```java
public class Average {
    public int average(int k, int[] list) {
        int average = 0;
        int n = Math.min(k, list.length);
        if (n > 0) {
            for (int i = 0; i < n; i++) {
                average += list[i];
            }
            average = average / n;
        }
        return average;
    }
}

Part F Failure Analysis:
The issue stemmed from the loop skipping the first element of the array, which resulted in incorrect average calculations whenever the first element was supposed to be included. This happened because the loop began at index 1 instead of index 0. As a result, test cases like testAverageWithFirstKElements, testAverageWhenKExceedsArrayLength, and testAverageWithNegativeAndPositiveValues failed due to the exclusion of the initial element.

The issue could be resolved by reverting and then initialization the loop to int i = 0.










