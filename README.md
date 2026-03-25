# Minimal Core Model (MCM)

Version: 1.0  
Status: Stable  
Date: 2026-03-25  

Author: Jan Zdráhal  
ORCID: https://orcid.org/0009-0005-2012-1234  
DOI: https://doi.org/10.5281/zenodo.19211456  

---

## Overview

Minimal Core Model (MCM) defines the minimal ontological kernel of state-based systems in terms of admissible truth and admissible succession of truth.

The model isolates a minimal structural substrate compatible with extensional transition semantics while avoiding unnecessary primitive assumptions about:

- state identity
- valuation structures
- primitive temporal structure
- representation-dependent notions

Configurations are identified directly with admissible sets of atomic truths.

Time is defined only as index of admissible succession.

MCM provides a canonical minimal structure compatible with trace-based semantics and transition-system formalisms.

---

## Scope

This specification defines:

- invariants as atomic admissible truths
- configurations as admissible sets of invariants
- admissible succession relation between configurations
- trajectories as admissible sequences of configurations
- time as index of admissible succession

This specification does not define:

- objects
- relations as primitive entities
- dimensional structure
- spatial structure
- coordinate systems
- topology
- metrics
- causality
- determinism
- representation structures

---

## Conceptual Structure

The specification is organized into the following components:

### Invariants

Atomic elements representing admissible truth conditions.

- no internal structure assumed
- extensional identity only
- domain-independent interpretation

### Configurations

Admissible sets of invariants.

- configuration defined as subset of invariant set
- admissibility defined by model structure
- extensional identity of configurations

### Evolution

Admissible succession relation between configurations.

- defines admissible change
- independent of representation
- compatible with transition semantics

### Trajectory and Time

Ordered admissible sequences of configurations.

- trajectory defines admissible history
- time defined only as index of trajectory
- no global time assumed

---

## Canonical Version

The canonical version of this specification is defined by the DOI record (if assigned).

If a DOI is not yet assigned, the canonical version is defined by the tagged repository release.

Repository working versions may contain drafts that are not yet canonical.

---

## Publication

Canonical publication references:

DOI: https://doi.org/10.5281/zenodo.19211456  
Repository: https://github.com/jan-zdrahal/minimal-core-model  
Release tag: v1.0  

---

## Versioning

Version identifiers follow semantic versioning.

v1.0 — initial stable release  
v1.1 — clarifications, wording improvements, examples  
v2.0 — changes affecting the formal model  

Canonical versions are immutable once published.

---

## Related specification

Computational Logic of Time (CLT) — Core Specification v1.0  
DOI: https://doi.org/10.5281/zenodo.19083118  

---

## License

This specification is licensed under:

Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0)

Full license text available at:

https://creativecommons.org/licenses/by-nd/4.0/
