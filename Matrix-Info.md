Matrices are an m x n grid of Fractions, where m and n are integers greater than 1.

The string representation of a Matrix begins with a '[' and ends with a ']', with all the numbers aligned in between. Example of a 4 x 3 Matrix:

     [    3         -3        0         3     

          4         -1        -3        3     

          -2        -2        0         -2    ]


The boolean representation of is True if the numerator is nonzero, False if it is zero.

The +, -, *, /, \**, >, <, ==, >=, <=, and != operators have all been overloaded to work with Fractions. All return a Fraction when one or both operands are Fractions.

# Methods

Fraction(numerator, denominator)<br/>
    Initialize a Fraction. Arguments are the numerator and denominator, both ints.<br/>
    :param numerator: The numerator.<br/>
    :param denominator: The denominator.<br/>
  
**evaluate()** evaluates the Fraction. It returns the int value of the Fraction if it exists, or the float value if not.

**input_fraction()** allows the user to input a Fraction in the form "\<sign>\<numerator> / \<denominator>". Whitespace between elements is ignored. Returns the Fraction the user input.

