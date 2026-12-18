# grover-search-qiskit

Grover's search algorithm in Qiskit, compared with classical linear search: small circuits you can run on a simulator, and a write-up of how and why the quantum search needs only about √N queries.

## What's here

| File | What it is |
|---|---|
| `grover_qiskit.py` | Grover on two qubits for the marked state `11`: one oracle and one diffusion step, measured 1,024 times. |
| `grover_qiskit_detailed.py` | Two qubits with any target (`00`, `01`, `10` or `11`) and the optimal number of iterations, ⌊π/4·√N⌋. |
| `grover_qiskit_v2.py` | Any number of qubits: a phase-flip oracle and a diffusion operator built from multi-controlled X gates. |
| `simple_quantum_circuit.py` | Hadamards on every qubit, then a CNOT, measured 512 times: a first circuit to check the setup. |
| `circuit_hz_draw.py` | Draws a one-qubit H then Z circuit. It saves to `class/quantum/circuit_hz.png`; make that folder or change the path, otherwise it prints the circuit as text. |
| `linear_search.py` | The classical baseline: linear search over a list for a number you type. |
| `classical_vs_quantum_search_assignment.ipynb` | Notebook comparing the two searches, with its markdown export alongside. |
| `grover_algorithm_steps.txt` | Grover's algorithm step by step: superposition, oracle, diffusion, and how many iterations to run. |

## Run it

Python 3.10 or later.

```sh
pip install qiskit qiskit-aer matplotlib
python grover_qiskit_detailed.py
python linear_search.py
```

Without `qiskit-aer` the scripts print the circuit diagram instead of measurement counts.
