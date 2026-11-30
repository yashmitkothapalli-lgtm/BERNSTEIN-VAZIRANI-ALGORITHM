# Bernstein–Vazirani Algorithm

### Quantum Computing – Practical Demonstration

An implementation of the **Bernstein–Vazirani Quantum Algorithm** using Python and Qiskit to identify a hidden binary string with a single quantum oracle query.

## Project Overview

The Bernstein–Vazirani algorithm demonstrates how quantum computing can solve a specific computational problem more efficiently than a deterministic classical approach in terms of oracle queries.

This project implements the algorithm using Qiskit and demonstrates its execution using a local quantum simulator or an IBM Quantum processor.

## Objectives

- Understand the Bernstein–Vazirani problem.
- Implement the algorithm using Python and Qiskit.
- Construct and visualize a quantum circuit.
- Execute the circuit using a quantum simulator or real quantum hardware.
- Compare classical and quantum query complexity.

## Mathematical Formulation

Let the hidden binary string be:

\[
s = s_0s_1\ldots s_{n-1}
\]

The oracle implements the function:

\[
f_s(x)=s\cdot x \pmod 2
\]

The objective is to identify the hidden string \(s\) using the oracle.

The Bernstein–Vazirani algorithm uses quantum superposition, Hadamard gates, and phase kickback to recover the hidden string with a single oracle query.

## Technologies Used

- Python
- Qiskit
- Qiskit Aer
- Qiskit IBM Runtime
- Matplotlib
- Google Colab

## Algorithm Implementation

The project follows these steps:

1. Initialize the input qubits to \(|0\rangle\) and the ancilla qubit to \(|1\rangle\).
2. Apply Hadamard gates to all qubits.
3. Construct the quantum oracle using CNOT gates.
4. Apply Hadamard gates again to the input qubits.
5. Measure the input register.
6. Analyze the measurement results to recover the hidden binary string.

## Example

The hidden binary string used in this implementation is:

```python
secret_string = "1011"
```

The algorithm attempts to recover this string using one oracle query.

## Execution Results

The notebook uses 1024 measurement shots.

**Observed simulator output:**

```text
Selected backend: Local AerSimulator

Measurement counts: {'1011': 1024}

Expected hidden string: 1011
Most frequently measured string: 1011

SUCCESS: The hidden string was recovered.
```

The simulator successfully recovered the hidden binary string in all 1024 measurements.

The notebook also generates a bar graph to visualize the measurement results.

## Classical vs Quantum Comparison

| Feature | Classical | Quantum |
|---|---|---|
| Oracle queries | n | 1 |
| Four-bit example | 4 queries | 1 query |
| Main technique | Classical evaluation | Superposition and interference |
| Execution | Classical computer | Quantum processor or simulator |

The quantum algorithm demonstrates an advantage in oracle query complexity for this problem.

## How to Run

### Option 1: Google Colab

1. Open Google Colab.
2. Upload `BERNSTEIN_VAZIRANI_ALGORITHM.ipynb`.
3. Run the notebook cells sequentially.
4. Enter an IBM Quantum API key if you want to attempt real hardware execution.
5. Press Enter without entering a key to use the local AerSimulator.

### Option 2: Local Environment

Install the required packages:

```bash
pip install qiskit qiskit-aer qiskit-ibm-runtime matplotlib pylatexenc
```

Open the notebook using Jupyter Notebook or JupyterLab and execute the cells sequentially.

## Real Quantum Hardware

The notebook also supports execution on an IBM Quantum processor through Qiskit Runtime.

Real hardware execution requires:
- An IBM Quantum account.
- A valid API key.
- Access to an operational quantum processor with sufficient qubits.

Real quantum hardware may produce different measurement results because of gate errors, noise, and measurement imperfections.

## Conclusion

This project demonstrates how the Bernstein–Vazirani algorithm uses quantum computing principles to identify a hidden binary string with a single oracle query.

It provides a practical introduction to quantum circuits, quantum superposition, phase kickback, and quantum algorithm implementation using Qiskit.

## References

- [IBM Quantum Platform](https://quantum.ibm.com/)
- [Qiskit Documentation](https://docs.quantum.ibm.com/)
- Bernstein, E., and Vazirani, U. (1997), *Quantum Complexity Theory*.

---

**Institution:** IIIT Kottayam