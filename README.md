# AI Consultants Retreat 2026 - Introduction to Quantum Computing 
An introduction to quantum computing for AI scientists.

The notebook contains:
- A basic introduction to quantum mechanics and linear algebra operations on qubits.
- An introduction to single- and two qubit gates with pennylane circuits.
- A circuit that adds bits on a quantum computer.
- An explanation of Grover search.
- An introdution to quantum machine learning with a simple classifier.

The main source of this notebook are the documentation and tutorials of [Pennylane](https://pennylane.ai/), the quantum computing library of Xanadu (A Canadian quantum computing startup).

# Setup
You need to setup a proper python interpreter for the jupyter notebook in VSCode, PyCharm, etc. Here I give you an example with condaforge:
```
conda create -n penny python=3.12
```
or
```
mamba create -n penny python=3.12
```
To activate the environment run:
```
conda activate penny
```
We actually only need the following five python libraries that can be installed with pip. As long as these are available the notebook should work.
```
pip install pennylane matplotlib ipykernel scikit-learn tqdm
```
