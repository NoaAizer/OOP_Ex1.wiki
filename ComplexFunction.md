This class is an implemention of complex_function interface.<br />
 This class represents a complex function that have a left and right branches, with an operator in the middle.
Each complex function have these three fields: leftFunc, rightFunc, op.<br />
 Each branch can be a complex function by itself.<br />
 The functions-<br />
 Constructors:<br />
  We have 6 constructors for complex function: one for each place the operator can be in (first, second, third).
  The constructors also handle the cases which in the operator can appears as a String, also in each place.<br />
  We have a constructor that bulids a complex function from a Polynom, a Monom, a complex function and a function.<br />
  plus- sums up the leftFunc and the rightFunc<br />
  mul- multiplaies the leftFunc by the rightFunc<br />
  div- divides the leftFunc by the rightFunc<br />
  max- returns the max value between the leftFunc and the rightFunc<br />
   min- returns the min value between the leftFunc and the rightFunc<br />
   comp- returns the function composition of rightFunc on leftFunc<br />
   left- returns the leftFunc<br />
   right- returns the rightFunc<br />
   gerOp- returns the operation of this complex function<br />
   f- computes the value of this complex function with the given value<br />
   initFromString- creates a complex function from a given String<br />
   copy- deep copies this complex function<br />
   equals- checkes if two complex functions are eqauls. while we were working on this project,
   we found out that it is impossible for us to determine if two function are equals by a String (facrtors can divided by each other etc.)-<br />
   The best way to test if two complex functions are equals is to check if their values with a few different numbers are equals.
 In most cases this system is working, exept when _______.<br />
So we bulid a visual equals function to determine if it's true or false, checking all the values between -1 to 1, each time incrising the number by 0.0000001 <br />
toString- prints to user this complex function.
