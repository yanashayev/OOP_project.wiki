**Welcome to the OOP_project wiki!**


Our project represent functions on all issues.
Function, ComplexFunction, Polynom, Monom and some tests.
The Project is include of GUI that appearance the functions.

**function-** This interface represents a simple function of type y=f(x),
where both y and x are real numbers.

**functions-** This interface represents a collection of mathematical functions.

**complex_function-** This interface represents a complex function of type y=g(f1(x), f2(x)), where both f1, f2 are functions (or complex functions),
(y and x are real numbers and g is an operation: plus, mul, div, max, min, comp (f1(f2(x))).)

**cont_function- ** The interface represents a continuance function.

**ComplexFunction-** This class ComplexFunction implements complex_function, and represent complex function with 2 functions and operation.
y=g(f1(x), f2(x)).

**Polynom_able-** This interface represents a general Polynom:
f(x) = a_1X^b_1 + a_2*X^b_2 ... a_n*Xb_n,
 where: a_1, a_2 ... a_n are real numbers and b_1<b_2..<b_n are none negative integers (naturals).

**Polynom-**
This class represents a Polynom, that a collection of monoms.
the class support simple operations as:
add, multiply functionality, and others..

**PolynomTest-** The class PolynomTest is a test class for Polynom. 

**Monom_Comperator-** The class Monom_Comperator implements Comparator<Monom>.
the comparator is used to sort the monom in order of the power.

**Monom-**  This class represents a simple "Monom" of shape a*x^b, where a is a real
number and a is an integer (summed a none negative)
The class implements function and support simple operations as:
construction, value at x, derivative, add and multiply.

**MonomTest-** The class MonomTest is a test class for Monom.

**DF_params-** The class include some parameters that JSON need to read from JsonFile.

**Functions_GUI -** The class Functions_GUI implements functions. 
this class is output the graphic drawing of the functions.

**Functions_GUITest -** The class Functions_GUITest is a test class for Function_GUI.

**Operation-**
This class is a enum, that presents the set of operations applicable on function to compose a complex function from two functions.
for example:
Plus: plus(f1(x), f2(x)), 
Times: mul(f1(x), f2(x)),
Divid: div(f1(x), f2(x)),
Max: max(f1(x), f2(x)),
Min: min(f1(x), f2(x)),
Comp:comp(f1(x), f2(x)) == f1(f2(x)).

**Range-**  This class represents a simple 1D range of shape [min,max].

**StdDraw-** The class provides a basic capability for
creating drawings with your programs.
It uses a simple graphics model that allows you to create drawings consisting of points, lines, squares, circles, and other geometric shapes in a window on your computer and to save the drawings to a file. Standard drawing also includes facilities for text, color, pictures, and animation, along with user interaction via the keyboard and mouse.
