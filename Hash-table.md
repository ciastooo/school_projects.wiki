Write a program to track the amount of money you have transferred. The input will be given commands in the following format
* `+ A B amount` - transfer money from `A` to `B`
* `? A B` - sum of total transfered money from `A` to `B`
### You should not count your account balance, but only the sum of money transferred
* Account names will consist of a maximum of 16 lower case letters and accents
* The sum of payments for each pair will not exceed the int-a range
* Use the hashed table with separate chaining to resolve a collision.
## Example
### Input
```
+ A B 10
+ A B 10
+ B A 5
? A B
? B A
```
### Output
```
20
5
```
### Input
```
+ rychu miro 10
+ marek_d tomek 100
+ marek_d lew 20
+ lew adam 17
+ miro rychu 10
? rychu miro
? marek_d tomek
? marek_d lew
? lew adam
? miro rychu
? tomek marek_d
? lew marek_d
? adam lew
```
### Output
```
10
100
20
17
10
0
0
0
```