# Task 1 – Number Guessing Game

## Description
- The program generates a random number between 1 and 100.
- The user has to guess the number.
- It provides hints such as Too High, High, Too Low, Low, or Correct.
- The game continues until the correct number is guessed.
- Once guessed correctly, it displays the total number of attempts.

## Skills Gained
Variables, loops, conditional statements, and basic input and output.

## Problem Faced & Improvement
Initially, the game only displayed whether the guess was too high or too low. To make it more interesting, I added an extra hint system using `Math.abs()`. When the difference between the guessed number and the actual number is 20 or less, the program displays "High!" or "Low!" instead of "Too High!" or "Too Low!". This makes the game more interactive.
.
