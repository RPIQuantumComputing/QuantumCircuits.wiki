# How to Multiply Matrices?

Matrix multiplication is essential to determine the states of qubits. Although matrix multiplication seems intimidating at first glance, following these three steps can quickly compute it.

1. Check the dimension of the matrices.
2. Guess the dimension of the outcome matrix.
3. Dot products & fill in.

## Check the Dimension of the Matrices

Let's say you are given two different matrices: $A$ and $B$, and you must operate multiplication. Unfortunately, you cannot always find the product of two matrices. There is a requirement to make multiplication happen: the number of columns in the first matrix (matrix $A$) and the number of rows in the second matrix (matrix $B$) must match. That is, if you got matrices $A_{a \times b}$ and $B_{c \times d}$, and you find $b = c$, you can find their product. Else, the product of these matrices is not defined.

$$ AB =
\begin{bmatrix} a_{11}&a_{12}&a_{13} \\
                a_{21}&a_{22}&a_{23} \end{bmatrix}
\begin{bmatrix} b_{11}&b_{12}&b_{13} \\
                b_{21}&b_{22}&b_{23} \\
                b_{31}&b_{32}&b_{33} \end{bmatrix} $$

In this example, $A$ is a $2 \times 3$ matrix, and $B$ is a $3 \times 3$ matrix. You can immediately know finding $AB$ is possible because the number of columns in matrix $A$ (3) matches the number of rows in matrix $B$ (3).

$$ CD = 
\begin{bmatrix} 3&-1&7 \\
                -9&3&6 \end{bmatrix}
\begin{bmatrix} 1&7 \\
                5&-4 \\
                2&6 \\
                4&0 \end{bmatrix} $$

This time, finding $CD$ is impossible. The number of columns in matrix $C$, the first matrix, is 3, but the number of rows in matrix $D$, the second matrix, is 4. Since the numbers do not match, it is impossible to compute this matrix multiplication. As we will mention later, it is why the commutative property in matrix multiplication does not work (i.e., $AB \neq BA$).

## Guess the Dimension of the Outcome Matrix

In step 1, we verified if the matrix multiplication is possible by checking whether the number of columns in the first matrix equals the number of rows in the second matrix. In easier terms, you were checking $n$ in $A_{m \times n} B_{n \times l}$, the numbers that are inside. In this step, we are going to predict the dimension of the outcome matrix. The outcome matrix must have the number of rows in the first matrix and the number of columns in the second matrix. Let's say you are given $A_{m \times n} B_{n \times l}$ again. We know the outcome matrix $C$ must be $C_{m \times l}$ because $m$ is the number of rows in matrix $A$, and $n$ is the number of columns in $B$.

$$ AB = 
\begin{bmatrix} 1&3&8 \\
                -7&2&4 \end{bmatrix} 
\begin{bmatrix} 1&2&-3 \\
                -5&0&-2 \\
                4&9&7 \end{bmatrix} =
\begin{bmatrix} \square&\square&\square \\
                \square&\square&\square \end{bmatrix} $$

In this example. matrix $A$ has 2 rows and 3 columns, and matrix $B$ has 3 rows and 3 columns. The outcome matrix of this multiplication must have 2 rows and 3 columns because $A$ has 2 rows and $B$ has 3 columns. Now, we are going to have a deeper look at how to fill in those $\square$ in the next section.

## Dot Products & Fill In

In this final step, as the subtitle name explains, we are going to fill the outcome matrix with the result of dot products. Let's say we want to fill the first row first column entry. We choose 