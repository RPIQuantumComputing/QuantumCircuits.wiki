# How to Find Eigenvalues and Eigenvectors?

Before beginning to see how to find eigenvalues and eigenvectors of a matrix, let's see what they actually are. First, eigenvalues are a set of scalars that can satisfy $A \textbf{v} = \lambda \textbf{v}$. Let's take a loot at this equation. On the left-hand side, we are multiplying vector $\textbf{v}$ with matrix $A$. As it was mentioned in the last section, multiplying a matrix with a vector is a linear transformation of the vector. On the right-hand side, we are multiplying a scalar $\lambda$ with the vector $\textbf{v}$. Multiplying a scalar is also a linear transformation; however, it does not change the 'direction' of the vector, rather it changes the magnitude of the vector, as its name describes. So, the goal of finding scalar $\lambda$ is that, $\lambda$ must satisfy the linear transformation of vector $\textbf{v}$. Eigenvectors are the set of vectors that gives a scaled multiple of itself after a given linear operator. As long as the eigenvalues are nonzero, there would be associating eigenvectors. In this document, we are going to see how to find eigenvalues and eigenvectors.

## Eigenvalues

First, let's derive an equation called characteristic equation. From the matrix equation given above, we can derive a characteristic equation by following these steps. We are assuming that $\textbf{v} \neq \textbf{0}$.

$$ \begin{align*} 
A \textbf{v} &= \lambda \textbf{v} \\
A \textbf{v} - \lambda \textbf{v} &= [0] \\
(A - \lambda I) \textbf{v} &= [0] \\
A - \lambda I &= [0] \\
\det(A - \lambda I) &= \det([0]) \\
\det(A - \lambda I) &= 0 
\end{align*} $$

Now, we see that characteristic equation is in terms of determiant of $A - \lambda I$. If we find a determinant of $A - \lambda I$, there would be a polynomial equation of $\lambda$. If we solve that equation, we obtain the eigenvalues of matrix $A$.

## Eigenvectors


## Useful Properties
