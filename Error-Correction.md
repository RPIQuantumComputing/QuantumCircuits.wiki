The qubits used in quantum computers are not deterministic. They are prone to errors. If the encoded case of a qubit is a 0, then an error in measurement would be measuring a 1. Over time, better qubits have been developed that are less prone to errors, but we will never be able to remove these imperfections entirely. A theoretically perfect qubit is referred to as a logical qubit, while the practical qubits being used in quantum computers are referred to as physical qubits.

It is obviously bad to have errors in our calculations, so we seek to model logical qubits using many physical qubits. One way to account for noise is to measure qubits multiple times. If the probability of a qubit error is 1%, then it would be extremely unlikely to observe 3 or 4 erroneous outcomes in a row. We will define a variable _**p**_ as the probability of an error occurring. This can vary between qubits. We then define _**P<sub>a</sub>**_ as the maximum probability of error that is acceptable. A high **P<sub>a</sub>** indicates that it is less important that the calculation is correct, while a low **P<sub>a</sub>** indicates that it is more important that the calculation is correct. If **p < Pa**, then we can accept our answer at face-value, but if **p > Pa**, we must make more measurements until **p < P<sub>a</sub>**.

As **p** increases, it becomes more difficult to distinguish the true value of qubits. At **p** = 0.5, the measured output is determined entirely by noise, with no trace of the encoded case.

Errors in qubits do not only occur during measurement. They also occur while they are idle. Since qubits interact with each other and their environment, it is possible for idle qubits to be affected by these factors. The longer qubits are left idle for, the more pronounced the effects of these factors becomes. The solution to this problem is to periodically measure idle qubits so that no qubit is left idle for too long. However, this would collapse any superpositions in our qubits. Instead, we make a circuit to detect errors.

If we know that two qubits are paired, then they should be either |00> or |11>. We can perform a CX gate on each qubit to a third qubit. The result is that our third qubit is 0 if the input qubits are 00 or 11, and 1 if they are 01 or 10. If this circuit outputs a 1, that indicates that something is wrong. It does this all without collapsing the states of our qubits.

Armed with this information, we can create a circuit to implement repetition code. The following diagram is a circuit that uses 3 physical qubits to model 1 logical qubit.

![quanatm carcat](https://github.com/dylansheils/QuantumCircuits/assets/95392071/23b7e693-6685-4ab4-a923-284ead4c31d7)

_image from Qiskit_

In the diagram above, the qubits labeled code_qubit 0 - 2 are the qubits encoding our logical qubit. Ideally, they will all be identical. The link qubits calculate whether or not our code qubits are all the same or not. The first link qubit compares code qubits 0 and 1. The second compares code qubits 1 and 2. This circuit will output a string of 5 bits, such as: ‘000 00’. The first 3 bits are the final measurements of the code qubits. The last two are called the syndrome measurement. The syndrome measurement can be repeated multiple times. A possible output of this circuit with 3 syndrome measurements would look like this: ‘000 00 00 00’. This circuit can also use more than 3 code qubits to model a logical qubit. Such a circuit could produce an output like this: ‘0000 000’. Here, 4 code qubits are used. The syndrome measurement contains 3 qubits of 2 because there is another qubit to compare.

This output is great, but we would rather transform it into a more useful form. This transformation looks like this: an output of ’000 00 00’ would transform into ‘0 0 00 00 00’ and an output of ‘111 00 00’ would transform into ‘1 1 00 00 00.’ The ‘0 0’ and ‘1 1’ in this form represent the logical representation. Any singular code qubit could be used for these digits. The following digits are the syndrome measurements, except there has been a small adjustment. The syndrome bits now display the change between syndrome rounds. The extra syndrome round is a special measurement. It is determined by the final readout measurement of all of the code qubits. It is also displayed as a change between rounds.

Using these syndrome measurements, we can determine how likely a string of bits is to change into another string of bits. By running these tests multiple times we can determine what the original string most likely was.

***
