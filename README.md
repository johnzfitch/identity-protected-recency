# Identity-Protected Recency Transport

*A boundary triplet, a protected mode, and a shadow over a finite Petersson interval*

John Zachary Fitch (zack@internetuniverse.org) · ORCID [0009-0007-7953-1531](https://orcid.org/0009-0007-7953-1531)

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25740917.svg)](https://doi.org/10.5281/zenodo.25740917)

**DOI:** [10.5281/zenodo.25740917](https://doi.org/10.5281/zenodo.25740917) (all versions; resolves to the latest). Release `v1.0.0` is archived as [10.5281/zenodo.25740918](https://doi.org/10.5281/zenodo.25740918).

The paper is [`shadow-recency.pdf`](shadow-recency.pdf), 14 pages. This repository also has the LaTeX source.

## Abstract

In a rod with insulated ends the temperature evens out. What stays is a constant, the one mode that is not damped. A sequence model that carries part of its content forward without loss needs a transport operator with such a distinguished, undamped mode. We construct one. On a finite Petersson interval of recencies, the weight-k recency operator sends the constant function to zero. A Liouville unitary conjugates this operator to the explicit Schrödinger Hamiltonian H<sub>α</sub> = −∂<sub>t</sub><sup>2</sup>+α<sup>2</sup>, α = (k−1)/2, and turns the constant into e<sup>αt</sup>. We read the self-adjoint extensions of H<sub>α</sub>, that is, the allowed conditions at the ends, off a boundary triplet. A single Robin parameter, β = α, makes e<sup>αt</sup> a mode of energy zero, below a purely oscillatory tower λ<sub>n</sub> = α<sup>2</sup>+n<sup>2</sup>π<sup>2</sup>/L<sup>2</sup>. The shadow then comes from the functional calculus: it is the spectral projection Sh<sub>r</sub> = ∑<sub>n &lt; r</sub>P<sub>n</sub>. It is meant to carry the boundary data of one session forward to the next. How to make this transfer precise is an open problem.

The states take values in a carrier that is graded by (ℤ/2)<sup>3</sup>, three bits of charge. The transport respects this bit-grading, so transported states keep their charge. For a general self-adjoint boundary B, transmission from one charge to another is governed by an explicit leakage commutator. The spectral data also fit a dictionary to the harmonic-Maass / Mp<sub>2</sub> register at k = 3/2. Its limit symbol is a theorem: as the interval grows at both ends, the spectral measure of the lowest-weight vector converges to |Γ(k/2+iξ)|<sup>2</sup>dξ up to a constant. The rest of the dictionary is stated as analogy. The carrier over which the transport acts, and its exceptional content, are the subject of the companion paper.

## Files

| Path | What it is |
|---|---|
| `shadow-recency.pdf` | the paper |
| `shadow-recency.tex` | its LaTeX source |

## Lean proofs

Results of this paper are proved in Lean 4 with Mathlib, in [`lean/RecencyTransport`](https://github.com/johnzfitch/lean-proofs/tree/main/lean/RecencyTransport) of the repository [`lean-proofs`](https://github.com/johnzfitch/lean-proofs). The `README.md` there says which statements are proved, where the formal statement differs from the paper, and what is not formalized.

## The source

The LaTeX source uses Etch & Sketch, my own LaTeX style, which is not public. So the PDF in this repository is the reference copy, and the source is here to be read.

## Use of AI

The paper says in its text what language models did in this work.

## License

The paper and its figures are licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See [`LICENSE`](LICENSE).
