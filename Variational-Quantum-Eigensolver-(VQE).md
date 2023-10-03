## Description
 The Variational Quantum Eigensolver, usually  abbreviated as VQE, is a hybrid algorithm which uses both quantum and classical computing to, in the general case, minimize some objective function which can be expressed as a quantum observable. An observable here just refers to some physical property of the system. Most commonly, this observable is the Hamiltonian; an operator which provides the total energy of some system. For the sake of this introduction, we will be assuming calculation of the ground state. But before going any further, let us explore the three main components in a VQE.

#Cost Function


#Classical Optimizer

#Ansatz 




So then how does the algorithm function? The algorithm does this by starting with an initial guess of the ground state, referred to as the ansatz. This ansatz is expressed a parameterized quantum circuit. Given this initial guess, the quantum processor then goes on to calculate the expected value of the system.  Once the expected value is found, a classical optimizer is used to alter the parameters of the circuit, to inch the ansatz closer to actual ground state.


## Uses


## Implementation

## Appendix

