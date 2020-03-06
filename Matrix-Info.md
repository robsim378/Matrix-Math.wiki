Matrices are an m x n grid of Fractions, where m and n are integers greater than 0.

The string representation of a Matrix begins with a '[' and ends with a ']', with all the numbers aligned in between. Example of a 4 x 3 Matrix:

     [    3         -3        0         3     

          4         -1        -3        3     

          -2        -2        0         -2    ]


The boolean representation of a Matrix is False if all elements are 0 and True in all other cases.

The +, -, \*, \*\*, ==, and != operators have all been overloaded to work with Matrices. The + and - operator add or subtract the corresponding elements in the two matrices, the * operator performs matrix multiplication on the two, the \** operator multiplies the matrix on the left by itself n times, where n is the second operand, and the == and != operators check if the two matrices are the same.

# Methods

**Matrix(rows, cols)** initializes a Matrix. All Matrices are initialized as a *rows* x *cols* Matrix containing only zeroes.

**copy_matrix()** returns a copy of the Matrix it is used on that is stored at a different address and can thus be change without changing the original Matrix.

**add_to_entry(other, row, col)** adds *other*, which should be either an int or a Fraction, to the matrix it is used on at the designated *row* and *col* and returns the resulting Matrix.

**swap_rows(first_row, second_row)** swaps the two rows designated by the user and returns the resulting Matrix. One of the three elementary row operations.

**add_row(first_row, factor, second_row)** adds the elements of the first row multiplied by *factor* to their corresponding elements in the second row and returns the resulting Matrix. One of the three elementary row operations.

**multiply_row(row, factor)** multiplies all the entries in a designated *row* by *factor* and returns the resulting Matrix. One of the three elementary row operations.

**find_determinant()** finds the determinant of the Matrix on which it is used, if it exists, and stores it. Returns the determinant if it exists or None if the matrix has no determinant.

**gaussian_elimination()** computes the reduced row echelon form of the Matrix on which it is used and stores it. Returns the reduced row echelon form matrix.

**find_solution()** computes the solution of the augmented matrix it is used on and stores it. The solution can be either None if there is no solution, an n x 1 matrix where n is the number of variables if there is a unique solution, or a list of m lists where m is the number of independent variables if there are infinite solutions. Each of the m lists contains two entries: the number of the independent variable (e.g. if x2 is the independent variable, the first entry will be 2) and the n x 1 matrix representing the vector associated with that independent variable.

**output_solution()** returns the solution of the Matrix  as a formatted string. If there is no solution, returns None.

**find_inverse()** finds the inverse of the Matrix it is used on and returns the inverse as a Matrix if it exists or None if the Matrix has no inverse.

**find_transpose()** returns the transpose of the matrix on which it is used.

**find_minor(row, col)** finds the ij minor of the matrix on which it is called, where i is *row* and j is *col*. Returns None if used on a 1 x 1 matrix since there is no clear definition for the minor of its entry.

**find_cofactor_matrix()** returns the cofactor matrix of the matrix on which it is called.

**find_adjoint_matrix()** returns the adjoint matrix of the matrix on which it is called.

**input_matrix()** allows the user to input a Matrix.