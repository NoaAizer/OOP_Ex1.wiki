This class is an implemention of complex_function interface.<br />
 This class represents a complex function that have a left and right branches, with an operator in the middle.
Each complex function have these three fields: leftFunc, rightFunc, op.<br />
 Each branch can be a complex function by itself.<br />

 **The functions-**<br />

 **Constructors:**<br />
  We have 6 constructors for complex function: one for each place the operator can be in (first, second, third).
  The constructors also handle the cases which in the operator can appears as a String, also in each place.<br />
  We have a constructor that builds a complex function from a Polynom, a Monom, a complex function and a function.<br />
 
 **plus-** sums up the leftFunc and the rightFunc<br />
 **mul-** multiplies the leftFunc by the rightFunc<br />
 **div-** divides the leftFunc by the rightFunc<br />
 **max-** returns the max value between the leftFunc and the rightFunc<br />
 **min-** returns the min value between the leftFunc and the rightFunc<br />
 **comp-** returns the function composition of this leftFunc on this rightFunc<br />
 **left-** returns the leftFunc<br />
 **right-** returns the rightFunc<br />
 **getOp-** returns the operation of this complex function<br />
 **f(x)-** computes the value of this complex function with the given value<br />
 **initFromString-** creates a complex function from a given String<br />
 **copy-** deep copies this complex function<br />
**toString-** prints to user this complex function.

**equals-** checkes if two complex functions are eqauls. while we were working on this project,
   we found out that it is impossible for us to determine if two function are equals by a String (factors can divided by 
each other etc.)-<br />
The best way to test if two complex functions are equals is to check if their values with a few different numbers are equals.
So we built a visual equals function to determine if it's true or false, checking all the values between -1 to 1, each time increasing the number by 0.0000001 (Epsilon) <br />
 * **Note:** In most cases this system is working, except when the two functions are equal between x= -1 and x= 1 but in the other x values they have different values.<br />


