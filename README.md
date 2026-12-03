# GAI-MUA: The Engineering Specification, version 1.0.0

<p align="center"><img src="assets/banner.png" alt="GAI-MUA: The Engineering Specification"></p>

<p align="center">
<a href="https://doi.org/10.5281/zenodo.24745109"><img src="https://zenodo.org/badge/DOI/10.5281/zenodo.24745109.svg" alt="DOI"></a>
<a href="https://orcid.org/0009-0000-8718-222X"><img src="https://img.shields.io/badge/ORCID-0009--0000--8718--222X-A6CE39?style=flat" alt="ORCID 0009-0000-8718-222X"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/licence-CC--BY--NC--4.0-lightgrey" alt="CC BY-NC 4.0"></a>
<img src="https://img.shields.io/badge/pages-1%2C724-0b7285" alt="1,724 pages">
<img src="https://img.shields.io/badge/requirements-1%2C716-6b4fbb" alt="1,716 requirements">
<img src="https://img.shields.io/badge/parts-XIII-536372" alt="Thirteen parts">
<a href="https://doi.org/10.5281/zenodo.24745089"><img src="https://img.shields.io/badge/engine-1.0.0-6b4fbb" alt="Engine"></a>
<a href="https://doi.org/10.5281/zenodo.24745118"><img src="https://img.shields.io/badge/paper-1.0.0-0b7285" alt="Paper"></a>
<a href="https://grothendiecklab.com/gai-mua/"><img src="https://img.shields.io/badge/website-demo-informational" alt="Website"></a>
</p>

**The engineering specification of GAI-MUA — the Grothendieckian AI Mathematical Universe Architecture — and the
normative plan by which the Grothendieckian Machine is built.** Thirteen parts, 1,716 requirements, 1,724 pages: what
the system is, what no part of it may do, and the evidence by which an implementation is judged to be the system.

## What this book is

This book is the detailed design of the Grothendieckian Machine: the engineering realisation plan by which the
system is built. It is not a description of an implementation written after the fact. It is the contract the
implementation is held to, written first and independently of any line of code: the architecture of the Machine set out as a body of normative
requirements, each one stating what must hold, where it comes from in the programme's own thought, and which code and
which tests discharge it. Every requirement in this edition has exactly one row in the traceability matrix — its
printed page, its profile, its implementing module, its passing tests and its effective receipt, a killed mutant or a
kernel proof. The status printed beside each requirement is generated from that row and from nothing else, so the book
cannot claim more than the code delivers.

The ideas are not borrowed from engineering practice and dressed in mathematical language. They are the programme's
own: descent as the engine of attention and of proof; worlds that are typed, versioned and checkable; experts that are
open sub-topoi of competence regions and are admitted by a checked coverage condition; a kernel that turns the
engine's own failures into typed obstructions and repair hypotheses. The specification is where those ideas become
obligations that a machine can be held to.

## The design of the Machine, part by part

| Part | The design of the part |
|---|---|
| I | The constitution: what no component of the system may do, and the roots every change is bound to |
| II | The mathematical substrate: the computable fragments and their invariants |
| III | Artifacts, worlds and evidence: the typed objects of the system and their records |
| IV | The topos-native reasoning kernel: a tower of nine layers, L0 to L8 — context site, cellular sheaf, nucleus activation and descent, obstruction head, internal logic head, holonomy and change of base |
| V | GMUS: the evolution of mathematical worlds |
| VI | GMLS: the calculus of proved methods and the languages they generate |
| VII | The algorithm contracts: the operations the system provides, as typed interfaces |
| VIII | Formal verification: the obligations, the kernel discipline, and what a proof discharges |
| IX | Recursive discovery: the rising-sea loop from certified obstructions to conjectures, proofs and new worlds |
| X | Self-evolution: the meta-layer M1–M3 — reflection, latent ranking, generated code — under the constitution |
| XI | Research programmes: the campaigns the system runs on its own frontier |
| XII | Runtime operations: the records, the replay, the authority effects |
| XIII | Conformance: what it means for an implementation to be this system |

## How to read and verify this edition

The book is normative in one direction: a clause in the form *MUST* states an obligation, its `[GM-…]` identifier is
stable across editions, and the receipt printed beside it names the test or the kernel proof that discharges it. Read
a part with its matrix row open: every requirement of the edition has exactly one row, and the row is where the claim
meets the evidence. Appendix E holds the matrix; the status beside each requirement is generated from it.

Verification is part of the text, not an appendix to it. Part VIII states what a proof discharges and how the kernel
discipline is kept; the conformance part states what an implementation must show to be this system. The companion
engine's repository carries the tests the matrix names, and `bash tools/sw_check.sh` in it reproduces the receipts of
the release.

## How an implementation is judged

An implementation is conformant when every requirement of its declared profile holds, with the receipt the
specification names for it, and when no requirement marked as a root is weakened at any change. Coverage is a
property of the whole: the traceability matrix of a conforming implementation has a row for every requirement of the
edition, and no row without its evidence. The companion engine, GAI-MUA Math 1.0, is the reference implementation of
this edition; the specification, not the engine, is the unit of accountability, and where the two disagree the
specification governs.

## The edition

Version 1.0.0 is the first published edition: thirteen parts, 1,724 pages, 1,716 normative requirements, sealed at
the release date printed on its publication record page. The PDF is the published form; it is attached to the
Release and deposited at Zenodo. Its text is released under CC BY-NC 4.0; the code listings, pseudocode and
machine-readable schemas it prints are additionally available under Apache License 2.0.

## Licence

The text is released under CC BY-NC 4.0 (`LICENSE`); the code listings, pseudocode and machine-readable schemas it
prints are additionally available under Apache License 2.0.

## Authorship and the use of AI

WiseMotif.ai is an AI-native company, and the work reported here was carried out throughout with AI assistance. The
architecture, the ideas and the theory of GAI-MUA originate with the author, who is responsible for the work. The work
is protected by copyright.

## Files

- `GAI-MUA-Engineering-Specification-v1.0.0.pdf` — the specification as published (Release attachment).
- `SHA256SUMS` — the digest of the PDF.

## Cite

```bibtex
@misc{liu2026gaimuaspec,
  title  = {GAI-MUA: The Engineering Specification, version 1.0.0},
  author = {Liu, Vincent},
  year   = {2026},
  doi    = {10.5281/zenodo.24745109},
  note   = {Version 1.0.0}
}
```

The text is released under CC BY-NC 4.0; the code listings and schemas it prints are also under Apache License 2.0.
The engine is at [gai-mua/gai-mua-math](https://github.com/gai-mua/gai-mua-math).
