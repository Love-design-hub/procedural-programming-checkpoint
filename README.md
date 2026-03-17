This repository contains Pseudocode implementing for two fundamental programming problems:
1. finding distinct elements across sets
2. Calculating vector orthogonality using procedures and functions.

A. Problem 1: Sum of distinct Elements Across Sets

Description:
Given two sets of integers, find the sum of all elements that are unique to either set (elements not preents in both sets).

Approach:
1. iterate through the first set and check if each element exists in the second set.
2. if it does not exist, add it to the sum.
3. Repeat the process for the second set,
checking against the first set.

Data Structure Used:Arrays
Logic Implemented:Nested loops with a boolean flag(found)
to track occurences.

Algorithm summary:
Compare each element of Set A against all
elements of Set B.

if an element is not found, add it to the sum.

Repeat for Set B against Set A.

B. Problem 2:Dot Product & Vector Orthogonality

Description:
1. Write a procedure called dot_product which calculates the dot (scalar) product of two vectors v1 and v2 and stores the result in the variable ps.
2. Determine if n pairs of vectors are orthogonal if thier dot product equals 0.

Approach:
Calculate the product of corresponding elements of two vectors and accumulate them into a single value.

Implement two approaches for data handling:

1. Procedure (dot_product): Uses pass-by-reference to updates ps directly in the main algorithm.

2. Function (dot_product_func): Uses return value to pass the calculated result back to the caller.

Algorithm Summary:
iterate through vector elements to compute the dot product.

Check if the resuting value is 0 to determine orthogonality.

Demonstrates the differene between procedures (updating variables directly) and functions (returning results).

Checkpoint Criteria Met
Use of arrays
Use of nested loops
Clear comments and logic explanatiobs
Comparision of  procedures vs functions

