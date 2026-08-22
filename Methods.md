Some of the contents of this page will be information you could pick up fairly easily upon scanning the source code, but the intent behind this is to make that an entirely optional undertaking.  

To start with, the struct itself is intentionally minimal. There are three unsigned integers for the numerator, denominator, and whole portion, and I'll be referring to them as such. There is also a single boolean that determines the sign of the overall fraction- I'll be referring to it as the sign bool.  

## Constructors
There are eight different constructors.
1. Default constructor sets a fraction as equal to 0  
Whole portion and numerator get set to 0, denominator is 1, sign bool is positive.  
2. Takes an integer or long parameter  
Sets the whole portion to its value.  
Numerator is set to 0, denominator is set to 1.  
Sign bool set to match sign of parameter.    
3. Similar to above, but takes an unsigned integer  
Sign bool will always be set to positive.  
4. Takes two or three integer or long parameters  
Sets the first to the numerator, second to the denominator, third to the whole number.  
Whole number defaults to 0 if not included.  
Sign bool will be negative if the whole portion is below zero, and/or if the numerator OR denominator are below zero.  
**Throws an invalid_argument exception if the denominator provided is zero.**  
5. Similar to above, but takes two or three unsigned integers  
Whole number defaults to 0 if not included.  
Sign bool will always be set to positive.  
**Throws an invalid_argument exception if the denominator provided is zero.**  
6. Takes a fraction parameter  
Functions as a copy constructor.  
All fields set to match that of parameter.  

## Setters
1. setWhole, takes 1 integer parameter  
Reassigns the whole portion to be the given integer, sets sign bool to match its sign.  
2. setNumerator, takes 1 integer parameter  
Reassigns the numerator to be the given integer, sets sign bool to match its sign.  
3. setDenominator, takes 1 integer parameter  
Reassigns the denominator to be the given integer, sets sign bool to match its sign.  
**Throws an invalid_argument exception if the denominator provided is zero.**  

All 3 have alternate versions in which the parameter is an unsigned integer. Those versions assign based on magnitude alone, and will leave the sign bool untouched.

## Getters
1. whole  
Returns the current whole portion, with a sign matching the overall fraction.  
2. numerator  
Returns the current numerator, with a sign matching the overall fraction.  
3. denominator  
Returns the current denominator, with a sign matching the overall fraction.  
4. properNumerator  
Returns the value the numerator would have if the fraction were proper, with a sign matching the overall fraction.  
5. improperNumerator  
Returns the value the numerator would have if the fraction were improper, with a sign matching the overall fraction.  

## **@** Balancers  
These methods **will** definitively change the requested variable, and will *attempt* to keep the overall value of the fraction the same while doing so. If this is not possible (i.e. incompatible signs, or value of parameter higher than fraction net value), the fraction will favor rounding down, and return false after this is completed.  
If altering the requested variable did **not** result in the net value having to change, the fraction has "stayed true" to its original value and thus will return true.  
1. **@** balanceWholeAs, takes 1 integer parameter  
Changes the whole portion to the parameter, adding to or subtracting from the numerator to maintain the value.  
2. **@** balanceNumeratorAs, takes 1 integer parameter  
Changes the numerator to the parameter, adding to or subtracting from the whole portion to maintain the value.  
3. **@** balanceDenominatorAs, takes 1 integer parameter  
Changes the denominator to the parameter, multiplying or dividing the numerator to maintain the value.  
Important note: This method uses a sort of binary search to figure out the closest fractional representation in cases where precision must be lost. While the bounds are restricted as much as possible, runtime can get dragged out in fractions with particularly high numerators. Due to the nature of binary searching, this control flow is also a bit more intense on memory usage.  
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
All of these methods are **const,** and they return bool.  
1. isPositive  
Returns true if the sign bool is positive, false otherwise.  
2. isNegative  
Returns true if the sign bool is negative, false otherwise.  
3. isReduced  
Returns true if the numerator and denominator do not share any factors, false otherwise.  
4. isProper  
Returns true if the numerator isn't greater than the denominator, false otherwise.  
5. isImproper  
Returns true if the numerator is greater than or equal to the denominator, false otherwise.  

Note: If you know for certain that you want your fraction to have a certain trait, just use the trait enforcing method. The reduction trio of methods are the roughest on runtime, but they contain protections to allow fractions to leave the method as soon as possible, catching most numerator and denominator pairs that don't need reduction.  

## Trait emulation
All of these methods are **const,** and they return a fraction object. 
1. asPositive  
Returns an alternate version of the current fraction with a positive sign bool.  
2. asNegative  
Returns an alternate version of the current fraction with a negative sign bool.  
3. asOpposite  
Returns an alternate version of the current fraction with the opposite sign bool.  
4. asReduced  
Returns an alternate version of the current fraction that is reduced.  
5. asProper  
Returns an alternate version of the current fraction that is proper.  
This method currently carries a risk of overflow.  
6. asImproper  
Returns an alternate version of the current fraction that is fully improper.  
This method currently carries a risk of overflow.  
7. asInverted  
Returns an alternate version of the current fraction with the numerator and denominator swapped.  
This method currently carries a risk of overflow.  
To minimize this chance, the value gets split between the whole portion and the numerator.  

Note: These methods just create a copy and use the corresponding trait enforcing method. They're just an extra tool to help code look a little nicer.  

## Trait enforcing
All of these methods edit the current fraction, and return void. 
1. positive  
Edits the current fraction to have a positive sign bool.  
2. negative  
Edits the current fraction to have a negative sign bool.  
3. opposite  
Edits the current fraction to have the opposite sign bool.  
4. reduce  
Edits the current fraction to reduce its numerator and denominator.  
5. proper  
Edits the current fraction to shift its total value into the whole portion, leaving a minimal value in the numerator.  
This method currently carries a risk of overflow.  
6. improper  
Edits the current fraction to shift its total value into the numerator, leaving nothing in the whole portion.  
This method currently carries a risk of overflow.  
7. invert  
Edits the current fraction to swap its numerator and denominator values.  
This method currently carries a risk of overflow.  
To minimize this chance, the value gets split between the whole portion and the numerator.  

As stated before, .reduce() is going to be the biggest drag to runtime, because it was truly impossible to implement without a loop. Specifically, its worst-case runtime will happen if a fraction with a numerator and denominator consisting of a prime number and a smaller even number attempts to reduce. This will result in a runtime of O(n/2), in which n is said smaller even number.  
Notably, .isReduced() shares a worst-case runtime under the same conditions, which is the reason for the disclaimer above. Calling .reduce() only if .isReduced() returns false won't actually prevent those worst cases and will only serve to make cases that *can* be reduced take up more runtime.  

## toString
Returns a string representation of the current fraction, and it is what the insertion operator uses. It returns a string in one of three formats:  
"W", if the numerator contains a zero.  
"N/D", if the whole portion contains a zero.  
"W N/D", otherwise.  
If the sign bool is currently negative, the first character in the string will be a dash (-).  

## LCD 
Returns void, takes and edits two fraction pointer parameters.  
After the function runs, the two fractions will have retained their overall values, but their denominators will be the same.  
This function currently carries a risk of overflow.  