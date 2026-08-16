# C Factorial Number

## Explanation

This program calculates the factorial of a non-negative integer.

The factorial of a number N is the product of all positive integers from 1 to N.

For example:

5! = 5 × 4 × 3 × 2 × 1 = 120

## Problem Statement

Write a C program to calculate the factorial of a given non-negative integer using a loop.

## Features

- Accepts a non-negative integer
- Calculates factorial
- Uses a for loop
- Handles negative input
- Uses unsigned long long for a larger result range

## How It Works

The program reads a number from the user.

The factorial variable is initialized to 1.

A for loop starts from 1 and continues up to the entered number.

During each iteration the current value is multiplied with factorial.

Finally the calculated factorial is displayed.

## Technologies Used

- C
- GCC Compiler
- Code Editor

## Data Structure Used

No data structure is used.

## Methods Used

- main()
- printf()
- scanf()

## Control Structure Used

- for loop
- if statement

## Formula

N! = N × (N - 1) × (N - 2) × ... × 1

## Program Flow

Start
↓
Read number
↓
Check whether number is negative
↓
Initialize factorial = 1
↓
Multiply values from 1 to N
↓
Display factorial
↓
End

## Sample Input

Enter a non-negative integer: 5

## Sample Output

Factorial of 5 = 120

## Time Complexity

O(n)

## Space Complexity

O(1)

## Key Learning

This program teaches how to use loops to perform repeated multiplication and calculate factorial.

## File Location

factorial.c

## Repository Structure

C-Factorial-Number/
├── README.md
└── factorial.c

## Author

V.Harini
