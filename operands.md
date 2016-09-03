# Normal Operands

* The “==” Operator compares the memory locations, which is never same for different objects whereas equals() compares the contents
* By contract, if two objects are equivalent according to the equals() method, then the hashCode() method must evaluate them to be ==.
* The “=” operand will get its meaning the first time used if a string starts before the operand then concat will be done otherwise a mathematical +. If digit starts and finish with string then the last “+” will concat all the rest will be mathematical +.

# Bitwise Operands
Using the bitwise operator can circumvent short-circuiting behavior:
boolean b = booleanExpression1() && booleanExpression2();
boolean b = booleanExpression1() & booleanExpression2();
If booleanExpression1() evaluates to false, then
booleanExpression2() is not evaluated in the first case, and
booleanExpression2() (and whatever side-effects it may have) is evaluated in the second case,
* X & Y is bitwise AND
* X | Y is bitwise OR
* X ^ Y is bitwise XOR

