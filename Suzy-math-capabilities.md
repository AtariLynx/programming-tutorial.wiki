# Math capabilities in Suzy

Multiplications and divisions are best understood by using the hexadecimal representation of numbers, as this aligns best with the addresses and registers of Suzy. We will use hexadecimal numbers from here on in.

## Multiplications
Suzy supports both signed and unsigned multiplications of two 16-bit factors.

$$product = multiplicand \times multiplier$$

For example, multiplying `$1234` by `$5678` as :

$`\$1234 \times \$5678 = \$06260060`$

Signed multiplications uses the negative notation for number, as indicated by the most significant (leftmost) bit for a number. You can calculate the negative number by these steps:
1. Use absolute (positive) value
2. Perform an exclusive or (XOR) operation with the maximum value ($FF for 8-bit and $FFFF for 16-bit numbers)
3. Add a value of 1

As an example, the negative decimal number -1234 translates to 1234 = $4D2 hexadecimal, which is $4D2 ^ $FFFF + $1 = $FB2D + $1 = $FB2E.

$`$FB2E \times $5678

|---|---|---|---|---|---|
|decimal|hex|decimal|hex|decimal|multiply|
|---|---|---|---|---|---|
|1 |2 |3 |4 |5 |6 |


## Divisions

$\frac{dividend}{divisor} = quotient + remainder$

$$\frac{EFGH}{NP} = ABCD + LM$$

asdas

