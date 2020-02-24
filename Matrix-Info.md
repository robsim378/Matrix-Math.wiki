Matrices are an m x n grid of Fractions, where m and n are integers greater than 0.

The string representation of a Matrix begins with a '[' and ends with a ']', with all the numbers aligned in between. Example of a 4 x 3 Matrix:

     [    3         -3        0         3     

          4         -1        -3        3     

          -2        -2        0         -2    ]


The boolean representation of a Matrix is False if all elements are 0 and True in all other cases.

The +, -, *, \**, ==, and != operators have all been overloaded to work with Matrices. The + and - operator add or subtract the corresponding elements in the two matrices, the \** operator performs matrix multiplication on the two, and the == and != operators check if the two matrices are the same.

# Methods

Fraction(numerator, denominator)<br/>
    Initialize a Fraction. Arguments are the numerator and denominator, both ints.<br/>
    :param numerator: The numerator.<br/>
    :param denominator: The denominator.<br/>
  
**evaluate()** evaluates the Fraction. It returns the int value of the Fraction if it exists, or the float value if not.

**input_fraction()** allows the user to input a Fraction in the form "\<sign>\<numerator> / \<denominator>". Whitespace between elements is ignored. Returns the Fraction the user input.

