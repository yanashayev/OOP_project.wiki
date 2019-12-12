**Polynom-** This class represents a Polynom, that a collection of monoms. the class support simple operations as:
add, multiply functionality, and others..

the Polynom class is supported on Monom , and checked by PolynomTest.
Polynom implements Polynom_Able.

**Polynom_able-** This interface represents a general Polynom: f(x) = a_1X^b_1 + a_2X^b_2 ... a_nXb_n, where: a_1, a_2 ... a_n are real numbers and b_1<b_2..<b_n are none negative integers (naturals).


**PolynomTest-** The class PolynomTest is a test class for Polynom

The way to build polynom is with help of monom,
polynom is a collection of monoms (in our project we exercised it by LinkedList)

a = coefficient

b = power

**Examples of polynom:** 2x+1, 5x^7-2, x+1, 17x^7+5x^2-3x+1.