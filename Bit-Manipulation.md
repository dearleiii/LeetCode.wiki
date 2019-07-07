### Sign 
With sign magnitude we designate one of the bits (usually the far left, also known as the most significant bit) to indicate whether a number is positive or negative. Usually a '0' indicates the number is positive and a '1' indicates the number is negative. Using this method we get the following:

* 1000011 = -3
* 0000011 = 3

## [Hacks 1](https://www.techiedelight.com/bit-hacks-part-1-basic/)
### problem 1: Determine whether an integer is even / odd 
`if (n & 1) == 1:`

    `print("Odd")   `

### Problem 2: Detect whether two integers hasve opposite signs or not 

`(x ^ y) < 0`

### 