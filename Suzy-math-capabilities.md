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

As an example, the negative number `-$1234` translates to a positive value of `$1234`, which becomes `$1234 ^ $FFFF + $1` = `$EDCB + $1` = `$EDCC` as a signed hexadecimal value.

```
-$1234 * $5678 = $EDCC * $5678 = $F9D9FFA0 (signed) = -$6260060 = -103.153.760d
-$1234 * -$5678 = $EDCC * $A988 = $ (signed) = -$6260060 = -103.153.760d
```

## Suzy registers 
Here are the definitions from lynx.inc with some editing to highlight the groups of addresses. Also note that the address space is not contiguous and has some unused addresses.
```
MATHD = $FC52   MATHP = $FC56   MATHH = $FC60    MATHM = $FC6C
MATHC = $FC53   MATHN = $FC57   MATHG = $FC61    MATHL = $FC6D
MATHB = $FC54                   MATHF = $FC62    MATHK = $FC6E
MATHA = $FC55                   MATHE = $FC63    MATHJ = $FC6F
```


It is important to note it this implies that the order of writing the individual bytes is very important. 
Multiplications in Suzy are performed by writing the multiplier to registers D and C, then the multiplicand to B and A. The final write of A starts the multiplication. 

| Type | Multiplicand | A | B | Multiplier | C | D | Product | E | F | G | H |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|unsigned|$1234|$12|$34|$5678|$56|$78|$06260060|$06|$26|$00|$60|
|signed|-$1234|$ED|$CC|$5678|$56|$78|$F9D9FFA0|$F9|$D9|$FF|$A0|
|signed|-$1234|$ED|$CC|-$5678|$A9|$88|$06260060|$06|$26|$00|$60|

## Unsigned multiplications
Multiplications with positive 16-bit numbers can use values ranging from 0 to 65535 ($0000 to $FFFF) for each of the two factors. Suzy uses the registers A and B for the multiplicand, C and D for the multiplier and E, F, G and H for a 32-bit resultant product.

$AB \times CD = EFGH$

As you can see, the hardware addresses for AB and CD are laid out in reverse order: `MATHD`, `MATHC`, `MATHB` and `MATHA`. You will write the bytes for the values in the multiplication in that exact order for two reasons.
1. A write to address `MATHA` The hardware is implemented in such a way that writing to D and B will also write a value $00 to C and A respectively. 

## Signed multiplications

When performing multiplications with signed math, you can use negative numbers in the range of `-32768` to `+32767` decimal (`$8000` to `$7FFF` in hexadecimal). Suzy executes the signed math by changing the written values to AB and CD to positive values (if necessary) and storing the sign. The original values in AB and CD will have changed before the multiplication. THe calculation is done with positive numbers and after completion the conversion to a negative number will be performed if required based on the stored signs of AB and CD.

## Divisions

$\frac{dividend}{divisor} = quotient + remainder$

$$\frac{EFGH}{NP} = ABCD + LM$$

asdas

