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

## Balancers 


## Rounding off


## Trait evaluation


## Trait emulation


## Trait forcing


## toString


## LCD 
