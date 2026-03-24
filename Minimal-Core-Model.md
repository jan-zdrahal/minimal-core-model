# Minimal Core Model (MCM)

Version: 1.0  
Status: Stable  
Date: 2026-03-25  

Author: Jan Zdráhal  
ORCID: https://orcid.org/0009-0005-2012-1234  

License: Creative Commons Attribution-NoDerivatives 4.0 International (CC BY-ND 4.0)

---

## 1. Purpose

Defines minimal ontological structure for:

	admissible truth
	admissible coexistence of truths
	admissible succession of truths
	trajectory-indexed ordering

Explicitly minimal.

---

## 2. Positioning


Minimal Core Model belongs to the general family of state-transition formalisms.

Related structures include:

	transition systems
	Kripke structures
	interpreted transition systems
	temporal logic semantics

MCM does not introduce a new class of mathematical objects.

MCM isolates a minimal ontological kernel underlying extensional state-based semantics.

In particular, MCM removes primitive assumptions about:

	state identity as independent entity
	valuation functions as separate structure
	time as primitive structure

Configurations are identified directly with admissible sets of atomic truths.

Time is defined only as index of admissible succession.

MCM therefore provides a canonical minimal substrate compatible with established transition semantics while avoiding structural assumptions not required for admissible truth and admissible evolution.

MCM is compatible with trace-based temporal logics defined over concrete state sequences.

One such compatible framework is Computational Logic of Time (CLT)
(Zdráhal, 2026, DOI: 10.5281/zenodo.19083118),
which defines evaluation semantics over discrete ordered sequences of states
without introducing additional ontological commitments regarding system structure.

CLT operates on trajectories admissible in MCM but does not form part of the MCM definition.

MCM admits a canonical mapping to Kripke structures.

For MCM defined as M = (I, Σ, τ), a corresponding Kripke structure K = (S, R, AP, L) can be constructed as:

	AP = I
	S = Σ
	R = τ
	L(σ) = σ for each σ ∈ Σ

Under this mapping:

- admissible configurations correspond to states
- admissible succession corresponds to transition relation
- invariant membership corresponds to truth valuation

MCM therefore corresponds to an extensional form of Kripke semantics in which state identity is fully determined by the set of true atomic propositions.

### Reference context

Kripke structures:  
Kripke, S. (1963). Semantical Considerations on Modal Logic.

Model checking formulation:  
Clarke, E., Grumberg, O., Peled, D. (1999). Model Checking. MIT Press.

--- 

## 3. Core intuition (non-normative)

Invariant

	defines admissible atomic truth

Configuration

	determines what is true

Evolution

	determines what may follow

Time

	indexes admissible change

--- 

## 4. Primitive concepts

Primitive notions:

	set of invariants I
	set of admissible configurations Σ
	configuration as subset of invariants
	admissibility predicate
	admissible succession relation
	trajectory
	time as trajectory index

No additional primitives.

--- 

## 5. Formal structure

### 5.1 Invariants

I ≠ ∅

invariants are atomic

no internal structure assumed

### 5.2 Configurations

σ ⊆ I

configuration = set of simultaneously true invariants

### 5.3 Configuration admissibility

Σ ⊆ ℘(I)

Σ ≠ ∅

admissibility is part of model structure

### 5.4 Evolution
 
 τ ⊆ Σ × Σ

admissible succession relation

### 5.5 Trajectories

A trajectory is a finite or infinite sequence of configurations:

(σ₀, σ₁, σ₂, …)

such that for all indices k for which σ_{k+1} exists:

(σ_k, σ_{k+1}) ∈ τ

Equivalently, a trajectory may be defined as a function:

π : T → Σ

where T ⊆ ℕ is an initial segment of natural numbers (finite or infinite),
and:

(π(k), π(k+1)) ∈ τ
for all k such that k+1 ∈ T.


### 5.6 Time

time = index of trajectory

time not primitive entity

no global time assumed

extensional identity

configurations are fully determined by invariant membership

σ₁ = σ₂  iff  ∀ i ∈ I : (i ∈ σ₁ ⇔ i ∈ σ₂)

---

## 6. Axioms

	A1
	I ≠ ∅
	
	A2
	invariants atomic
	
	A3
	σ ⊆ I
	
	A4
	σ ⊆ I does not imply σ ∈ Σ
	
	A5
	Σ ≠ ∅
	
	A6
	τ ⊆ Σ × Σ
	
	A7
	time not primitive
	
	A8
	time relative to trajectory

---

## 7. Derived notions

	current truth
	membership of invariant in configuration
	
	possibility
	membership in admissible configuration
	
	succession
	membership in evolution relation
	
	history
	trajectory

---

## 8. Non-claims

Model does not define:

	objects
	relations
	dimensions
	space
	geometry
	topology
	identity
	coordinates
	representation
	causality
	determinism
	continuity
	metrics
	ordering structure beyond trajectories

--- 

## 9. Minimal kernel summary

MCM defined by:

	I
	Σ
	τ
	trajectory
	time as index

---

## 10. Compact formulation

System defined as admissible configurations of invariants and admissible succession between configurations.

Time is index of succession.

---

END OF Minimal Core Model (MCM)
