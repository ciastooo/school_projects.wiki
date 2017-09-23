King Arthur and his knights were given the mission of finding the Holy Grail. It is known that Grail is located somewhere in England (It is also where King Arthur's castle is located). However, during the journey he may encounter difficulties: he may come across the Black Knight, whom he must defeat (every time he meets him) or meet the Knights who say "Ni", whom he has to bring the bushes (which he can buy from a bush dealer). Your task is to find the shortest route to Holy Grail.
Note: The king is not willing to travel with the bush (unless he has a Mission). Only when he encounters the Talking Knights will he have to go to the seller, buy a bush and return to the Knights as soon as possible.
## Input
A graph - the map of England - will be given at the input. The first line will show `n` - the number of settlements in England and `k` - the time needed to defeat the Black Knight (in hours). In the following `n` lines, the descriptions of roads leaving the `i-th` settlement will appear in the following format:
`type m c1 d1 d1... cm dm`
* `type` describes the `i-th` settlement: `0` - ordinary settlement, `1` - seller of bushes, `2` - camp of the Black Knight, `3` - stops of the Ni Speaking Knights, `4` - means the castle of King Arthur (where he sets out for his mission) and `5` - means the place where the Holy Grail is hidden, `m` describes the number of roads leaving the `i-th` settlement, `ci` describes the destination of the `i-th` (settlement number to which it leads)
`di` describes the length of the `i-th` road (in hours).
## Output
At the output you should write down successive numbers of settlements, through which King Arthur and his team have to pass in order to find the Holy Grail as soon as possible.
## Example
### Input
```
7 2
4 2 1 4 4 1
0 2 0 4 2 8
0 2 1 8 3 8
5 2 2 8 4 1
3 3 0 1 3 1 5 1
2 2 4 1 6 1
1 1 5 1
```
### Output
```
0 4 5 6 5 4 3 
```