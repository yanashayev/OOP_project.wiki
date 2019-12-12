**ComplexFunction-** This class ComplexFunction implements complex_function, and represent complex function with 2 functions and operation. y=g(f1(x), f2(x)).

ComplexFunction implements complex_function.
Complex Function is a intergration of functions all types.
(monom, polynom, complex function..)
complex function is two functions with operation between of them.

**complex_function-** This interface represents a complex function of type y=g(f1(x), f2(x)), where both f1, f2 are functions (or complex functions), (y and x are real numbers and g is an operation: plus, mul, div, max, min, comp (f1(f2(x))).)

theres some ways to build complex function.

one of them:

**public ComplexFunction(Operation op, function left, function right) {}**

left - function that must be exist.
right - maybe exist.
operation - the operation between the left and right.

**Example for complex function-**

Mul(2x,4x^2)
Plus(Mul(2x,4x^2),4x)
...