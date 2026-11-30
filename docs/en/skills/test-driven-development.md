# Specify behaviour with a test

Start with the outcome you want to demonstrate when fixing a defect or changing a business rule. Write a test that exposes the missing behaviour first.

## Example prompt

> Use the invitation’s validity period from our spec. Write a test with a fixed clock to show that the invitation still works just before expiry and has expired at the cutoff. Show the test failing, update the expiry check and rerun it.

## What do you get?

A test that demonstrably fails before the change and passes after the smallest suitable correction. You can then simplify the code and run the tests again.
