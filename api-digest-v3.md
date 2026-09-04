# blueqat: wrong forms and their fixes

Only forms that have been observed to be written wrongly, plus the two version
differences that change the answer without raising anything. Every snippet was
executed on 2.0.4 and 2.1.3.

## Stacking gates

```python
from blueqat import Circuit

circuit[0].h()           # WRONG -> TypeError: 'Circuit' object is not subscriptable
circuit.h(0)             # WRONG -> adds no gate; circuit stays empty, nothing is raised
circuit.h(0).cnot(0, 1)  # WRONG -> AttributeError: '_GateWrapper' has no attribute 'cnot'

Circuit(3).h[0].cz[0, 2]   # RIGHT - targets go in []
Circuit(3).cnot[0, 2]      # RIGHT - a two-qubit gate takes a pair in []
Circuit(3).rx(0.5)[0]      # RIGHT - angle in (), target in []
```

## Import

```python
from blueqat.gates import H   # WRONG -> ModuleNotFoundError: No module named 'blueqat.gates'
from blueqat import Circuit   # RIGHT
```

## Shots

```python
c.m[:].run(shots=100)    # RIGHT
c.run(shots=100)         # on 2.0.4 this returns all zeros, silently
```

## Bit order is reversed between versions, so measure it

```python
probe = next(iter(Circuit(3).x[0].m[:].run(shots=1)))
q0_is_last = (probe == "001")     # 2.1.3 -> "001"   2.0.4 -> "100"
```

## Version

```python
import blueqat
blueqat.__version__
```

2.0.4 backends are `numpy` and `numba`; its default raises `AttributeError` under
scipy >= 1.15, so pass `backend="numpy"`.
2.1.3 backends are `statevector`, `density` and `tensornet`; its default works.
A name from the other version raises `ValueError: Backend <name> doesn't exist.`

## Names that exist

Gates, grouped by how many qubits they take.

```
1 qubit            h x y z s t sdg tdg i sx sxdg
1 qubit + angle    rx ry rz phase r p
3 angles           u
2 qubits           cx cnot cz cy ch swap          2.1.3 also: iswap
2 qubits + angle   cphase cp crx cry crz rxx ryy rzz
3 qubits           ccx toffoli cswap ccz
other              m measure reset                2.1.3 also: barrier
```

Circuit attributes.

```
2.1.3   ancilla append_block block copy count_ops dagger depth exp_pauli expect
        n_qubits oneshot ops probs run shots statevector to_qasm tree
2.0.4   copy dagger make_cache n_qubits oneshot ops run shots statevector
        to_qasm to_unitary
```

Where the operator and VQE names live. The module layout changed between versions.

```
2.1.3   from blueqat.utils import X Y Z I Expr Term qubo_bit from_qubo
                                   Vqe VqeResult QaoaAnsatz AnsatzBase
                                   expect get_measurement_sampler non_sampling_sampler
        blueqat.pauli and blueqat.vqe do not exist

2.0.4   from blueqat.pauli import X Y Z I Expr Term qubo_bit from_qubo
        from blueqat.vqe   import Vqe VqeResult QaoaAnsatz AnsatzBase
                                   expect get_measurement_sampler non_sampling_sampler
        blueqat.utils holds only circuit_to_unitary
```
