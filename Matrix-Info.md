Matrices are an m x n grid of Fractions, where m and n are integers greater than 0.

The string representation of a Matrix begins with a '[' and ends with a ']', with all the numbers aligned in between. Example of a 4 x 3 Matrix:

     [    3         -3        0         3     

          4         -1        -3        3     

          -2        -2        0         -2    ]


The boolean representation of a Matrix is False if all elements are 0 and True in all other cases.

The +, -, *, \**, ==, and != operators have all been overloaded to work with Matrices. The + and - operator add or subtract the corresponding elements in the two matrices, the \** operator performs matrix multiplication on the two, and the == and != operators check if the two matrices are the same.

# Methods

**Matrix(rows, cols)** initializes a Matrix. All Matrices are initialized as a rows x cols Matrix containing only zeroes.

**find_determinant()** finds the determinant of the Matrix it is used on, if it exists, and stores it. Returns the determinant if it exists or None if the matrix has no determinant.

**find_inverse** finds the inverse of the Matrix it is used on and returns the inverse as a Matrix if it exists or None if the Matrix has no inverse.

