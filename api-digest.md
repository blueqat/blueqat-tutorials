# blueqat API digest

Every snippet below was executed on both versions.

## 1. Gates are stacked with `[]`, never with `()`

The most common failure. Calling a gate like a function returns a helper object and
**adds nothing to the circuit**, so the run silently returns the initial state.

```python
from blueqat import Circuit

# WRONG - no gate is added, and chaining then raises AttributeError
c = Circuit(2)
c.h(0)                  # -> <_GateWrapper object>, c is still empty
c.h(0).cnot(0, 1)       # -> AttributeError: '_GateWrapper' has no attribute 'cnot'

# WRONG - Circuit is not subscriptable
Circuit(2)[0].h()       # -> TypeError: 'Circuit' object is not subscriptable

# RIGHT - target qubits go in square brackets
c = Circuit(3).h[0].cz[0, 2]
len(c.ops)              # -> 2
```

Angles go in parentheses, targets in brackets:

```python
Circuit(2).rx(0.5)[0].cphase(0.5)[0, 1]
```

A target may be an int, a tuple, a slice, or `:` for every qubit:

```python
Circuit(4).x[1]      Circuit(4).x[1, 3]      Circuit(4).x[1:3]      Circuit(4).x[:]
```

## 2. Gate names

| kind | names |
|---|---|
| 1 qubit | `h x y z s t sdg tdg i` |
| 1 qubit, angle | `rx ry rz phase r`, and `u(a, b, c)[q]` (exactly three angles) |
| 2 qubit | `cx` (alias `cnot`), `cz`, `swap` |
| 2 qubit, angle | `cphase crx cry crz rxx ryy rzz` |
| 3 qubit | `ccx` (alias `toffoli`), `cswap` |
| other | `m` (measure), `reset` |

2.1.3 only: `exp_pauli({0: "X", 2: "Z"}, theta)` appends `exp(-i * theta * P)` for one
Pauli product, exactly (`P**2 == I`).

## 3. Running

On 2.0.4 every call below also needs `backend="numpy"` — see section 5.

```python
c.run()                     # state vector (torch.Tensor on 2.1.3, numpy array on 2.0.4)
c.m[:].run(shots=100)       # Counter of bitstrings
c.run(hamiltonian=h)        # expectation value

import numpy as np
amps  = np.asarray(c.run(), dtype=complex)   # same call on both versions
probs = np.abs(amps) ** 2                    # index = basis state, see bit order below
```

**On 2.0.4, `run(shots=N)` without `.m[:]` returns all zeros with no warning.**
Always append `.m[:]` (or `.m[q]`) before asking for shots; harmless on 2.1.3.

```python
Circuit(3).x[0].run(shots=2, backend="numpy")        # 2.0.4 -> Counter({'000': 2})  WRONG
Circuit(3).x[0].m[:].run(shots=2, backend="numpy")   # 2.0.4 -> Counter({'100': 2})  right
```

## 4. Bit order differs by version — measure it, do not assume

```python
Circuit(3).x[0].m[:].run(shots=1)
# 2.1.3 -> Counter({'001': 1})   qubit 0 is the RIGHTMOST character
# 2.0.4 -> Counter({'100': 1})   qubit 0 is the LEFTMOST character
```

Decide at runtime rather than hard-coding either convention:

```python
probe = next(iter(Circuit(3).x[0].m[:].run(shots=1)))
q0_is_last = (probe == "001")

def bit_of(key, q):
    return int(key[::-1][q]) if q0_is_last else int(key[q])
```

2.1.3 also accepts `bit_order="q0_first"` or `"q0_last"` on `run()` / `shots()`.

## 5. Version differences

| | 2.0.4 | 2.1.3 |
|---|---|---|
| backend names | `numpy`, `numba`, `quimb` | `statevector`, `density`, `tensornet` |
| default backend | `quimb` — raises `AttributeError: csr_matrix has no attribute '_mul_vector'` with scipy >= 1.15; pass `backend="numpy"` | works (tensor contraction) |
| `shots` without `.m[:]` | all zeros, silently | measures correctly |
| bit order | qubit 0 leftmost | qubit 0 rightmost |
| `exp_pauli` | absent | present |
| `run(hamiltonian=...)` | returns an array | returns a scalar |

Naming a backend from the other version raises `ValueError: Backend <name> doesn't exist.`
Check before branching:

```python
import blueqat
blueqat.__version__                    # "2.0.4" or "2.1.3"
hasattr(Circuit(1), "exp_pauli")       # True on 2.1.3, False on 2.0.4
```

An unknown gate name gives `hasattr` `False` and raises `AttributeError: 'Circuit'
object has no attribute or gate '<name>'`, so feature detection is safe.

## 6. Checklist

- brackets, not parentheses, for targets
- `.m[:]` before `shots`
- measure the bit order, do not assume it
- backend name must match the version
