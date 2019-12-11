This class is an implemention of Polynom_able interface.<br />
The Polynom  is from the type of f(x) = a_1X^b_1 + a_2x^b_2 ... a_nX^b_n,<br />
 and does not consist the chars _ , (), /  and *.<br />
  For more information: https://en.wikipedia.org/wiki/Polynomial<br />

**The functions-**<br />

**Constructors:**<br />
•	Default constructor<br />
•	Copy constructor (deep copy)<br />
•	string constructor- Init a Monom from a String.<br />

**f-** Calculates a simple function of type y=f(x) – (implements of the interface function).<br />

**Add:**<br />
•	Polynom_able-  add 2 Polynoms.<br />
•	Monom- add a Monom to the Polynom.<br />

**Substract-** subtract between two Polynoms.<br />

**Multiply:**<br />
•	Polynom_able- Multiply 2 Polynoms.<br />
•	Monom- Multiply a Monom with a Polynom.<br />

**Equals-** Tests if the Polynom is logically equals to other one.<br />

**isZero-** Tests if this is the zero Polynom.<br />

**Root-**  Finds a numerical value between two values when f(x)=0 (or farther than that at most in eps).<br />

**Derivative-** Returns the Polynom’s derivative.<br />

**Area-** Computes a Riman's integral from x0 to x1 in eps steps.<br />
&nbsp;&nbsp;&nbsp;&nbsp; • For more information: https://en.wikipedia.org/wiki/Riemann_integral<br />

**Iterator-** Passing on the Polynom (on each Monom of the Polynom)<br />

**toString-** Returns a string of the Polynom.<br />
