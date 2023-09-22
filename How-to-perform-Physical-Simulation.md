## Quantum Computing + Physical Simulation

### "Nature isn't classical, dammit, and, if you want to make a simulation of nature, you'd better make it quantum mechanical, and, by golly, it's a wonderful problem, because it doesn't look so easy." - Richard Feynman

Quantum Computing has an obvious application-simulating quantum mechanics, but the implementation of such simulations is not as obvious. And, in general, the problem of general quantum mechanics simulations, as alluted to above by Feynman, isn't easy.

First, I have to introduce an illusive concept in physics: _**The Hamiltonian**_! You know how your high school physics teacher told you that energy is such a useful concept that it is used all throughout physics. Well, I am here to tell you-they were not lying. In fact, you can throw out almost everything you know about forces beyond knowing how to integrate individual ones across an area and get pretty far in physics.

Let us consider a hard problem to solve in classical mechanics that, when examined in a cursory fashion, looks too easy: 

![800px-Double-Pendulum svg](https://github.com/dylansheils/QuantumCircuits/assets/70299835/b8e8d82e-63a1-46e5-b9f5-5f840e6e209a)

Let us compute the energy of this system. What force is acting on the system: Gravity! What is the energy of gravity? $U_{g} = mgh$, where $m$ is the object's mass, g is the acceleration of gravity (9.81 m/s^2), and $h$ is one's height from the ground. 

Now, we know the length of each line segment, the mass of the ball, and a natural parameter for describing the system would be the angle relative to the pivot for the first mass and then the angle from the x-axis defined at the current position of the other ball for the second mass. 

$$x_{1} = l_{1}\sin{(\theta_{1})}$$
$$y_{1} = -l_{1}\cos{(\theta_{1})}$$
$$x_{2} = l_{1}\sin{(\theta_{1})} + l_{2}\sin{(\theta_{2})}$$
$$y_{2} = -l_{1}\cos{(\theta_{1})} - l_{2}\cos{(\theta_{2})}$$

Above, I simply expressed the positions in terms of these "generalized" variables, called generalized as I can define any weird coordinate system for which they would range. Now, there is also something called kinetic energy, the energy associated with the current movement of the masses. Its energy equation is $U_{KE} = \frac{mv^{2}}{2}$. So, we need to also find the $v$s, which definitionally are the derivatives of our positional coordinates.

$$x_{1}' = l_{1}\cos{(\theta_{1})}$$
$$y_{1}' = l_{1}\theta_{1}'\sin{(\theta_{1})}$$
$$x_{2}' = l_{1}\cos{(\theta_{1})} + l_{2}\cos{(\theta_{2})}$$
$$y_{2}' = l_{1}\theta_{1}'\sin{(\theta_{1})} + l_{2}\theta_{2}'\sin{(\theta_{2})}$$
