Quantum Phase Estimation is a fundamental algorithm in quantum computing The algorithm first introduced by Alexei Kitaev in 1995 that is mainly used in the estimation of the phase of an eigenstate of a unitary operator, the phase is a complex number that basically represents the relative magnitude and the rotation angle of the quantum state in a high dimensional plane. The phase of a quantum state is extremely important in quantum mechanics, since it can encode valuable information that can be exploited in quantum computing and quantum algorithms, some examples of this include other famous quantum algorithms Shor's algorithm and Groover's algorithm that uses the phase of a quantum state in their calculations.

The Quantum Phase Estimation consists of 5 main steps:
The first step is the Initialization: where we prepare two quantum registers: The first register, called the "target register," contains n qubits initialized in the state |ψ⟩. The second register, called the "ancilla register," contains m qubits initialized in the state |0⟩.

The second step is the Hadamard Transform: where we apply the Hadamard transform (H) to each qubit in the ancilla register, creating a superposition of all possible computational basis states.

The third step is the Controlled Unitary Operations: where we apply a series of controlled unitary operations to the joint state of the target and ancilla registers. In each step, the control qubit is taken from the ancilla register, and the target qubits are controlled by the corresponding power of the unitary operator U. The controlled operations effectively encode the phase information into the ancilla register.

The fourth step is the Inverse Quantum Fourier Transform (QFT): where we apply the inverse quantum Fourier transform to the ancilla register. This step maps the phase information encoded in the ancilla register to the computational basis states.

The fifth and final step is the Measurement: where we measure the ancilla register, this is also the measurement outcome corresponds to an estimation of the phase and the result we want to achieve from the quantum phase estimation process.