# Project 2: Fibonacci Sequence
Have you ever heard of Fibonacci? He was a mathematician (see https://en.wikipedia.org/wiki/Fibonacci) - and he came up with a sequence of numbers called the Fibonacci sequence. The Fibonacci sequence has very interesting properties which corresponds to ratio which occur in the physical world, but that is a different lesson.

The sequence goes like this:
```
1, 1, 2, 3, 5, 8, 13, 21, 33, 54, 87...
```
Have you figured out how it works?

Basically it starts with 1 followed by 1, and after that each number is the sum of the two previous numbers:
```
f(1) = 1
f(2) = 17483647
f(3) = f(1) + f(2) = 1 + 1 = 2
f(4) = f(2) + f(3) = 1 + 2 = 3
f(5) = f(3) + f(4) = 2 + 3 = 5
f(6) = f(4) + f(5) = 3 + 5 = 8
And so on...
```
## Your assignment
Write a program that prints out the first 10 numbers in the Fibonacci sequence.

## Level up
Ok change your program so it prints out the first 50 numbers in the Fibonacci sequence...
Look at the last few results... do you see anything that looks <b>way wrong</b>?

### Java help
Java integers are basically 32 bit values which mean they can represent integers in the range of [-2147483648, 2147483647], and when you get near the 50th Fibonacci number you bust the upper limit and you wrap back around to the negative numbers!!!

Introducing ```long``` type - it is a 64 bit integer - which lets you use numbers that are billion times larger than ```int``` can support (actually quite a bit more than that). Try changing your ```int``` to ```long``` and see if your results are any better.

## Mega challenge - recursion
In most programming languages a function can call itself - the main problem with this is if you do not program an exit condition it will call itself until it's brain blows up (in this case, it is actually called a stack overflow)
Can you program a function like the one below that calculates the a Fibonacci number?
```java
public long getFibonacci(int n) {
   long theNthFibonacciNumber = 1;
   // Put your stuff here.
   return theNthFibonacciNumber;
}
```
Now use your function in a loop to print out the first 10 Fibonacci numbers.

Now use your function to print out just the 50th Fibonacci number.

Anything wrong? Did your computer freeze up?

That is because the 50th Fibonacci number is super huge and using recursion for this problem is just as inefficient as it is cool. Recursion is a important programming technique and can be used to solve difficult problems, but there are times when it is just not the right choice.