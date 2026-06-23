# Qiskit-qudit-state-preparation
Preparing a random multi qudit state in a Qiskit circuit

This repository contains the implementation for Erdos Quantum Computing Boot Camp Mini-Project #10: Mixed Quantum State Preparation.


While traditional quantum computing relies on qubits ($d=2$), this project explores qudits—higher-dimensional quantum systems ($d > 2$). Working with qudits allows for increased information density and can simplify certain quantum logic structures. 

Traditional quantum computing primarily relies on qubits. However, it is of interest to be able to embed qudit states into qubits. One use case of this is the simulation of d>2 dimension systems, such as spin 1 particles (d=3).

The primary goal of this project is to develop a quantum circuit in Qiskit that can prepare random multi-qudit states, specifically mixed quantum state preparation.

This project initializes a random multi qudit state, and then embeds it into qubits by using a larger hilbert space for the embedding.
Then, the state is prepared and a transpiled circuit is outputted.

Exmaples are given for a 2 qubit state and a 2 qubit, 1 qutrit state.
