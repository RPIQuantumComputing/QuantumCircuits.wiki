Prior to this wiki page, we expanded upon the definition of classical computing, eventually applying norms seen in classical computing to better understand what quantum information is. 

#Review:
The entries in quantum state vectors are complex numbers. The sum of all the vector's elements squared is equal to one. Because of this property unique to quantum information, quantum states are often represented as different vectors on what we call a quantum bloch sphere. This sphere allows us to visualize various quantum states, helping us predict what would happen if we were to rotate a quantum vector state about a particular axis through any various operation. 

<a align = "center">
<figure text-align:center>

<img width = "460" height = "300" text-align:center src="https://github.com/RPIQuantumComputing/QuantumCircuits/assets/129686909/8145106c-154e-4566-9f76-ff2aded6d090">

<figcaption text-align:center>
<em>Pictured above are quantum states within a bloch sphere representation. These representations will be expanded upon later.</em>
</figcaption>
</figure>
</a>







Measuring Quantum States: 
When a quantum state is measured, a classical state is obtained. Therefore, the measurement of quantum states acts as an "interpreter" of quantum information: it gives a classical state for the purpose of understanding. If and when a quantum state is measured, every classical state in the system has a probability equal to the absolute value squared of the corresponding element in the quantum state vector. The aforementioned property is known as the Born rule of quantum mechanics.  

Unitary Operations: Explicitly Differentiating between Quantum Information and Classical Information: 
By this point, it is known that the measurement of a quantum state will depend upon the square of the absolute value of its corresponding vector entity. If discerning the probabilities for different classical states is this simple, it is not unreasonable to initially ask why these probabilities cannot be stored in a probability vector, similar to what is done in classical computing. To further differentiate between quantum information and classical information, we must delve into the world of allowable operations for quantum states. This time, rather than representing operations by stochastic matrices, like how it is done in the classical world, we will represent such operations by unitary matrices. 
Pictured below are two unitary operations. 

<p align="center">
<img width = "200" height = "130" src="https://github.com/RPIQuantumComputing/QuantumCircuits/assets/129686909/9dc1b7f1-d2c8-4ef1-87be-0f024316882a">
</p>

<p align="center">
<img width = "200" height = "130" src="https://github.com/RPIQuantumComputing/QuantumCircuits/assets/129686909/f8c1f464-8550-4ac2-a0b6-32cc54831674">
</p>


There are various types of operations that can be done on qubits: pauli operations, hadamard operations, and phase operations, 
Some square matrix, U, is unitary if the equations mentioned below are satisfied:


<p align="center">
<img width = "200" height = "130" src="https://github.com/RPIQuantumComputing/QuantumCircuits/assets/129686909/520fc4a1-cf50-4e9d-8d08-0457b11c3d0a">
</p>
 
To the right of the equals sign lies the symbol representing the identity matrix. The U with a small symbol next to it represents the conjugate transpose of U: this is the resulting matrix after each entry is transposed to its respective conjugate transpose. 