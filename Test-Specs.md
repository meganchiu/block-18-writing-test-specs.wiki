# Unit Tests

## A function called "multiplication" that returns the product of the two input numbers.
1. Expect `multiplication(3,4)` to be 12
2. Expect `multiplication(3,-4)` to be -12
3. Expect `multiplication(-3,-4)` to be 12
4. Expect `multiplication(3,0)` to be zero
5. Expect `multiplication(0,0)` to be zero
6. Expect `multiplication(3,1)` to be 3
7. Expect `multiplication(0.3,0.4)` to be 0.12
8. Expect `multiplication(3,a)` to be an error with non-numeric input passed
9. Expect `multiplication()` to be an error with no input passed

## A function called "concatOdds" takes two arrays of integers as arguments. It should return a single array that only contains the odd numbers, in ascending order, from both of the arrays.

# Functional Tests

## A shopping cart checkout feature that allows a user to check out as a guest (without an account), or as a logged-in user. They should be allowed to do either, but should be asked if they want to create an account or log in if they check out as a guest.