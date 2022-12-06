**The Quantum Circuit model** captures the 3 major parts of any quantum circuit: the qubit states, gates, and measurements.

- Measurement is the final step of any circuit. It is how we extract information about the state of our qubits in the actual circuit. Without measurements, we would never know what state our qubits were in and we would not get the results of our computations.

- After the measurement, the state of the qubit changes to the state that it was measured in. Therefore, if the result of the measurement was |1>, the qubit will be in state |1> after the measurement. Measurement can change the state of the qubit. This change is also known as collapse.

- We can visualize this collapse by thinking about the wave representation of qubit states. If the qubit is in a superposition state before measurement, its wave will collapse to the wave representing the |0> state or the |1> state after measurement.

![Circuit](https://github.com/dylansheils/QuantumCircuits/blob/0cf310a1e2e65f27bca1c98a5669b3fe51b45cc9/source/Measurement.png)

When we make measurements on a circuit, we get one of two answers, either  |0> or |1>. Some circuits have a definite answer to this question. For other circuits there isn’t a definite answer to this question. When dealing with qubits in superposition, the measurement we get is a random result. Sometimes we will get |0>, and sometimes we will get |1>. 

**How to find state of qubit with superposition**

- We can run the circuit and measure the state of the qubit many, many times. Repeated measurements on an identically prepared qubit increase our knowledge about the qubit by revealing the statistical distribution it emerges from.   

- Although we cannot always predict what the exact result of an individual measurement will be, we can always predict the probability of different possible results of a measurement, however doing so is not always computationally efficient.

**Measuring with Different Bases**

In the Z basis, these two possible answers are |0> and |1>. In the X basis, the two possible answers are |+> and |->. In other bases, the two answers would be two other states. Luckily, as all vectors in space can be expressed with a complete spanning basis, no one particular basis is superior to the others. Physicists choose the Z basis for historic reasons, mainly because projections along the Z-axis in spherical coordinates are especially convenient.

The randomness of a quantum measurement is determined partially by both the state being measured, and the basis that the measurement is performed in.

**Math of Quantum Measurements**

**Born rule**: The probability of measuring a qubit in the |0> state is given by the square of the contribution of |0> to that qubit’s normalized state vector. Similarly, the probability of measuring a qubit in the |1> state is given by the square of the contribution of |1> to that qubit’s normalized state vector.

**Interesting Fact**: Physicists do not fully know if the Born rule works. However, it correctly predicts the measurement probabilities of every quantum experiment ever done and is the most consistent assumption to our expectations from physics.

The Born rule is used to get the probability from the state coefficient, called the amplitude. The probabilities of the state being measured as |0> or |1> must add up to 1. Therefore, the squares of the contributions of |0> and |1> to the quantum state must add up to 1, which is exactly what we ensure by normalizing the state.
