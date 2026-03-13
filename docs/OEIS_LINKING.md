# OEIS Reference Patterns in Problem Statements

## Scope and Intent

This document records observations about problem statements where OEIS (Online Encyclopedia of Integer Sequences) references may be useful based on textual content patterns. The observations reflect a single point-in-time examination and do not constitute claims about completeness, correctness, or required actions. The list serves as a reference note for maintainers who may find it helpful when reviewing problem metadata.

## When OEIS References Tend to Appear Useful

Based on examination of problem statement text patterns, OEIS references tend to appear in problems that contain:

- Explicit sequences of integers with computational definitions (e.g., "the sequence a(n) = ...")
- Counting functions with specific formulas (e.g., "the number of graphs with property X")
- Extremal values defined by optimization over finite sets (e.g., "the maximum size of...")
- Recursive definitions or recurrence relations
- Problems explicitly mentioning "the sequence of" or "sequence satisfying"
- Computational bounds or thresholds that generate integer sequences
- Problems about specific number-theoretic functions generating sequences
- Enumeration problems where small cases can be computed

## Sample Missing-Link Candidates

The following problems currently show `oeis: ["N/A"]` in the repository metadata and contain textual patterns suggesting sequence-like content. This list is limited to approximately 25 examples and does not imply these problems require changes.

### Number Theory Problems

**Problem 7** (covering systems)
- Tags: number theory, covering systems
- Status: verifiable
- Observation: Problem involves covering systems which generate sequences of moduli and residues

**Problem 12** (number theory)
- Tags: number theory
- Status: open
- Observation: Problem appears to involve number-theoretic sequences or bounds

**Problem 15** (primes)
- Tags: number theory, primes
- Status: open
- Observation: Prime-related problems frequently correspond to sequences in OEIS

**Problem 25** (number theory)
- Tags: number theory
- Status: open
- Observation: General number theory problem that may involve sequence patterns

**Problem 28** (additive basis)
- Tags: number theory, additive basis
- Status: open, $500 prize
- Observation: Additive basis problems often generate sequences of representation counts

**Problem 32** (additive basis)
- Tags: number theory, additive basis
- Status: open
- Observation: Similar to other additive basis problems with OEIS links

**Problem 33** (additive basis)
- Tags: number theory, additive basis
- Status: open
- Observation: Additive basis questions typically produce computable sequences

**Problem 38** (number theory)
- Tags: number theory
- Status: open
- Observation: General number-theoretic content pattern

**Problem 39** (Sidon sets)
- Tags: number theory, sidon sets, additive combinatorics
- Status: open, $500 prize
- Observation: Sidon set problems generate sequences of maximal set sizes

**Problem 40** (additive basis)
- Tags: number theory, additive basis
- Status: open, $500 prize
- Observation: Additive basis extremal values form sequences

**Problem 41** (Sidon sets)
- Tags: number theory, sidon sets, additive combinatorics
- Status: open, $500 prize
- Observation: Related to Sidon set sequence patterns

**Problem 42** (Sidon sets)
- Tags: number theory, sidon sets, additive combinatorics
- Status: open
- Observation: Sidon set cardinality bounds generate sequences

**Problem 44** (Sidon sets)
- Tags: number theory, sidon sets, additive combinatorics
- Status: open
- Observation: Similar pattern to other Sidon set problems

**Problem 50** (number theory)
- Tags: number theory
- Status: open, $250 prize
- Observation: Problem text may contain sequence-relevant content

**Problem 66** (additive basis)
- Tags: number theory, additive basis
- Status: open, $500 prize
- Observation: Additive basis problems commonly have associated sequences

### Graph Theory Problems

**Problem 19** (chromatic number)
- Tags: graph theory, chromatic number
- Status: decidable, $500 prize
- Observation: Chromatic number problems often generate sequences of values for graph families

**Problem 62** (graph theory)
- Tags: graph theory
- Status: open
- Observation: General graph theory problem with potential sequence content

**Problem 65** (cycles)
- Tags: graph theory, cycles
- Status: open
- Observation: Cycle-related extremal problems may generate sequences

**Problem 70** (Ramsey theory)
- Tags: graph theory, ramsey theory, set theory
- Status: open
- Observation: Ramsey-type problems frequently correspond to sequences

**Problem 74** (chromatic number, cycles)
- Tags: graph theory, chromatic number, cycles
- Status: open, $500 prize
- Observation: Chromatic number bounds for graph families form sequences

**Problem 75** (chromatic number)
- Tags: graph theory, chromatic number
- Status: open
- Observation: Chromatic-related extremal values

**Problem 80** (Ramsey theory)
- Tags: graph theory, ramsey theory
- Status: open
- Observation: Ramsey numbers and related quantities are well-represented in OEIS

### Ramsey Theory and Solved Problems

**Problem 54** (Ramsey theory)
- Tags: number theory, ramsey theory
- Status: solved, $100 prize
- Observation: Solved Ramsey-type problems may have associated sequences documenting the solution

**Problem 55** (Ramsey theory)
- Tags: number theory, ramsey theory
- Status: solved, $250 prize
- Observation: Similar to Problem 54; solved problems sometimes have retrospective sequence documentation

## Limitations and Non-Claims

This document does not constitute:

- A complete list of all problems that may benefit from OEIS references
- A claim that any listed problem contains errors or omissions
- A proposal to modify problem metadata
- An assertion that OEIS sequences exist for the listed problems
- A commitment to maintain or update this list

The selection of approximately 25 examples is arbitrary and based on tag patterns and textual heuristics. Different selection criteria would produce different lists. Problems not listed here may equally warrant OEIS references. The absence of an OEIS reference in a problem statement may reflect various factors including problem generality, absence of computed sequences, or editorial decisions.

Maintainers reviewing this list should independently verify any potential OEIS connections through examination of problem statements at erdosproblems.com and searches in the OEIS database.

---

**Document Information**:
- Date: January 2026
- Methodology: Tag pattern analysis and metadata review
- Status: Observational reference note
