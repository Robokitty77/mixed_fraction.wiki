Currently, fraction objects can play nicely with integers both signed and unsigned- and naturally, other fractions.  
As they exist currently, all of the mathematical operators carry a risk of overflow, aside from the modulus operators. In the future, I have plans to detect this and throw an appropriate error when this would happen. Other than that, I have no intentions to directly handle the overflowing, as that would very frequently require me to sacrifice precision. Given that the origin point of this project was a frustration with a lack of precision, this isn't something I take lightly- the user should have to explicitly consent to a loss of precision. Instead, the plan is to throw an error and place the ball in the court of the person using the library. That being said, that's for an update further on down the line.

# Comparison Operators  
All comparison operators return bool.  
A fraction's net value is what's considered in the evaluation. If two fractions carry an equivalent value, but express it differently, they will evaluate as if they were equivalent.  
By default, a fraction with a value of zero is considered to be **positive**. However, by taking a fraction with a value of zero and flipping the sign bool via `.negative()` or `.asNegative()`, it is possible to force the existence of a "negative zero".  
**As of right now, fractions with opposite sign bools cannot return as equivalent. Negative zero *does not equal* positive zero.**  
***
**<**  
1. Left Fraction, Right Signed Int  
2. Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
***
**<=**  
1. Left Fraction, Right Signed Int  
2. Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
***
**>**  
1. Left Fraction, Right Signed Int  
2. Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
***
**>=**  
1. Left Fraction, Right Signed Int  
2. Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
***
**==**  
1. Left Fraction, Right Signed Int  
2. Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
***
**!=**   
1. Left Fraction, Right Signed Int  
2. Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  

***

# **@** Mathematical Operators  
By and large, these are designed to operate "the way you'd expect them to", and if there are no special notes for an operator's functionality, that's the intended interpretation.  
***
**++**  
Will attempt to preserve how data is currently being stored- avoids altering a numerator or whole portion of zero.  
1. Prefix  
Returns a fraction object after it's incremented. 
2. Postfix  
Returns a fraction object prior to being incremented.  
***
**--**  
Will attempt to preserve how data is currently being stored- avoids altering a numerator or whole portion of zero.  
1. Prefix  
Returns a fraction object after it's decremented. 
2. Postfix  
Returns a fraction object prior to being decremented.  
***
**+**  
1. Left Fraction, Right Signed Int  
2. Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
Makes no attempt to reduce fractions before operating on them- there is a slight advantage to efficiency if passing in two fractions with already-equal denominators.  
***
**@ +=**   
1. Left Fraction, Right Signed Int  
2. **@** Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. **@** Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
Makes no attempt to reduce fractions before operating on them- there is a slight advantage to efficiency if passing in two fractions with already-equal denominators.  
***
**-**  
1. Left Fraction, Right Signed Int  
2. Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
Makes no attempt to reduce fractions before operating on them- there is a slight advantage to efficiency if passing in two fractions with already-equal denominators.  
***
**@ -=**  
1. Left Fraction, Right Signed Int  
2. **@** Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. **@** Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
Makes no attempt to reduce fractions before operating on them- there is a slight advantage to efficiency if passing in two fractions with already-equal denominators.  
***
**`*`**  
Multiplying an integer and a fraction will attempt to divide the denominator as much as possible before then multiplying the numerator, to keep the risk of overflow to a minimum.  
1. Left Fraction, Right Signed Int  
2. Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
Multiplying two fractions first attempts to cross-reduce them before they're also both reduced normally, to keep the risk of overflow to a minimum.  
***
**`@ *=`**  
Multiplying an integer and a fraction will attempt to divide the denominator as much as possible before then multiplying the numerator, to keep the risk of overflow to a minimum.  
1. Left Fraction, Right Signed Int  
2. **@** Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. **@** Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
Multiplying two fractions first attempts to cross-reduce them before they're also both reduced normally, to keep the risk of overflow to a minimum.  
***
**/**  
Dividing an integer and a fraction will attempt to divide the numerator as much as possible before then multiplying the denominator, to keep the risk of overflow to a minimum.  
1. Left Fraction, Right Signed Int  
2. Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
Dividing two fractions first attempts to cross-reduce them before they're also both reduced normally, to keep the risk of overflow to a minimum.  
***
**@ /=**  
Dividing an integer and a fraction will attempt to divide the numerator as much as possible before then multiplying the denominator, to keep the risk of overflow to a minimum.  
1. Left Fraction, Right Signed Int  
2. **@** Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. **@** Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
Dividing two fractions first attempts to cross-reduce them before they're also both reduced normally, to keep the risk of overflow to a minimum.  
***
**%**  
1. Left Fraction, Right Signed Int  
2. Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  
***
**@ %=**  
Returning an integer modulus can cause dangerous false positives.  
A return value of zero on an operation `A % B` is often used to signify that B evenly divides A. In cases where precision is lost due to a non-fraction return type, a return value of zero only means that the remainder upon division was less than one. In order to properly certify that a fraction can evenly divide an integer, use `%` instead of `%=`, or create a new fraction on the spot.  
1. Left Fraction, Right Signed Int  
2. **@** Left Signed Int, Right Fraction  
3. Left Fraction, Right Unsigned Int  
4. **@** Left Unsigned Int, Right Fraction  
5. Left Fraction, Right Fraction  

***

# Other Operators  
***
**long int()**  
Functions identically to using .floored(), purely a differentiation of style.  
***
**unsigned int()**  
Functions nearly identically to .floored(), but returns an unsigned int. Exactly identical to using .asPositive().floored().  
***
**bool()**  
Dubiously even necessary, but added to facilitate some of my own testing.  
Returns true if the fraction is not zero.  
***
**=**  
1. Signed Int  
The fraction's whole portion is set as equivalent to the integer, and its numerator is discarded. Sign bool is set to match the sign of the integer.  
2. Unsigned Int  
The fraction's whole portion is set as equivalent to the integer, and its numerator is discarded. Sign bool is set to positive.  
3. Fraction  
All fields of the provided fraction are copied.  
***
**>>**  
Left Istream, Right Fraction  
Currently nonfunctional while I sort out the particulars of how this operator will work.  
The most likely course of action is that the operator will attempt to read in a format of W N/D or just N/D.  
If two consecutive numbers are provided with only whitespace to separate them, they will be read as a whole portion and numerator, and the operator will expect a '/' character to follow before a final number, the denominator.  
Two numbers split up by a '/' character will be evaluated as numerator and denominator, and the whole portion will be set to zero.  
A '-' character appearing anywhere within the sequence will mark the sign bool as negative.  
***
**<<**  
Left Ostream, Right Fraction  
Inserts `.toString()` into the ostream, a numeric representation of the current fraction's sign and magnitude. 