# A Lean 4 Formalization of the Smallest Counterexample to Wang and Wang’s e-Positivity Conjecture

**C. T. Terrapin · Version 3 · 30 December 2026**

[Paper (PDF)](Spider_1170.pdf) · [Complete Lean project, source and numerical checks (ZIP)](Spider_1170_Project.zip) · [Browse the proof files](https://github.com/CTTerrapin/CTTerrapin/tree/c00c9b047a3009b1366fef39f16b602769f4cfd2/papers/spiders/S590/lean)

## Prior work

David G. L. Wang, Watson Z. Y. Wang and K. Zhang established the classification and the unique minimum in [Theorem 1.2 and Corollary 1.3 of their 16 December 2026 manuscript](https://github.com/watsonzywang7/three-legged-spiders/blob/435c5d44750097a8cac2bebb8726e315a4df488b/spiders.pdf). This project formalizes those conclusions in Lean 4.

## Verification

The Lean proof verifies that $S(590,576,3)$ is $e$-positive. For sorted triples with shortest leg at least three, it proves that every counterexample to the proposed list has at least 1,170 vertices and that this triple is the only one attaining that order.

Extract the project ZIP. The project README describes the certificate and revision history. The Lean README gives the prerequisites and trust assumptions. From the extracted folder, run

```sh
cd lean
python3 replay.py --cache --jobs 2
```

The full proof checks 529 batches and the minimum-order calculation. It uses Lean 4.19.0 and `native_decide`, which relies on Lean’s native compiler.

## Credit

C. T. Terrapin selected the target spider and directed this project. OpenAI’s ChatGPT and Codex developed the arguments used here, wrote and ran verification code, formalized the proofs and drafted and revised the manuscript. This preprint has not undergone independent peer review.

[Research index](https://github.com/CTTerrapin/CTTerrapin) · [File checksums](SHA256SUMS)

To check the files in a downloaded copy, run `sha256sum -c SHA256SUMS` from the repository root.
