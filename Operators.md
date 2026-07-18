Currently, fraction objects can play nicely with integers both signed and unsigned- and naturally, other fractions.  
As they exist currently, all of the mathematical operators carry a risk of overflow, aside from the modulus operators. In the future, I have plans to detect this and throw an appropriate error when this would happen, before values get changed. Other than that, I have no intentions to directly handle the overflowing, as that would very frequently require me to lose precision. Given that the origin point of this project was a frustration with a lack of precision, this isn't something I take lightly. Instead, the plan is to throw an error and place the ball in the court of the person using the library. That being said, none of this has been implemented quite yet.  

# Comparison Operators  
## <  
## <=  
## >  
## >=  
## ==  
## !=  

# Mathematical Operators  
By and large, these are designed to operate "the way you'd expect them to", and if there are no special notes for an operator's functionality, that's the intended interpretation.  
## ++  
## --  
## +  
## +=  
## -  
## -=  
## *  
## *=  
## /  
## /=  
## %  
## %=  

# Other Operators  
## long int()  
## unsigned int()  
## bool()  
## =  
## >>  
## <<  