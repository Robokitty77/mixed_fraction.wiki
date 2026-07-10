# Foreword
## Why Use This
**You should use this library if:**
* You are willing to replace floating points in favor of fractions.
* You need high precision after the decimal point (0.123...).
* You need relatively high efficiency for this level of precision

**You should NOT use this library if:**
* You require variables to control everything behind the scenes (ex. fractions do not automatically become proper or improper)
* You expect precision to the high billions (at this current implementation, please see issue #1)

## Design Philosophy
### Precision
The root of this project stems from a desire for precision that conventional floating point arithmetic just cannot keep up with. This library is rigorous with its maintenance of precision during mathematical operations, allowing comparison operators to return results down to a granular level of precision.

Because of this, this library essentially ignores the existence of floats. They are never used in calculations, returned from methods, or taken as parameters. The proportion of floating point numbers that lose precision, even immediately upon declaration, is simply too high.

Some operators and methods by definition must lose precision, such as the floor method. These are marked with @, and are explained in more depth in the "Loss of Precision" page.
### Efficiency
Fractions has been built for usage in low resource environments. This means certain things - particularly, variable declaration and methods - are avoided. When possible, fractions will not call external functions in favor of resolving it with mathematics in scope. Fractions also avoid using loops, except where loops are the only reasonable efficient solution.

In other words, large amounts of fractions should not be resource intensive on your program (within reason).
### #include
Fractions intentionally avoids include statements, as to both lower memory usage and decrease dependencies. Currently, at the time of writing, you only need the libraries String and stdexcept. If you decide to modify the code or contribute, please try to adhere to these standards.
