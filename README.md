# Bilinear Polynomial-Phase Wiener–Wintner and Universal Quantum Return-Times Theorems Hold in Every K-Filtered Finite von Neumann Algebra

**Author:** Dave Goel ([ORCID 0009-0008-7568-1943](https://orcid.org/0009-0008-7568-1943))  
**Version:** `v1` (2027-01-01)  
**Permanent record:** https://mathpreprints.org/MQRRQ.TKWSX  
**Preprint (Zenodo, v1):** https://doi.org/10.5281/zenodo.25863458  
**All versions (Zenodo):** https://doi.org/10.5281/zenodo.25863457

## Abstract

We introduce tracial martingale peeling, a completely self-contained framework for pointwise (almost uniform and bilaterally almost uniform) multiple ergodic theory, simultaneous all-degree polynomial-phase uniform Wiener–Wintner theorems, and universal return-times theorems in arbitrary finite von Neumann algebras (M, τ). Every result is proved directly from first principles, without separability, hyperfiniteness, asymptotic abelianness, or standard Borel hypotheses—covering non-asymptotically-abelian factors such as the free group factor L(F_∞) with the free Bernoulli shift alongside quantum spin chains ⨂_ℤ M_d(ℂ) and fermionic CAR shifts. First, we prove the integer-exponent Araki–Lieb–Thirring inequality and the Golden–Thompson inequality in arbitrary finite von Neumann algebras and deduce a dimension-free tracial noncommutative Azuma–Hoeffding tail inequality τ(1_(|M_N| > λ)) = τ(1_(|M_N*| > λ)) ≤ 2 exp(-λ²/(2σ²)). Paired with a self-contained weak-(1,1) proof of Yeadon's maximal ergodic inequality and outer-edge operator Cauchy–Schwarz, this establishes simultaneous all-degree polynomial-phase noncommutative uniform Wiener–Wintner convergence relative to the tail subalgebra T := ⋂_(r ∈ ℤ) α^r(M₀) for every K-filtered tracial W*-system (M, τ, α, M₀) along filtration-separated trajectories (including distinct linear multiples, Beatty sequences, and sublinear concave regular-variation sequences): bilaterally almost uniformly for arbitrary x₁, x_k ∈ M with interior factors x₂, …, x_(k-1) in the uniform-tail operator system A_unif (in particular, all x₁, x₂ ∈ M in the bilinear case, yielding convergence to τ(x₁)τ(x₂)1 on every noncommutative K-system), and two-sided almost uniformly when k = 1 or all x_j ∈ A_unif. Second, we establish a noncommutative Bourgain–Furstenberg–Katznelson–Ornstein (BFKO) criterion yielding two-sided almost uniform convergence in every target finite von Neumann algebra (N, σ, β), and we pair noncommutative self-correlation peeling with its operator- and vector-valued lacunary L²-orthogonality method to obtain a universal quantum-to-quantum and quantum-to-classical return-times theorem: a single universal projection e ∈ P(M) with τ(1_M − e) < ε controls every target tracial W*-system (N, σ, β) (both in M ⊗ N and via target-only projections q ∈ P(N) for all unit vectors ξ ∈ e L²(M, τ)) as well as every invertible classical probability measure-preserving system with arbitrary Hilbert-space unitary cocycle twists. Third, we extend tracial martingale peeling to commuting ℤ^k-actions, indicable groups, and non-commuting multiple power averages on the nilpotent groups UT_n(ℤ) (n ≥ 2). Finally, we prove self-contained sharpness counterexamples showing the necessity of projection cutoffs on ⨂_ℤ M₂(ℂ), tail conditioning and polynomial-phase noncommutative factor-order sensitivity on irrational quantum tori L^∞(𝕋²_θ), distinctness of rates on L(F_∞), and trajectory growth.

## Contents

- `paper/tracial_martingale_peeling_v1.pdf`: the paper (v1, 29 pages).
- `paper/tracial_martingale_peeling_v1.tex`: its LaTeX source.
- `SHA256SUMS`: checksums of the files.

## License

- The paper (`paper/`): Copyright (C) Dave Goel 2026–now. All rights reserved.

<!-- TIMESTAMP_PROOFS_START -->
## Cryptographic Timestamp Proofs

Independent RFC 3161 and OpenTimestamps (Bitcoin blockchain) cryptographic timestamp proofs for each public release:

- **`v1`** — [`timestamps/v1/TIMESTAMP_PROOF.md`](timestamps/v1/TIMESTAMP_PROOF.md) | signed manifest [`timestamps/v1/SHA256SUMS.txt`](timestamps/v1/SHA256SUMS.txt) (3 files: PDF, TeX source, source archive) | RFC 3161 (DigiCert): `2027-01-01 10:10:09 UTC` (verified) | Bitcoin (OpenTimestamps): **Confirmed in Bitcoin block #982611** (`2027-01-01 10:40:53 UTC`)

Each proof certifies its own signed `timestamps/<version>/SHA256SUMS.txt` manifest (distinct from any repository root `SHA256SUMS` file), listing the exact files covered by that release timestamp.

*Verify independently:* drag any `.ots` file together with its certified file onto [opentimestamps.org](https://opentimestamps.org), or verify any `.tsr` file with `openssl ts -verify`.
<!-- TIMESTAMP_PROOFS_END -->
