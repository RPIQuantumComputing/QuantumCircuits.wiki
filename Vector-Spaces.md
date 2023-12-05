## What is a Vector Space?

A vector space is a set $V$ along with an addition on $V$ and a scalar multiplication on V such that five properties are satisfied. These five properties are as follows, where the term $F$ refers to a given field, which for our purposes will either refer to the set of real numbers $R$ or the set of complex numbers $C$. 

> **_commutativity_**
>
> $$
> u+v=v+u \qquad \forall u,v \in V
> $$
>
> _**associativity**_
>
> $$
> (u+v)+w = u+(v+w) \land (ab)v=a(bv) \qquad \forall u,v,w \in V \land \forall a,b \in F
> $$
>
> _**additive identity**_
>
> $$
> \exists 0 \in V :v+0=v \qquad \forall v \in V
> $$
>
> _**additive inverse**_
>
> $$
> \forall v \in V \qquad \exists w \in V : v+w = 0
> $$
>
> _**multiplicative identity**_
>
> $$
> 1v = v \qquad \forall v \in V
> $$
>
> _**distributive properties**_
>
> $$
> a(u+v) = au + av \land (a+b)v = av + bv \qquad \forall a,b \in F \land \forall u,v \in V
> $$

&nbsp;

In the context of a vector space, addition and scalar multiplication can be defined like so... 

> _**Addition:**_ addition on a set $V$ is a function that assigns an element $u+v \in V$ to each pair of elements $u, v\in V$. 
>
> _**Scalar Multiplication:**_ scalar multiplication on a set $V$ is a function that assigns an element $\lambda v\in V$ to each $\lambda \in F$ and each $v \in V$.

&nbsp;

Scalar multiplication is defined by $F$, so when describing vector spaces it is common practice to describe the vector space $V$ by saying $V$ is a vector space over $F$, rather than simply saying $V$ is a vector space. The two main kinds of vector spaces, are the real vector space and the complex vector space and they can appropriately be defined as such...

> _**Real Vector Space:**_ a vector space over $R$.
>
> _**Complex Vector Space:**_ a vector space over $C$.

## Vector Space Notation
### $F^n$ Notation

$F^n$ is the most common example of a vector space, of field $F$ and dimensionality $n$. It can be represented as an $nxn$ matrix, and can be described more precisely with the following definition.  

> $F^n$ is the set of all lists of length $n$ of elements of $F$:
>
> $$
> F^n = \\{(x_1,...,x_n) : x_j \in F \\; | \\; j = 1,...,n\\}
> $$
>
> For $(x_1,...,x_n) \in F^n$ and $j \in {1,...,n}$, we say that $x_j$ is the %j^{th}$ coordinate of $(x_1,...,x_n)$.

### $F^S$ Notation

$F^S$ is another example of a vector space, which can be described using the following definition. 

> * If $S$ is a set, then $F^S$ denotes the set of function form $S$ to $F$
>
> * For $f,g \in F^S$, the sum $f+g \in F^S$ is the function defined by
>
> $$
> (f+g)(x)=f(x)+g(x) \qquad  \forall x \in S
> $$
>
> * For $\lambda \in F$ and $f \in F^S$, the product $\lambda f \in F^S$ is he function defined by
>
> $$
> (\lambda f)(x) = \lambda f(x) \qquad \forall x\in S
> $$

### Additive Inverse Notation

> Let $v, w \in V$. Then
> * $-v$ denotes the additive inverse of $v$
> * $w-v$ is defined to be $w + (-v)$

## Vector Subspaces

A subset $U$ of $V$ is referred to as a subspace of $V$ if $U$ is also a vector space (using the same addition and scalar multiplication as on $V$) In more precise terms a subset $U$ of $V$ is a subspace of $V$ if and only if $U$ satisfies the following three conditions:

> _**additive identity:**_
>
> $$
> 0 \in U
> $$
>
> _**closed under addition:**_
>
> $$
> u,w \in U \implies u+w \in U
> $$
>
> _**closed under scalar multiplication:**_
>
> $$
> a \in F \land u \in U \implies au \in U
> $$
>

## Sums of Vector Subspaces

Given that vector subspaces are subsets of a vector space which themselves are vector spaces, to understand the definition how a sum of vector spaces is defined, it is important to understandhow the sum of subsets is defined.

> Suppose $U_1,...,U_m$ are subsets of $V$. The sum of $U_1,...,U_m$, denoted $U_1+ \cdots +U_m$, is the set of all possible sums of elements of $U_1,...,U_m$. To be more precise,
>
> $$
> U_1 + \cdots + U_m = \\{u_1 + \cdots + u_m : u_1 \in U_1,...,u_m \in U_m \\}.
> $$
>

Of some important note is that the sum of subspaces $U_1,...,U_m$ of $V$ represents the smallest subspace of $V$ containing $U_1,...,U_m$. 

When it comes to the sums of subspaces there is a special type of sum known as the direct sum. The direct sum of subspaces can be defined like so...

> Suppose $U_1,...,U_m$ are subspaces of $V$.
>
> - The sum $U_1 + \cdots + U_m$ is called a direct sum if each element of  $U_1 + \cdots + U_m$ can be written in only one wway as a sum $u_1 + \cdots + u_m$, where $u_j$ is in $U_j$.
>
> - If $U_1 + \cdots + U_m$ is a direct sum, then $U_1 \oplus U_m$ denotes $U_1 + \cdots + U_m$, with the $\oplus$ notation serving as an indication that this is a direct sum.

By definition, supposing $U1, ..., U_m$ are subspaces of V, then $U_1 + \cdots + U_m$ will be a direct sum if and only if the only way to write $0$ as a sum, $u_1+...+u_m$ where each $u_j$ is in the subpsace $U_j$, is by taking each $u_j$ equal to $0$. Additionally, supposing $U$ and $W$ are subspaces of $V$, then $U+W$ is a direct sum if and only if the intersection of $U$ and $W$, $U \cap W$, must be $\\{0\\}$.







