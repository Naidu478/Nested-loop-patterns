Report: Diamond Pattern Program

Approach:
I wanted to create a diamond-like star pattern using nested loops. 
The idea was to print spaces followed by stars in each row. 
The upper half increases stars from 1 to n, while the lower half decreases stars from n-1 back to 1.

Challenges:
1. Initially, I mistakenly used the wrong loop variable in the second loop (i instead of j).
2. I printed an empty string "" instead of a space " ", which made the hollow square pattern look incorrect.
3. I repeated the middle row twice, which made the diamond look more like a rectangle.

Solutions:
1. Corrected the loop variable to j in the second loop.
2. Used " " (space) instead of "" to maintain proper alignment.
3. Adjusted the second loop to start from n-1 instead of n to avoid repeating the middle row.

Verification:
I tested the program with different input sizes (n=3, n=5, n=7). 
The output scaled correctly and produced the expected diamond shape. 
This confirmed the program’s correctness and robustness.

Conclusion:
The program now works for any positive integer input size. 
It demonstrates the use of nested loops, string multiplication, and careful handling of spaces.
