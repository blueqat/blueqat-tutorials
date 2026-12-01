# Changelog

日本語版は [CHANGELOG.ja.md](CHANGELOG.ja.md) を参照してください。
- `108_exchange_only_qml.ipynb` — a 6-spin Heisenberg chain driven by exchange pulses alone, with no magnetic field gradient, trained into an MNIST feature map ([arXiv:2608.29017](https://arxiv.org/abs/2608.29017)). An exchange pulse is exp(-i j (XX+YY+ZZ)) and those three terms commute, so it is **exactly** three `exp_pauli` calls -- checked here to 3e-15 against the matrix exponential, and the batched propagator used for training checked against the circuit as well. Reproduces the paper's comparison on identical PCA-12 input: classical MLP 0.9122, TE-EX full 0.9101, TE-EX with a linear readout 0.8926, pulses frozen at random 0.5176. The classical baseline wins by a fraction of a point and freezing the pulses costs forty, which is what makes the claim legible: the result is about what the hardware does not need (no gradient coil, no micromagnet), not about accuracy.


## 2026-08-30 — Time evolution, and a new chapter on noise

- `311_time_evolution_trotter.ipynb` — the first tutorial in this repo on Hamiltonian simulation, which is the machinery already running inside QAOA's cost layer and phase estimation's controlled powers. `Circuit.exp_pauli` applies exp(-i theta P) **exactly** for one Pauli product (P^2 = I), so the approximation enters only through non-commuting terms. Measures the Trotter error against exact diagonalisation at 6 qubits: infidelity slopes of -1.92 for first-order splitting and -4.03 for the symmetric one, so eight symmetric steps beat sixty-four asymmetric ones. Then runs 20 qubits, where no exact reference exists and energy conservation becomes the error bar: magnetisation decays 20 -> 9.68 while the energy drifts 0.52%.
- **New chapter 6, Noise and Decoherence.** `600_quasi_static_and_echo.ipynb` — why a Kraus channel is the wrong model for the dephasing that dominates silicon spin qubits. A dephasing channel is fitted to the measured decay exactly at one point and still disagrees everywhere else (exponential against Gaussian). A Hahn echo then settles it: quasi-static coherence goes 0.005 -> 0.924, the channel goes 0.041 -> 0.028. The reason is memory, and it is why T2* and T2 are different numbers.
- `107_training_from_shots.ipynb` — every ML and VQE notebook here had trained by differentiating through the simulator's statevector, which no device can do. This one trains the same K6 MaxCut from sampled counts with parameter-shift gradients, and measures the cost: 100, 1000 and 8000 shots produce **the same 7,755 circuit executions** and wall times within 9% of each other, while exact backpropagation is ~50x faster than all of them. The execution count is set by the shift rule -- linear in parameters, linear in optimiser steps, flat in shots -- which is the number to budget on hardware, where each one is a separate job submission.
- `004_backend.ipynb` gains a section on `bit_order`. blueqat reports counts as `q_{n-1}...q_0` while cloud APIs report qubit 0 first, and callers were reversing the keys by hand. The notebook reproduces what that costs when the zero padding is lost along the way: qubits 0 and 1 come back named as qubits 3 and 4, with no error raised. Reversal and zero-padding are one operation, which is what `bit_order=` does.


## 2026-08-29 — Five new tutorials: machine learning and optimization

Written with material from the SDK and quantum-research sessions. Every number below was measured on this machine and is reproduced by the notebook that reports it.

- `104_data_reuploading.ipynb` — a one-qubit classifier ([arXiv:1907.02085](https://arxiv.org/abs/1907.02085)). Shows analytically and numerically that one encoding layer computes $\cos(a_2 + b_2 x)$ and cannot see $y$ at all, finds its 0.777 accuracy ceiling by sweeping the only two parameters that matter, and then crosses it by re-uploading the data. The point: the nonlinearity comes from re-uploading, not from being quantum.
- `105_quantum_kernels.ipynb` — quantum kernels in both directions. On data whose labels are defined through the ZZ feature map, the quantum kernel scores 0.986 against a tuned RBF kernel's 0.744; on an ordinary circle in the plane the ordering reverses, 0.648 against 0.954. Same classifier throughout, both kernels tuned. A kernel wins when it matches the data-generating process.
- `106_barren_plateaus.ipynb` — gradient variance of random circuits ([arXiv:1803.11173](https://arxiv.org/abs/1803.11173)), falling by a factor of 0.507 per qubit added, with the shot count that implies. Second half: the same tensor-product ansatz at depth 1 with no entanglement is untrainable under a global cost and fine under a local one, matched against the closed forms $(1/8)(3/8)^{n-1}$ and $1/(8n^2)$.
- `406_shor_2n_plus_3.ipynb` — the same $N=15$ factoring that `405` needed 28 qubits and 58 minutes of H100 time for, rebuilt with Beauregard's construction ([quant-ph/0205095](https://arxiv.org/abs/quant-ph/0205095)) and run in **11 qubits and 2.1 seconds per run on a CPU**. Covers Fourier-basis addition (no carry qubits), modular reduction on one ancilla, the swap-and-uncompute trick for in-place modular multiplication, and the semiclassical QFT that replaces the whole $2n$-qubit phase register with one qubit measured $2n$ times. Every building block is verified exhaustively before being used, and the run recovers $r=4$ and the factors 3 and 5.
- `211_penalty_weights.ipynb` — one-hot constraints as penalty terms, on the traffic-flow QUBO of [arXiv:1708.01625](https://arxiv.org/abs/1708.01625). Below a weight of 4.5 the exact optimum is infeasible: it assigns no cars at all, silently. Includes the computed threshold, the feasible fraction QAOA actually produces against a 2% random baseline, and the constraint-preserving XY mixer alternative ([arXiv:1709.03489](https://arxiv.org/abs/1709.03489)) that reaches 100%.
- `212_qaoa_depth_landscape.ipynb` — the complete $p=1$ QAOA angle landscape drawn as a heatmap ([arXiv:1411.4028](https://arxiv.org/abs/1411.4028)), which is the picture behind the seed dependence measured in `210`. Depth sweep on K6 MaxCut: P(optimal) goes 0.6713, 0.9953, 1.0000 for $p=1,2,3$, and padding the previous depth's angles matches a three-seed random search at a third of the cost.
- `407_shor_discrete_log.ipynb` — Shor's algorithm for the discrete logarithm, reusing 406's construction unchanged. Two exponent registers instead of one, both driven through the same single control qubit, so it still costs $2n+3$ = 11 qubits. Verifies the measured relation $s c_1 + c_2 \equiv 0 \pmod r$ across three different secrets with zero violations, and recovers each secret exactly from a single informative run. Included because post-quantum cryptography is not only about RSA: Diffie-Hellman, DSA and elliptic-curve schemes rest on this problem.
- `408_vqf_schnorr_qaoa.ipynb` — a reproduction of [arXiv:2503.10588](https://arxiv.org/abs/2503.10588), which factors 1591 = 37 x 43 with six qubits, and a measurement of why that does not generalize. Builds Schnorr's prime lattice (verified against the paper's published instance: last row, target and diagonal all match), reduces it with LLL, turns the closest-vector problem into a 6-variable QUBO, and runs the paper's fixed-angle single-layer QAOA (angle convention pinned down against the published table to 7e-4). Then measures what the quantum step actually contributes: about 2x enrichment on sr-pair bitstrings on average, worse than uniform on 3 of 20 lattice instances, and *slower* than uniform at collecting the twelve **distinct** relations the factorisation needs, because concentration and diversity pull in opposite directions. Holding the factor base at six primes and growing N takes the available relations from 160 to 46 to 11 to zero: the qubit count tracks the factor base, not N, and everything exponential stays on the classical side.

## 2026-08-28 — New tutorial: reproducibility and `seed=`

- Added `210_reproducibility_seed.ipynb` (English and Japanese): why a VQE or QAOA run returns a different answer every time, how `seed=` makes a run reproducible, and — the part that matters — why a fixed seed is not the same thing as a good answer. Written because the run-to-run variation was reported as an SDK bug by a user who assumed identical code had to give identical numbers.
- The notebook uses MaxCut on the complete graph $K_6$ at `step=1`, where every run is correct and converged but the probability of measuring an optimal cut ranges from 0.6713 down to 0.0063 depending on the seed alone. 4 of 20 seeds stop at the worse optimum, so an unseeded run has roughly a one-in-five chance of quietly returning it. It ends on multi-start: vary the seed on purpose, keep the best, and record which seed produced the number you report.
- **Requires a blueqatSDK with `Vqe(seed=)` / `Vqe.run(seed=)`, `VqeResult.loss_history`, and `Circuit.run(shots=..., seed=...)`.** Update this entry's date when the SDK release carrying those lands.

## 2026-07-15 — Default branch renamed, README fixes, new QCNN tutorial, full renumbering

- Renamed the default branch from `master` to `main`.
- Fixed six README rows (Set Packing, Vertex Cover, Grover Adaptive Search, and the three chemistry notebooks) whose "No." labels were stale leftovers from before those files were renumbered; every row's label now matches its filename.
- Added `110_qcnn.ipynb`: a Quantum Convolutional Neural Network tutorial, migrated from private customer material and modernized to use blueqatSDK's native PyTorch autograd support (`loss.backward()` end to end, no manual finite-difference gradients needed as the original implementation required on the old SDK). Trains a 4-qubit "quanvolution" filter as the first layer of an MNIST digit classifier (0 vs 1), reaching ~98-99% test accuracy in under two minutes.
- **Renumbered and reorganized the whole tutorial set into six clearly-scoped categories** (breaking change for any bookmarked links — every affected file moved):
  - `0` Basic Operation on Quantum Computer (`001`-`004`, unchanged)
  - `1` Machine Learning Algorithms (`100`-`103`: hybrid ML, QCBM, TTN/MPS, QCNN)
  - `2` Optimization Algorithms — QAOA, VQE, and QUBO/Grover-based methods, previously scattered across `100`s and `313`/`315`/`316` (`200`-`209`)
  - `3` FTQC Algorithms (`300`-`310`; Shor's theory notebook moved out to category 4, `311_four` shifted down to fill the gap)
  - `4` Shor's Algorithm — the theory notebook plus the from-scratch series, now contiguous and no longer split across categories (`400`-`405`)
  - `5` Quantum Chemistry (`500`-`502`, previously `400`-`402`)
  
  Section headings were also simplified (e.g. `0-1.` → `0.`) now that each top-level number maps to exactly one category.

## 2026-07-13 — Migrated to the new blueqatSDK, added Japanese translations

All 37 tutorials now target the current [blueqatSDK](https://github.com/blueqat/blueqatSDK) (PyTorch-native edition), rather than the old PyPI `blueqat` 0.3.x package. If you have old code (from this repo or elsewhere) that stopped working, the breaking changes below are almost certainly why.

### Breaking changes in blueqatSDK itself

- **`blueqat.pauli` and `blueqat.vqe` no longer exist.** Everything they used to contain — `X`, `Y`, `Z`, `I`, `qubo_bit`, `from_qubo`, `Vqe`, `QaoaAnsatz`, `AnsatzBase`, `VqeResult`, `expect`, etc. — now lives in `blueqat.utils`. Change `from blueqat.pauli import ...` and `from blueqat.vqe import ...` to `from blueqat.utils import ...`.
- **The `qaoa()` convenience function is gone.** Replace it with the `QaoaAnsatz` + `Vqe` pattern:
  ```python
  # old
  from blueqat.utils import qaoa
  result = qaoa(hamiltonian, step, init_circuit, mixer)

  # new
  from blueqat.utils import Vqe, QaoaAnsatz
  result = Vqe(QaoaAnsatz(hamiltonian, step, init_circuit, mixer)).run()
  ```
- **`Vqe` no longer takes a `minimizer=` (SciPy) argument.** It always optimizes with PyTorch autograd + a `torch.optim` optimizer now: `Vqe(ansatz, optimizer_cls=torch.optim.Adam, optimizer_kwargs={"lr": 0.05})`, `.run(max_iter=500, tol=1e-6)`.
- **`QaoaAnsatz`'s `step` parameter means something different.** It used to be a cheap, fixed Trotter-schedule granularity (large values like `step=200` were fine). It's now the number of variational layers actually optimized by gradient descent, so the same large values are extremely slow. Use small values (5-10) unless you need the extra depth.
- **Custom backends changed shape.** The old per-gate-type template methods (`_one_qubit_gate_noargs`, `_two_qubit_gate_noargs`, etc.) are gone. A custom `Backend` subclass now implements a single method: `run(self, gates, n_qubits, *args, **kwargs)`.
- **`run_with_sympy_unitary()` no longer exists.** Use `blueqat.circuit_funcs.circuit_to_unitary(circuit)` to get a circuit's unitary matrix as a NumPy array instead.
- **Shot-sampling bitstring order is reversed.** `Circuit.run(shots=...)` now returns `Counter` keys with **qubit 0 as the rightmost character** (standard binary-string convention), not the leftmost. This doesn't raise an exception if your code assumed the old order — it just silently produces wrong-but-plausible answers, e.g. from `key[0]`/`key[:n]` indexing or `format(i, '0Nb')`-style comparisons. If a notebook's printed answer doesn't match its own stated expectation, suspect this first.
- **`Circuit.run()` now returns a PyTorch tensor**, not a NumPy array, for statevector/hamiltonian-expectation results. Usually transparent (printing, arithmetic, and even `scipy.optimize.minimize` all accept it), but call `.numpy()` if something downstream specifically requires an `ndarray`.
- **PyPI's `blueqat` package is still the old 0.3.x line.** `pip install blueqat` will *not* get you the new SDK — install with `pip install git+https://github.com/blueqat/blueqatSDK` instead.
- **`openfermionblueqat` is incompatible.** It pins `blueqat~=0.3.3` and will silently downgrade your environment back to the old SDK if installed. Don't install it alongside the new SDK; the chemistry tutorials (400-402) show a small self-contained replacement (Hamiltonian conversion + UCC ansatz) built directly on `blueqat.utils`.

### What changed in this repo

- All 32 existing tutorials updated for the above and verified to execute end-to-end with zero errors against a real install of the current SDK.
- Added a full Japanese translation of every tutorial, under `tutorial/ja/`, linked from a new [README.ja.md](README.ja.md).
- Flattened `tutorial/3_ftqc/` (previously the only tutorial subfolder, with inconsistent internal numbering) into the main `tutorial/` directory, renumbered `300`-`311` to match the scheme the README already implied.
- Added a "Shor's Algorithm from Scratch" series (`320`-`324`: quantum adder, modulo adder, controlled modular multiplication, modular exponentiation, and finally the full algorithm — Hadamard superposition, inverse QFT, and continued-fraction post-processing run together on this series' own modular-exponentiation circuit), building a working implementation up from arithmetic primitives, as a companion to the existing theory-focused `310_shor.ipynb`. The final part recovers real factors for both `N=6` and, on a GPU, the classic `N=15` example.
- Renumbered `323_grover_adaptive_qubo.ipynb` to `316_grover_adaptive_qubo.ipynb` (it had been sitting in the middle of the Shor's-from-scratch series' number range by mistake) and shifted the series' Part 4 from `324` to `323` so the series occupies a contiguous `320`-`324`.
