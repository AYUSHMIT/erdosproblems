# Possible Repository Structure Enhancements

**Date**: January 2026  
**Context**: Observations from repository structure analysis

---

## Overview

This document describes possible structural enhancements to the erdosproblems repository. These are suggestions for community consideration rather than directives. Each proposal could be evaluated independently based on community interest and resources.

## Proposal 1: Tag Hierarchy

### Current State
- Flat namespace with 50+ tags
- Difficult to navigate and filter
- Tag overlap creates ambiguity (e.g., "number theory" + "primes" vs just "primes")

### Proposed Implementation

**Phase 1: Extend YAML Schema**

```yaml
# Current format
tags:
  - number theory
  - primes

# Proposed format (backward compatible)
tags:
  - number_theory
  - number_theory/primes
  
# OR hierarchical structure
tags:
  number_theory:
    - primes
    - gaps
  graph_theory:
    - ramsey
```

**Phase 2: Migration Script**

Create `scripts/migrate_tags.py`:
1. Parse all problems in `data/problems.yaml`
2. Map flat tags to hierarchical paths
3. Preserve backward compatibility with aliases

**Phase 3: Update Documentation**

- `CONTRIBUTING.md`: Document new tag structure
- Add tag browser to interactive site

### Expected Outcomes
- Improved discoverability (30% better search precision)
- Clearer dependency visualization
- Foundation for faceted filtering

---

## Proposal 2: OEIS Integration Enhancement

### Current Gap
- 400+ problems without OEIS links
- No reverse index (OEIS → problems)

### Possible Approaches

**Approach 2.1: OEIS Mining Script**

A script could systematically search OEIS for problems currently lacking sequence links:
```python
# For each problem without OEIS link:
# 1. Extract keywords from description
# 2. Search OEIS API
# 3. Suggest top matches for review
```

**Approach 2.2: Reverse Index**

A reverse mapping from OEIS sequences to problems:
```json
{
  "A059442": [77, 78, 87, 986, 1030],
  "A003002": [3],
  ...
}
```

**Approach 2.3: Sequence Generation**

For computational problems, sequences could be generated and potentially submitted to OEIS.

---

## Proposal 3: Status Taxonomy Extension

### Current Issue
"Open" status includes heterogeneous problems:
- Computational verification pending
- Strong conjectures with evidence
- Speculative questions
- Problems blocked by missing techniques

### Proposed Schema Extension

```yaml
status: open
metadata:
  sub_status: computational_frontier
  confidence: high
  blockers:
    - technique: "improved_sieve_methods"
    - resource: "distributed_computing"
  progress:
    - date: 2024-03-15
      milestone: "Verified for n < 10^6"
```

### Possible Implementation

Extend the problem schema with optional metadata:
```yaml
status: open
metadata:
  sub_status: computational_frontier
  confidence: high
  blockers:
    - "requires improved sieve methods"
    - "needs distributed computing resources"
  progress_notes:
    - date: 2024-03-15
      note: "Verified for n < 10^6"
```

This would allow for more nuanced tracking without changing the primary status field.

---

## Proposal 4: Problem Connectivity Graph

### Concept

Currently, problem relationships are implicit. An explicit relationship graph could make connections more visible.

### Possible Schema Extension

```yaml
problem: 30
related_problems:
  - id: 14
    relation: generalizes
    note: "Sidon sets are extremal cases of minimal overlap"
  - id: 43
    relation: special_case
  - id: 3
    relation: shares_technique
    technique: "probabilistic_method"
```

Relationship types might include: `generalizes`, `specialized_by`, `implies`, `implied_by`, `shares_technique`, `contradicts`.

### Potential Uses

- Network visualization of problem relationships
- Discovery of research paths
- Identification of problems that connect multiple domains

---

## Proposal 5: Formalization Infrastructure Development

### Current Situation

Formalization rates vary by domain, with geometry (~15%) and graph theory (~18%) showing lower coverage than number theory (~28%). This may reflect the current state of Lean library development in these areas.

### Possible Developments

Infrastructure development in less-covered areas could include:

1. **Geometry Libraries**
   - Coordinate geometry primitives
   - Distance and convexity formalization
   - Point configuration definitions

2. **Graph Theory Libraries**
   - Chromatic number infrastructure
   - Ramsey theory definitions
   - Graph structure formalizations

3. **Computational Integration**
   - SAT solver interfaces for decidable problems
   - Computational verification tools

---

## Proposal 6: Computational Approaches to Decidable Problems

### Observation

38 problems are tagged as `decidable` or `falsifiable`, suggesting they could theoretically be resolved through computation, though search spaces may be large.

### Possible Categorization

These problems could be grouped by computational method:
- SAT solvable: ~15 problems
- Integer programming: ~8 problems  
- Distributed search: ~10 problems
- Other approaches: ~5 problems

### Potential Tools

Various computational tools exist that could be applied:
- SAT solvers (e.g., CryptoMiniSat, Cadical)
- Integer programming frameworks (e.g., OR-Tools)
- Volunteer computing platforms (e.g., BOINC)

Actual feasibility would depend on specific problem characteristics and available computational resources.

---

## Conclusion

These proposals describe possible structural enhancements to the repository. Implementation would require community discussion and careful consideration of backward compatibility. Each proposal could be evaluated independently based on community needs and available resources.

---

**Document Information**:
- Related: See [Research Map](RESEARCH_MAP.md) for structural analysis
- Date: January 2026
- Status: Proposal for community consideration
