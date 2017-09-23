Write a program sorting the numbers steadily in the linear time.
### Input
* `n` - the number of pairs of numbers will be given at the input. It will be followed by n pairs of numbers.
* The last number on the input will be the test type (`0` or `1`). The number values will not exceed `n-1`.
### Output
In the type `0` test, the first values of each pair (separated by a white mark) must be printed out in a sorted, non-declining order.
For type `1` test pairs of numbers (distributed by comma, without any white characters between) should be printed in a stable, non-decreasing order by the first value of the pair.
## Example
### Input
```
10
2 3
2 2
2 1
1 1
1 2
1 3
3 2
3 3
3 1
4 0
0
```
### Output
```
1
1
1
2
2
2
3
3
3
4
```
### Input
```
10
2 3
2 2
2 1
1 1
1 2
1 3
3 2
3 3
3 1
4 0
1
```
### Output
```
1,1
1,2
1,3
2,3
2,2
2,1
3,2
3,3
3,1
4,0
```