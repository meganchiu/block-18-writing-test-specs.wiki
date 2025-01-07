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
1. Test with both arrays containing mix of odd and even numbers
* Expect `concatOdds([3, 2, 1], [9, 1, 4, 15, -1])` to be `[-1, 1, 3, 9, 15]`.
2. Test with one empty array
* Expect `concatOdds([], [1, 2, 3])` to be `[1, 3]`.
3. Test with both empty arrays
* Expect `concatOdds([], [])` to be `[]`.
4. Test with arrays containing only odd numbers
* Expect `concatOdds([9, 7, 5], [3, 1, -1])` to be `[-1, 1, 3, 5, 7, 9]`.
5. Test with duplicate odd numbers in the same array
* Expect `concatOdds([1, 3, 3], [5, 5, 7])` to be `[1, 3, 5, 7]`.
6. Test with duplicate odd numbers across both arrays
* Expect `concatOdds([1, 3], [3, 3, 7])` to be `[1, 3, 7]`.
7. Test with negative odd numbers
* Expect `concatOdds([-3, -2, -1], [0, 1, 2])` to be `[-3, -1, 1]`.
8. Test with single element arrays
* Expect `concatOdds([3], [8])` to be `[3]`. 
9. Test with unsorted arrays
* Expect `concatOdds([9, 7, 1], [3, 5, 11])` to be `[1, 3, 5, 7, 9, 11]`.
10. Test for non-integer elements
* Expect concatOdds([1, "a", 3], [5, null, 7]) to throw an error (must be an array of integers)
11. Test with no input provided
* Expect `concatOdds()` to throw an error.
12. Test with one input missing
* Expect `concatOdds([1, 3, 5])` to throw an error.
13. Test with non array input
* Expect concatOdds(1, [3, 5]) to throw an error.


# Functional Tests

## A shopping cart checkout feature that allows a user to check out as a guest (without an account), or as a logged-in user. They should be allowed to do either, but should be asked if they want to create an account or log in if they check out as a guest.
1. When a user clicks "Check Out" with an empty cart, they should see a message that says, "Your cart is empty," and they should not be able to proceed to checkout.
2. When a user declines to create an account during guest checkout, the order should still get processed without account creation.
3. When a user that is logged in clicks "Check Out", they should see pre-saved shipping and payment info if available.
4. When a user that is logged in clicks "Place Order" to confirm their order, the order should be processed and they should see an order confirmation page.
5. When a guest user clicks "Check Out", they should see the option to log in or create an account before proceeding as a guest.
6. When a user changes item quantity in cart during checkout, total price should update.
7. When a user removes item from cart during checkout, item should be removed and total price should update.
8. When a user enters invalid payment info, they should see an error message and should not be allowed to place the order.
9. When a logged in user places an order, their payment and shipping info are saved (if they opted to save it).
10. When a guest user chooses to create an account at checkout, their payment and shipping info are saved.
11. When a user adds items to their cart and logs out, the cart items should still be there when they log back in.
12. When a user tries to check out and their cart contains an item that became out of stock, they should see a message indicating that the item is not available and they should not be able to complete the order with that item.
