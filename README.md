# Independent confirmation of z(13,13;3,4)=102 with SAT/DRAT certification

Author: Hong Xiang (项宏), Independent Researcher
ORCID: 0009-0003-6242-1169
Contact: xianghongblog@gmail.com
Date: 2026-12-26
Zenodo DOI: 10.5281/zenodo.25652487 (https://doi.org/10.5281/zenodo.25652487)
Concept DOI (all versions): 10.5281/zenodo.25652486

## Statement and priority

This repository presents an independent second confirmation, with stronger evidence, that the Zarankiewicz number z(13,13;3,4) = 102. It is not the first proof and does not claim priority.

Prior work cited:

- Ye and Fan, 2026-12-22, Zenodo record 25509901, DOI: 10.5281/zenodo.25509901 (prior publication).
- Rosero, 102 witness, DOI: 10.5281/zenodo.22018548.
- Towell, bound z(13,13;3,4) <= 103, DOI: 10.5281/zenodo.25211521.

## Package

File: `z1313_102_independent_confirmation_20261226.tar.gz`
SHA256: `7acef6b247d9ac13d3bb72bb1a9c257fb602867a1ae5b7e9bf99e0b9ed768b48`

The same package is deposited on Zenodo: https://zenodo.org/records/25652487 (DOI: 10.5281/zenodo.25652487).

## Evidence and trust boundary

- Upper bound: SAT/DRAT-certified. Trust boundary: the upper-bound conclusion rests on the correctness of the SAT encoding of the problem, the DRAT certificate, and the certificate checker used to verify it, as documented inside the package. It is not, by itself, a Lean proof of the upper bound.
- Lower bound: a complete Lean proof is included in the package. The 102-edge K_{3,4}-free witness and the lower bound z(13,13;3,4) >= 102 as formalised there are machine-checked in Lean, subject to Lean's kernel and the stated formalisation.

Readers should verify the package contents, encodings, certificates and Lean sources directly before relying on the result.

## AI assistance disclosure

AI assistance was used in preparing, checking and publishing this work, and that participation is disclosed here explicitly. The author is responsible for the claims as published.
