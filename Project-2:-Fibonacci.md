# Project 2: Fibonacci
Have you ever heard of Fibonacci? He was a mathematician (see https://en.wikipedia.org/wiki/Fibonacci) - and he came up with a sequence of numbers called the Fibonacci sequence. The Fibonacci sequence has very interesting properties which corresponds to ratio which occur in the physical world, but that is a different lesson.

The sequence goes like this:
```
1, 1, 2, 3, 5, 8, 13, 21, 33, 54, 87...
```
Have you figured out how it works?

Basically it starts with 1 followed by 1, and after that each number is the sum of the two previous numbers:
```
f(1) = 1
f(2) = 1
f(3) = f(1) + f(2) = 1 + 1 = 2
f(4) = f(2) + f(3) = 1 + 2 = 3
f(5) = f(3) + f(4) = 2 + 3 = 5
f(6) = f(4) + f(5) = 3 + 5 = 8
And so on...
```
## Your assignment
Write a program that prints out the first 50 numbers in the Fibonacci sequence.