# Unit Test
1. A function called "multiplication" that returns the product of the two input numbers.

**Test Specifications:**

Expect multiplication(2, 3) to be equal to 6.
Expect multiplication(0, 5) to be equal to 0.


2. A function called "concatOdds" takes two arrays of integers as arguments. It should return a single array that only contains the odd numbers, in ascending order, from both of the arrays.

==> the function should do the following;
* contains odd numbers by filtering
* the results should be in ascending order

**Test Specifications:**

* Expect concatOdds([3, 2, 1], [9, 1, 1, 1, 4, 15, -1]) to be equal to [-1, 1, 3, 9, 15].
* Expect concatOdds([4, 6, 8], [10, 12, 14]) to return an empty array. (No odd numbers present)
* Expect concatOdds([], []) to return an empty array. (Empty arrays as input)
* Expect concatOdds([1, 3, 5], [7, 9, 11]) to return [1, 3, 5, 7, 9, 11].


# Functional tests

Expectations:

Users should be able to check out as a guest or as a logged-in user.
Users should be prompted to log in or create an account if checking out as a guest.

* When a user tries to checkout with an empty cart, they should be shown a message saying the cart is empty and be prevented from proceeding.
* When a guest user tries to checkout, they should be prompted to either log in, create an account, or continue as a guest.
* When a logged-in user tries to checkout, they should be taken directly to the payment page.
* When a guest user chooses to continue as a guest, they should be prompted to enter their shipping and payment information.
* When a guest user chooses to create an account during checkout, they should be redirected to an account creation form and their cart should * remain intact.
* When a user completes checkout, they should be shown a confirmation page with their order details and receive a confirmation email.
* When a user chooses to log in during checkout and provides incorrect login credentials, they should be shown an error message and allowed to retry.
* When a user tries to checkout with an invalid shipping address, they should be prompted to enter a valid address before proceeding.



