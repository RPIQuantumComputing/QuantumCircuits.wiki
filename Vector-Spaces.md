## What is a Vector Space?

 A vector space is a set $V$ along with an addition on $V$ and a scalar multiplication on V such that the following properties are true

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

In the context of a vector space, addition and scalar multiplication can be defined like so... 

> _**Addition:**_ addition on a set $V$ is a function that assigns an element $u+v \in V$ to each pair of elements $u, v\in V$. 
>
> _**Scalar Multiplication:**_ scalar multiplication on a set $V$ is a function that assigns an element $\lambda v\in V$ to each $\lambda \in F$ and each $v \in V$.

Scalar multiplication is defined by $F$, so when describing vector spaces it is common practice to describe the vector space $V$ by saying $V$ is a vector space over $F$, rather than simply saying $V$ is a vector space. The two main kinds of vector spaces, are the real vector space and the complex vector space and they can appropriately be defined as such...

> _**Real Vector Space:**_ a vector space over $R$.
>
> _**Complex Vector Space:**_ a vector space over $C$.

## Vector Space Notation
vector space notated as $F^S$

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

additive inverse of a vector space

> Let $v, w \in V$. Then
> * $-v$ denotes the additive inverse of $v$
> * $w-v$ is defined to be $w + (-v)$