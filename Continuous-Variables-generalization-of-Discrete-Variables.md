To start, we can first define what is a continuous variable and what is a discrete variable, as people without a strong physics or programming background may not necessarily understand what they are. Both continuous and discrete variables fall under the branch of numerical variable, or sometimes called quantitative variable. A continuous variable is a variable that is not measurable, something that if counted, will take an unlimited amount of time to fully count, an example would be all numbers within a certain bound, it is uncountable because there are an infinite number of fractions and decimals within that boundary, thus when talking about a continuous variable, we don't count it, we talk about measuring it, trying to approximate it. A discrete variable however, is the exact opposite of a continuous variable, it is something that is measurable, it is something that can counted, they are finite and thus less extreme than their continuous counterparts. In the area of discrete computing, everything can be represented as either on or 1, or off or 0. This makes computing with continuous variables a more challenging endevior-typically adding to algorithmic complexity and computational overhead. However, in the fields of continuous variable quantum computing, it is possible to measure and operate on continuous variables.

One example of the continuous variables generalization within quantum computing would be the famous Grover's algorithm, invented by Lov Grover in 1996. It solved the problem of search. Search generally refers to finding a satisfying data point-be that held within a database or just finding a binary string which solves a specific problem. In simple terms, Grover's algorithm does two simple things: 1) it marks the correct solution with a negative sign and 2) it rotates the space of all solutions around its average. In effect, Grover's uses oscillation from a generalized ever increasing angle to go from an unbiased random guess of all possibilities towards the desired solution.

Now, we need to generalize our previous discussion of quantum computing to continuous variables-by no means a trivial task. Our first introduction is going to be generalizing our uniform superposition. The first task is to generalize our $\ket{b_{1}...b_{n}}$, but we can no longer take the spin up or spin down state as our $b_{1}$ and then generalize with the $n$-qubit the Kroncker product space. Instead, we are going to take one of the following: 1) the number of photons (Fock State), 2) the position measurement (x), or 3) the momentum measurement (p). But, all of these are limit in their reach by the amount of energy we give our system. So, our uniform superposition will be typically a Guassian centered at a position which decays exponentially. 

$$\ket{\psi} = \sum_{x \in \{0,1\}^{N}} \ket{x} \implies \ket{0} = \frac{1}{\sqrt{2\pi \hbar}} \int_{-\infty}^{\infty} dx e^{\frac{-x^{2}}{2\hbar}} \ket{x}$$

In the above case, I played a bit of a trick: the position is a uniform Guassian at the origin, so the photon count expected is zero. The above is actually the Vacuum state, our equivelent for $\ket{0}$.

In general, any superposition will be some function of all possible positions:

$$\ket{\psi} = \int_{-\infty}^{\infty} f(x)\ket{x} dx$$ 

Now that we got a bit of how we define our superpositions and basis states, how do we generalize our Hadamard gates? We take the Fourier transform as our Hadmard equivelent and, if you remember the generalized definition of $n$-qubit Hadamard interface, this will look familiar. 

$$F\ket{x} = \frac{1}{\sqrt{2\pi \hbar}} \int e^{\frac{i}{\hbar} xy} \ket{y} dy$$

For Grover's, we need a generalization of our projection operator, but, for reasons I will leave ambiguous, we cannot apply any projection operator with infinity percision. So, for that reason, we will take a displacement of $\frac{\delta x}{2}$ on either side of $x$. 

$$P_{x_{0}} = \int_{x_{0} - \frac{\Delta x}{2}}^{x_{0} + \frac{\Delta x}{2}} \ket{x}\bra{x} dx$$

Now, the rotation around the mean operator needed for Grover's is $$1 - 2\ket{x}\bra{x} \implies 1 - 2\int_{x_{0} - \frac{\Delta x}{2}}^{x_{0} + \frac{\Delta x}{2}} \ket{x}\bra{x} dx$$.

You might ask: How does one get the phase operator? In this case, we are given $U_{f(x)}$ by the definition of Grover's, so we need not worry about this detail. But, safe to say, one typically uses the continuous variable CNOT entanglement gate and assumes the function $f(x)$ corresponds to some observable acting on the physical bosonic states.

So, the procedure for Grover's is as follows: 1) prepare the vaccume state, 2) apply Grover's Inversion operator with the defined continuous projection operator, 3) apply CNOT to the physical observable defined on bosonic states (these observables are already continuous and somewhat trivialy to convert among bosonic systems), 4) apply the Grover diffusion operator (taking the projected state to be zero), and 5) repeat step 2-5. If one does not know $n$, one can perform binary search and repeat the observation multiple times for each search iteration to gain an understanding of the standard deviation-using that as a metric for convergence.

Deutsch-Jozsa comes pretty free in this situation. One just needs to define now to get to the $\ket{1}$ state. 

$$D(\alpha)\ket{0} = e^{-|\alpha|^{2} / 2} \sum_{n = 0}^{\infty} \frac{\alpha^{n}}{\sqrt{n!}} \ket{n} = \ket{\alpha}$$

(The prior basis is the position basis, but, luckily, the zero position and zero Fock states transform into each other)

Now, one defines the normal circuit: 1) apply a $\alpha = 1$ displacement to the ancillary qubit, 2) apply the Fourier transform operator to every qubit, 3) apply the given $U_{f(x)}$ oracle to the circuit in the manner described for Grover's, and 4) apply the inverse Fourier transform operator to every qubit besides the ancillary and measure. 

One great resoure is StrawberryFields: [link](https://strawberryfields.ai/) to learn more. QuantumCircuits actually supports Continuous Variable quantum computing-also called photonic quantum computing, if one clicks on "Photonic Mode" and selects Xanadu's backend.