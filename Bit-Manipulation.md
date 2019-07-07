### Sign 
With sign magnitude we designate one of the bits (usually the far left, also known as the most significant bit) to indicate whether a number is positive or negative. Usually a '0' indicates the number is positive and a '1' indicates the number is negative. Using this method we get the following:

* 1000011 = -3
* 0000011 = 3

### 1's complement 
1’s complement of a binary number is another binary number obtained by toggling all bits in it, i.e., transforming the 0 bit to 1 and the 1 bit to 0.

### 2's complement 
2’s complement of a binary number is 1 added to the 1’s complement of the binary number.

### Negative number 
[2's complement : Neg](https://www.youtube.com/watch?v=4qH4unVtJkE)

<img src="https://raw.githubusercontent.com/dearleiii/LeetCode/master/wiki_imgs/neg_sign.png" width="600" >
<img src="https://raw.githubusercontent.com/dearleiii/LeetCode/master/wiki_imgs/neg_one.png" width="600" >
<img src="https://raw.githubusercontent.com/dearleiii/LeetCode/master/wiki_imgs/neg_twos.png" width="600" >

### Operators in programming 

[FAQ: What do the operators <<, >>, &, |, ~, and ^ do?](https://wiki.python.org/moin/BitwiseOperators)

**x << y**

Returns x with the bits shifted to the left by y places (and new bits on the right-hand-side are zeros). This is the same as multiplying x by 2**y.

**x ^ y**

Does a "bitwise exclusive or". Each bit of the output is the same as the corresponding bit in x if that bit in y is 0, and it's the complement of the bit in x if that bit in y is 1.
<img src="http://hyperphysics.phy-astr.gsu.edu/hbase/Electronic/ietron/xor.gif" width="300" >

## [Hacks 1](https://www.techiedelight.com/bit-hacks-part-1-basic/)
### problem 1: Determine whether an integer is even / odd 
`if (n & 1) == 1:`

    `print("Odd")   `

### Problem 2: Detect whether two integers hasve opposite signs or not 

`(x ^ y) < 0`

### Add 1 to a given integer 

-x = ~x + 1
-~x = x + 1 # ~x: invert all bits 

`		System.out.println(x + " + " + 1 + " is " + -~x);`

### Swap two numbers without using additional variables 

**XOR operator** : Property: x ^ x = 0

`if (x != y)`
	`{`
		`x = x ^ y;`
		`y = x ^ y;`
		`x = x ^ y;`
	`}`

## [Hacks 2](https://www.techiedelight.com/bit-hacks-part-2-playing-kth-bit/)

### Turn off k-th bit 

n & ~(1 << (k - 1))

### Turn on k-th bit 

n | (1 << (k - 1))

### Check if k-th bit is set for a number 

`	return n & (1 << (k - 1));`

<img src="https://raw.githubusercontent.com/dearleiii/LeetCode/master/wiki_imgs/kth_bit_set.png" width="300" >


### Toggle the k-th bit 

`	return n ^ (1 << (k - 1));`


## [Hacks 3](https://www.techiedelight.com/bit-hacks-part-3-playing-rightmost-set-bit-number/)

### Unset the rightmost set bit of a number 

n & (n - 1)

Since (n - 1) will have all the bits flipped after the rightmost set bit of n 

<img src="https://raw.githubusercontent.com/dearleiii/LeetCode/master/wiki_imgs/unset_lsbits.png" width="400" >


## Problems 

### [Swap two bits in a given integer](https://www.geeksforgeeks.org/how-to-swap-two-bits-in-a-given-integer/)? 

### [Swap two numbers without using a temporary variable](https://www.geeksforgeeks.org/swap-two-numbers-without-using-temporary-variable/)

### [Rotate bits of a number ](https://www.geeksforgeeks.org/rotate-bits-of-an-integer/)

### [Swap all odd and even bits ](https://www.geeksforgeeks.org/swap-all-odd-and-even-bits/)