# Unit Tests

## A function called "multiplication" that returns the product of the two input numbers.
1. Test to multiply two positive numbers
* Expect `multiplication(3,4)` to be 12
2. Test to multiply a positive and negative number
* Expect `multiplication(3,-4)` to be -12
3. Test to multiply two negative numbers
* Expect `multiplication(-3,-4)` to be 12
4. Test for multiplying with 0
* Expect `multiplication(3,0)` to be zero
5. Test to multiply two zeros
* Expect `multiplication(0,0)` to be zero
6. Test to multiply a number and 1
* Expect `multiplication(3,1)` to be 3
7. Test to multiply decimals
* Expect `multiplication(0.3,0.4)` to be 0.12
8. Test to multiply non-numeric input
* Expect `multiplication(3,a)` to be an error with non-numeric input passed
9. Test to handle no input
* Expect `multiplication()` to be an error with no input passed

## A function called "concatOdds" takes two arrays of integers as arguments. It should return a single array that only contains the odd numbers, in ascending order, from both of the arrays.
1. Test with odd numbers in both arrays
* Expect `concatOdds([1, 2, 3], [4, 5, 6])` to be `[1, 3, 5]`.
2. Test with one empty array
* Expect `concatOdds([], [1, 2, 3])` to be `[1, 3]`.
3. Test with both empty arrays
* Expect `concatOdds([], [])` to be `[]`.
4. Test with duplicate odd numbers in both arrays
* Expect `concatOdds([1,3,5], [1,3,7])` to be `[1,1,3,3,5,7]`.
5. Test with array containing repeated odd numbers
* Expect `concatOdds([1, 1, 3], [3, 3, 5])` to be `[1, 1, 3, 3, 3, 5]`.
6. Test with negative odd numbers
* Expect `concatOdds([-3, -2, -1], [0, 1, 2])` to be `[-3, -1, 1]`.
6. Test with single element arrays
* Expect `concatOdds([3], [8])` to be `[3]`. 

# Functional Tests

## A shopping cart checkout feature that allows a user to check out as a guest (without an account), or as a logged-in user. They should be allowed to do either, but should be asked if they want to create an account or log in if they check out as a guest.