
Perform a full analysis of both the power() and factorial() function (but NOT fibonacci()). That is for each function, find T(n) which represents the worst case complexity for these two functions. State their upper bounds.

Power:
T(n) = n^n

Factorial:

T(n) = (n-1) * (n-2) * (n-3)...* n

Did you find it easier to write the recursive fibonacii() function or the iterative version?
 I think the recursive function was better because it's faster than having to assign and reassign variables

Without performing a full analysis, what do you think the run time of your recursive fibonacci function is?
   I think the runtime for my function is moderate, maybe 10 milliseconds

Explain why. (stated with big-O notation) NOTE: there is no right or wrong here... just give it your best guess.
 Depending on what fib number you call, the function has to call itself that many times. so the bigger the number 
 the longer it takes to run so 35 is going to take a bit to process. 

Modify the file lab2timing.cpp to get a timing of running the fibonacci function with the following values for n n: 35,36,37,38,39,40,41.

Make a table in your lab2 wiki page showing the timing for those results.

| Timer |          |        |
|-------|----------|--------|
| n     | time (s) | diff   |
| 35    | 0.0881   | -      |
| 36    | 0.1538   | 0.0657 |
| 37    | 0.2499   | 0.0961 |
| 38    | 0.4008   | 0.1509 |
| 39    | 0.6322   | 0.2314 |
| 40    | 1.0127   | 0.3805 |
| 41    | 1.6216   | 0.6089 |

Given the timing, and your original guess, does the run time fit your original hypothesis?

   My original guess was close to the time output. I assumed that a normal function is processed in 3 milliseconds 
   so a recurring function would take triple that.