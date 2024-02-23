**BB84** is a quantum key distribution protocol proposed by Charles Bennett and Gilles Brassard in 1984 that allows two parties to establish a shared encryption key over a potentially insecure communication channel, even in the presence of an eavesdropper.

**Protocol**:
Suppose two people named Alice and Bob wants to share information to each other. Alice generates a random string of n bits that she wants to send to Bob securely. She also randomly chooses a set of bases (e.g., either the rectilinear basis, denoted by + and x, or the diagonal basis denoted by o and ⊗) for each bit. For each bit, Alice encodes it in one of the two bases she chose, creating a sequence of qubits (quantum bits) using either the |0⟩ and |1⟩ states or the superposition states |+⟩ = $\frac{1}{\sqrt{2}}(|0⟩ + |1⟩$ and |-⟩ = $\frac{1}{\sqrt{2}}(|0⟩ - |1⟩$. Alice sends these qubits to Bob through the communication channel. Upon receiving the qubits, Bob randomly chooses a basis for each qubit to measure it. After the measurement, Alice and Bob publicly communicate which bases they used for each qubit, but not the values themselves. Alice and Bob discard the bits for which they used different bases. The remaining bits form their shared secret key. To detect eavesdropping, Alice and Bob compare a subset of their key bits. If the error rate is too high, it indicates the presence of an eavesdropper and they abort the protocol.

A common use-case of the BB84 protocol could be secure communication between two parties over a fiber-optic network. In this scenario, Alice could be a remote server and Bob could be a user's device. They want to establish a secure channel for transmitting sensitive data, such as financial transactions or personal information. 

Alice and Bob would implement the BB84 protocol to exchange a shared secret key. The qubits would be encoded using the properties of photons (e.g., polarization), and the communication would occur over the fiber-optic network. By following the steps of the BB84 protocol, Alice and Bob can establish a secure key even if an eavesdropper (Eve) attempts to intercept the qubits. This shared key can then be used for symmetric encryption of their communication, ensuring confidentiality.




