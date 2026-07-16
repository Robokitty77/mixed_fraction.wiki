Some of the contents of this page will be information you could pick up fairly easily upon scanning the source code, but the intent behind this is to make that an entirely optional undertaking.  

To start with, the struct itself is intentionally minimal. There are three unsigned integers for the numerator, denominator, and whole portion, and I'll be referring to them as such. There is also a single boolean that determines the sign of the overall fraction- I'll be referring to it as the sign bool.  

## Constructors
There are six different constructors.
1. Default constructor sets a fraction as equal to 0  
Whole portion and numerator get set to 0, denominator is 1, sign bool is positive.  
2. Takes an integer parameter, sets the whole portion to its value  
Numerator is set to 0, denominator is set to 1, sign bool is positive if the parameter is as well.  
3. Similar to above, but takes an unsigned integer  
Sign bool will always be set to positive.  
4. Takes two or three integer parameters, sets the first to the numerator, second to the denominator, third to the whole number  
Whole number defaults to 0 if not included.  
Sign bool will be negative if the whole portion is below zero, and/or if the numerator OR denominator are below zero.  
**Throws an invalid_argument exception if the denominator provided is zero.**  
5. Similar to above, but takes two or three unsigned integers  
Whole number defaults to 0 if not included.  
Sign bool will always be set to positive.  
**Throws an invalid_argument exception if the denominator provided is zero.**  
6. Takes a fraction parameter, functions as a copy constructor  
All fields set to match that of parameter.  

## Setters
1. setWhole, takes 1 integer parameter  
Reassigns the whole portion to be the given integer, sets sign bool to match its sign.  
2. setNumerator, takes 1 integer parameter  
Reassigns the numerator to be the given integer, sets sign bool to match its sign.  
3. setDenominator, takes 1 integer parameter  
Reassigns the denominator to be the given integer, sets sign bool to match its sign.  
**Throws an invalid_argument exception if the denominator provided is zero.**  

## Getters
1. getWhole  
Returns the current whole portion, with a sign matching the overall fraction.  
2. getNumerator  
Returns the current numerator, with a sign matching the overall fraction.  
3. getDenominator  
Returns the current denominator, with a sign matching the overall fraction.  
4. getProperNumerator  
Returns the value the numerator would have if the fraction were proper, with a sign matching the overall fraction.  
5. getImproperNumerator  
Returns the value the numerator would have if the fraction were improper, with a sign matching the overall fraction.  

## **@** Balancers  
These methods will definitively change the requested variable, and will attempt to keep the overall value of the fraction the same while doing so. If this is not possible (i.e. incompatible signs, or value of parameter higher than fraction net value), the fraction will favor rounding down, and return false after this is completed. 
1. **@** balanceWholeAs, takes 1 integer parameter  
Changes the whole portion to the parameter, adding to or subtracting from the numerator to maintain the value.  
2. **@** balanceNumeratorAs, takes 1 integer parameter  
Changes the numerator to the parameter, adding to or subtracting from the whole portion to maintain the value.  
3. **@** balanceDenominatorAs, takes 1 integer parameter  
Changes the denominator to the parameter, multiplying or dividing the numerator to maintain the value.  
Important note: This method uses a binary search to figure out the closest fractional representation in cases where precision must be lost. While the bounds are restricted as much as possible, runtime can get dragged out in fractions with particularly high numerators. Due to the nature of binary searching, this method is also a bit more intense on memory usage.  
**Throws an invalid_argument exception if the denominator provided is zero.**  

All 3 have alternate versions in which the parameter is an unsigned integer. Those versions calculate based on magnitude alone, leaving the sign of the fraction out of the math entirely. The logic is otherwise entirely identical. 

## **@** Rounding off
These three are **const,** and they return integers.  
1. **@** floored  
Returns an integer equivalent to the mathematical floor of the fraction's total value.  
2. **@** ceilinged  
Returns an integer equivalent to the mathematical ceiling of the fraction's total value.  
3. **@** rounded  
Returns an integer equivalent to floored if the fractional portion is less than one half, and ceilinged otherwise.  

These three edit the underlying fraction, and return void.  
1. **@** floor  
Cuts the fractional portion entirely, setting the fraction equal to its mathematical floor.  
2. **@** ceiling  
Rounds the fractional portion up, setting the fraction equal to its mathematical ceiling.  
3. **@** round  
If the fractional portion is less than one half, sets the fraction equal to its floor, and its ceiling otherwise.  

## Trait evaluation


## Trait emulation


## Trait forcing


## toString


## LCD 
