AIM To study and implement looping constructs in Python using while loops to perform repetitive operations such as numerical calculations, sequence generation, string processing, and searching operations.

THEORY Loops in Python are used to execute a block of code repeatedly as long as a given condition remains true. The while loop is a condition-controlled loop where the number of iterations depends on the evaluation of a logical expression. It is especially useful when the number of repetitions is not known in advance.

The while loop works by initializing a control variable, checking a condition, executing statements, and updating the control variable until the condition becomes false. Control statements such as break and continue are used to alter the normal flow of loop execution. These loops are commonly applied in problems such as factorial calculation, Fibonacci series generation, reversing numbers, palindrome checking, counting digits, searching elements in lists, and filtering numbers based on conditions.

ALGORITHM 1: DISPLAY NUMBERS FROM 1 TO 5 USING FOR LOOP

Start

Initialize a for loop to iterate from 1 to 5 using range()

Print the value of the loop variable in each iteration

Repeat until all values in the range are completed

Stop

ALGORITHM 2: PRINT ODD NUMBERS FROM 1 TO 10 USING FOR LOOP

Start

Initialize a for loop using range from 1 to 10 with step value 2

In each iteration, display the value of the loop variable

Repeat until the loop completes all values in the range

Stop

ALGORITHM 3: PRINT EVEN NUMBERS FROM 1 TO 10 USING FOR LOOP

Start

Initialize a for loop using range from 2 to 10 with step value 2

In each iteration, display the value of the loop variable

Repeat until all values in the range are completed

Stop

ALGORITHM 4: FIND THE SUM OF FIRST N NATURAL NUMBERS USING FOR LOOP

Start

Input a number n from the user

Initialize a variable total with value 0

Initialize a for loop from 1 to n

Add the current value of the loop variable to total

Repeat until the loop completes

Display the sum stored in total

Stop

ALGORITHM 5: DISPLAY ELEMENTS OF A 3×3 MATRIX USING NESTED FOR LOOPS

Start

Create a 3×3 matrix with elements arranged in rows and columns

Initialize an outer loop to iterate through rows (0 to 2)

Inside it, initialize an inner loop to iterate through columns (0 to 2)

Display the element at position A[i][j]

Repeat the inner loop for all columns of a row

Move to the next line after completing each row

Repeat until all rows are displayed

Stop

ALGORITHM 6: MATRIX MULTIPLICATION USING NESTED FOR LOOPS

Start

Create two 3×3 matrices A and B

Create a result matrix initialized with zeros

Use an outer loop to iterate through rows of matrix A

Use a second loop to iterate through columns of matrix B

Initialize a third loop to perform multiplication of corresponding elements

Multiply elements A[i][k] and B[k][j] and add the result to Result[i][j]

Repeat the third loop for all values of k

Repeat steps 5 to 8 for all columns

Repeat steps 4 to 9 for all rows

Display the resulting matrix

Stop

ALGORITHM 7: PRINT ALL POSSIBLE COMBINATIONS OF THREE DIGITS

Start

Initialize three digits and store them in a list

Use the first loop to select the first digit

Use the second loop to select the second digit

Use the third loop to select the third digit

Check that all three selected digits are different

If all digits are different, display the combination

Repeat until all possible combinations are generated

Stop

ALGORITHM 8: PRINT AN INVERTED RIGHT-ANGLED TRIANGLE PATTERN

Start

Initialize a for loop to run from 5 down to 1

In each iteration, print the symbol “*” repeated i times

Move to the next line after each iteration

Repeat until the loop ends

Stop

ALGORITHM 9: PRINT A PYRAMID STAR PATTERN

Start

Set the number of rows for the pyramid

Initialize a for loop from 1 to the number of rows

Print spaces equal to (rows − current row number)

Print the symbol “* ” repeated equal to the current row number

Move to the next line after each iteration

Repeat until all rows are printed

Stop

CONCLUSION Thus, we successfully studied and implemented while loop constructs in Python. The experiment demonstrated how repetitive tasks and logical operations can be efficiently performed using loops, helping in solving mathematical problems, processing strings, and handling data collections effectively.# exp8
