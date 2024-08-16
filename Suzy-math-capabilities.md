# Math capabilities in Suzy

Multiplications and divisions are best understood by using the hexadecimal representation of numbers, as this aligns best with the addresses and registers of Suzy. We will use hexadecimal numbers from here on in.

## Multiplications
Suzy supports both signed and unsigned multiplications of two 16-bit factors.

$$product = multiplicand \times multiplier$$

For example, multiplying `$1234` by `$5678` as :

$`\$1234 \times \$5678 = \$06260060`$

## Suzy registers 
Here are the definitions from lynx.inc with some editing to highlight the groups of addresses. Also note that the address space is not contiguous and has some unused addresses.
```
MATHD = $FC52   MATHP = $FC56   MATHH = $FC60    MATHM = $FC6C
MATHC = $FC53   MATHN = $FC57   MATHG = $FC61    MATHL = $FC6D
MATHB = $FC54                   MATHF = $FC62    MATHK = $FC6E
MATHA = $FC55                   MATHE = $FC63    MATHJ = $FC6F
```

The addresses form pairs of two or four bytes depending on the mathematical operation you want to perform. The combinations are `ABCD`, `EFGH`, `NP`, `JKLM` as can be seem from the grouping in the address list above, but also `AB` and `CD` in case of a multiplication. It might seem strange that the order of the individual bytes in a group comes reversed when looking from low to high addresses. We will see later how this makes sense.

The behavior of the individual addresses deserves some attention. When writing 2-byte (16-bit) or 4-byte values (32-bit) to the addresses to B, D, F, H, K or M, a `$00` will automatically be written to the nearest byte with a higher address. That will be A, C, G, E, L and J respectively. This is very useful as you will see in a moment.



## Unsigned multiplications
Suzy can perform both signed and unsigned multiplications. We will look at unsigned multiplications first. Suzy uses the registers A and B for the 16-bit multiplicand, C and D for the 16-bit multiplier and E, F, G and H for a 32-bit resultant product. 
In mathematical form this means:

$AB \times CD = EFGH$

Positive 16-bit numbers can use values ranging from 0 to 65535 ($0000 to $FFFF) for each of the two factors AB and CD. These registers for the individual bytes A through H are located at the respective hardware addresses of MATHA to MATHH. Remember that these are not sequential in the address space. Refer to the table above to see the corresponding address for each register. 

Some examples of calculations using Suzy's 
| Type | Multiplicand | A | B | Multiplier | C | D | Product | E | F | G | H |
|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|:---|
|unsigned|$1234|$12|$34|$5678|$56|$78|$06260060|$06|$26|$00|$60|
|signed|-$1234|$ED|$CC|$5678|$56|$78|$F9D9FFA0|$F9|$D9|$FF|$A0|
|signed|-$1234|$ED|$CC|-$5678|$A9|$88|$06260060|$06|$26|$00|$60|

Multiplications in Suzy are performed by writing the multiplier to registers D and C, then the multiplicand to B and A. The final write of A starts the multiplication. 

As you saw before, the hardware addresses for AB and CD are laid out in reverse order: `MATHD`, `MATHC`, `MATHB` and `MATHA`. You will write the bytes for the values in the multiplication in that exact order for two reasons:

1. Writing to address `MATHA` starts a multiplication. At that point all bytes must have been written to AB and CD, so MATHA must come last. Because MATHA is the highest address a writing order from MATHD to MATHA is most logical.
2. Since a write to MATHD clears MATHC, and a write to MATHB clears MATHA, you need to set MATHD before MATHC, and MATHB before MATHA. This avoids overwriting MATHC or MATHA values. You could not really write to MATHA first, as this triggers the start of the operation.

Normal unsigned multiplications take 44 ticks to complete. 

## Signed multiplications

Signed multiplications use the negative notation for numbers. The negative flag is indicated by the most significant (leftmost) bit for a number. You can calculate the negative number in hexadecimal notation by following these steps:
1. Use absolute (positive) value of number
2. Perform an exclusive or (XOR) operation with the maximum value ($FF for 8-bit, $FFFF for 16-bit numbers and $FFFFFFFF for 32-bit numbers)
3. Add a value of 1

As an example, the negative number `-$1234` translates to a positive value of `$1234`, which becomes `$1234 ^ $FFFF + $1` = `$EDCB + $1` = `$EDCC` as a signed hexadecimal value.

```
-$1234 * $5678 = $EDCC * $5678 = $F9D9FFA0 (signed) = -$6260060 = -103.153.760d
-$1234 * -$5678 = $EDCC * $A988 = $ (signed) = -$6260060 = -103.153.760d
```

When performing multiplications with signed math, you can use negative numbers in the range of `-32768` to `+32767` decimal (`$8000` to `$7FFF` in hexadecimal). Suzy executes the signed math by changing the written values to AB and CD to positive values (if necessary) and storing the sign. The original values in AB and CD will have changed before the multiplication. THe calculation is done with positive numbers and after completion the conversion to a negative number will be performed if required based on the stored signs of AB and CD.

Strangely enough the value of $0000 is regarded as a negative number. This does not 
## Divisions

$\frac{dividend}{divisor} = quotient + remainder$

$$\frac{EFGH}{NP} = ABCD + LM$$

asdas

The real benefit is that when you have a low (single byte) value for AB or CD you can stop after writing the D or B value.