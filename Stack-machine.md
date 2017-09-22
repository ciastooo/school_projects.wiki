## Stack machine

Write a program that performs the following operations on a stack of integers. The stack should be implemented as a non-directional list.
* ___integer___ - insert number at the top of the stack
* ___p___ - print out stack (from top to bottom)
* ___s___ - swap two values at the top of the stack
* ___x___ - remove item from top of the stack
* ___+___ - remove two first items from top of the stack and put back their sum
* ___r___ - remove item from top of the stack and put in the ___nth___ place from top; for example: 0 r and 1 r does nothing, 2 r do the same as ___s___ and 3 r change ___3 2 1___ stack to ___2 1 3___
* ___q___ - end program

## Input
> The input is given a sequence of commands. Each command will consist of one character
Output
Write the result of commands ******p****** to the output by separating them with new line characters.

## Example
### Input
``````
1 p
2 p
3 p
4 p
5 p
x p
x p
x p
x p
x p
1 2 3 4 5 p
+ p
+ p
+ p
+ p
x p
1 2 3 4 5 p
s p
s p
1 r p
2 r p
2 r p
3 r p
3 r p
3 r p
4 r p
4 r p
4 r p
4 r p
5 r p
5 r p
5 r p
5 r p
5 r p
q
``````

### Output
``````
1 
2 1 
3 2 1 
4 3 2 1 
5 4 3 2 1 
4 3 2 1 
3 2 1 
2 1 
1 

5 4 3 2 1 
9 3 2 1 
12 2 1 
14 1 
15 

5 4 3 2 1 
4 5 3 2 1 
5 4 3 2 1 
5 4 3 2 1 
4 5 3 2 1 
5 4 3 2 1 
4 3 5 2 1 
3 5 4 2 1 
5 4 3 2 1 
4 3 2 5 1 
3 2 5 4 1 
2 5 4 3 1 
5 4 3 2 1 
4 3 2 1 5 
3 2 1 5 4 
2 1 5 4 3 
1 5 4 3 2 
5 4 3 2 1 
``````