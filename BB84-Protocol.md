**Background**: BB84 is a quantum key distribution protocol proposed by Charles Bennett and Gilles Brassard in 1984 that allows two parties to establish a shared encryption key over a potentially insecure communication channel, even in the presence of an eavesdropper. 

The protocol can be implemented with either encoding bits into single photons or encoding bits into photon polarization. The general idea for encoding bits into single photons is to encode every bit of a secret key into the phase of a single photon, and since the polarization state of a single photon can't be measured without destroying the photon, this information stored will be considered as "fragile" and interactions from the eavesdropper with expose them. 

For example, an eavesdropper that wants listen to the communication between Alice and Bob would have to intercept the photons sent between them. In order for the eavesdropper to gain information from the photons, they would have to interact with it which would change the states of the photons. If the eavesdropper want to cover their actions, they would have to re-encode the photon and send it back to Bob. But the eavesdropper will inevitably choose the wrong basis for re-encoding the photon and send a photon with a wrong polarization state, thus revealing themselves to Alice and Bob.

**How the protocol works**: Suppose two people named Alice and Bob wants to share information to each other. Alice generates a random string of n bits that she wants to send to Bob securely and she also randomly chooses a set of basis for each bit. For each bit, Alice encodes it in one of the two bases she chose, creating a sequence of qubits using either the |0⟩ and |1⟩ states or the superposition states |+⟩ = $\frac{1}{\sqrt{2}}(|0⟩ + |1⟩$ and |-⟩ = $\frac{1}{\sqrt{2}}(|0⟩ - |1⟩$. 

Alice then sends these qubits to Bob through the communication channel. Upon receiving the qubits, Bob randomly chooses a basis for each qubit to measure it. After the measurement, Alice and Bob publicly communicate which bases they used for each qubit, but not the values themselves. Alice and Bob discard the bits for which they used different bases and the remaining bits form their shared secret key. To detect eavesdropping, Alice and Bob compare a subset of their key bits (for instance 10% of their key). If the error rate is too high, it indicates the presence of an eavesdropper and they discard the keys and repeat the protocol again.

Image below shows the transmission of an 8-bit key between Alice and Bob.
![image](https://github.com/RPIQuantumComputing/QuantumCircuits/assets/70922527/bb72428c-e3f7-49dc-a913-4e6aec90302f)


A common use-case of the BB84 protocol could be secure communication between two parties over a fiber-optic network. In this scenario, Alice could be a remote server and Bob could be a user's device. They want to establish a secure channel for transmitting sensitive data, such as financial transactions or personal information. 

Alice and Bob would implement the BB84 protocol to exchange a shared secret key. The qubits would be encoded using the properties of photons and the communication would occur over the fiber-optic network. By following the steps of the BB84 protocol, Alice and Bob can establish a secure key even if an eavesdropper (Eve) attempts to intercept the qubits. This shared key can then be used for symmetric encryption of their communication, ensuring confidentiality.




