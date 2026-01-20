# Repository Re-organization Proposal

**Status**: Recommendation  
**Date**: January 2026  
**Context**: Meta-analysis of erdosproblems repository structure

---

## Overview

This document outlines concrete steps to improve the research coordination capabilities of the erdosproblems repository based on the meta-analysis findings.

## Priority 1: Tag Hierarchy (High Impact, Medium Effort)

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

## Priority 2: OEIS Integration Enhancement (High Impact, Low Effort)

### Current Gap
- 400+ problems without OEIS links
- No reverse index (OEIS → problems)

### Proposed Actions

**Action 2.1: OEIS Mining Script**

Create `scripts/oeis_suggest.py`:
```python
# For each problem without OEIS link:
# 1. Extract keywords from description
# 2. Search OEIS API
# 3. Suggest top 3 matches
# 4. Generate PR with suggestions
```

**Action 2.2: Reverse Index**

Create `data/oeis_to_problems.json`:
```json
{
  "A059442": [77, 78, 87, 986, 1030],
  "A003002": [3],
  ...
}
```

**Action 2.3: Sequence Generation**

For computational problems:
1. Identify problems with computable sequences
2. Generate first 20-50 terms
3. Submit new sequences to OEIS
4. Link back to problems

### Expected Outcomes
- 100+ new OEIS linkages
- Discovery of hidden problem clusters
- Contribution of 10-20 new OEIS sequences

---

## Priority 3: Status Taxonomy (Medium Impact, Low Effort)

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

### Implementation
1. Add optional `metadata` field to problem schema
2. Create status migration guide
3. Populate for top 100 priority problems

### Expected Outcomes
- Better research prioritization
- Progress tracking
- Identify low-hanging fruit

---

## Priority 4: Problem Connectivity Graph (High Impact, High Effort)

### Motivation
Many problems are related but connections are implicit

### Proposed Schema

```yaml
problem: 30
related_problems:
  - id: 14
    relation: generalizes
    description: "Sidon sets are extremal cases of minimal overlap"
  - id: 43
    relation: special_case
  - id: 3
    relation: shares_technique
    technique: "probabilistic_method"
```

### Implementation

**Phase 1: Schema Extension**
- Add `related_problems` field
- Define relation types:
  - `generalizes` / `specialized_by`
  - `implies` / `implied_by`
  - `shares_technique`
  - `contradicts` (for disproved conjectures)

**Phase 2: Manual Curation**
- Focus on top 50 most-referenced problems
- Leverage domain experts

**Phase 3: Visualization**
- D3.js network graph on interactive site
- Filter by relation type, domain
- Highlight "keystone problems"

### Expected Outcomes
- Identify research paths
- Discover "if we solve X, we unlock Y"
- Community navigation aid

---

## Priority 5: Formalization Roadmap (Long-term, High Impact)

### Goal
Increase formalization rate from 30% to 60% over 3 years

### Strategy

**Tier 1: Infrastructure Development**

Focus areas with low formalization but high problem density:
1. **Geometry** (15% → 45% target)
   - Develop Lean coordinate geometry library
   - Formalize distance/convexity primitives
   - **Impact**: Unlock 50+ problems

2. **Graph Theory** (18% → 50% target)
   - Chromatic number infrastructure
   - Ramsey theory definitions
   - **Impact**: Unlock 80+ problems

**Tier 2: Community Engagement**

- Formalization bounties (tie to existing prizes)
- Lean training workshops
- Formal Conjectures integration

**Tier 3: Computational Integration**

- Auto-generate Lean templates from YAML
- Proof assistant suggestions
- Link to AI proof search projects

### Expected Outcomes
- 300+ additional formalizations
- Machine-verifiable progress tracking
- Foundation for automated theorem proving

---

## Priority 6: Computational Problem Resolution (Medium Impact, Medium Effort)

### Target
38 problems marked as `decidable` or `falsifiable`

### Approach

**Phase 1: Categorize by Computational Method**
- SAT solvable: 15 problems
- Integer programming: 8 problems
- Distributed search: 10 problems
- Other: 5 problems

**Phase 2: Apply Tools**
- SAT solver (CryptoMiniSat, Cadical)
- Google OR-Tools
- Volunteer computing (BOINC)

**Phase 3: Document Results**
- Update status to proved/disproved
- Publish computational methods
- Submit results to journals

### Expected Outcomes
- Resolve 5-10 problems computationally
- Validate/invalidate conjectures
- Demonstrate power of computational mathematics

---

## Implementation Timeline

| Quarter | Priority | Deliverable |
|---------|----------|-------------|
| Q1 2026 | P2 | OEIS mining script + 50 new links |
| Q2 2026 | P1 | Tag hierarchy migration |
| Q2 2026 | P3 | Status taxonomy for top 100 problems |
| Q3 2026 | P4 | Problem connectivity for top 50 problems |
| Q3 2026 | P6 | Computational resolution of 3-5 problems |
| Q4 2026 | P5 | Geometry library prototype in Lean |
| 2027+ | P5 | Formalization scaling and automation |

---

## Resource Requirements

### Technical
- Python 3.9+ for scripting
- Access to OEIS API
- Lean 4 development environment
- SAT solver licenses (open source options available)

### Human
- 1 technical lead (part-time, 6 months)
- 2-3 domain experts for connectivity curation
- 5-10 community volunteers for formalization

### Infrastructure
- CI/CD for schema validation
- Enhanced web interface for hierarchy visualization
- Optional: Distributed computing cluster for computational problems

---

## Success Metrics

| Metric | Baseline (2026) | Target (2028) |
|--------|-----------------|---------------|
| **OEIS Coverage** | 285 (25%) | 600 (53%) |
| **Formalization Rate** | 337 (30%) | 680 (60%) |
| **Tag Hierarchy Depth** | 1 level | 3 levels |
| **Problem Connections** | 0 explicit | 500+ explicit |
| **Computational Resolutions** | 0 | 10+ |
| **Status Granularity** | 10 categories | 25+ subcategories |

---

## Risk Mitigation

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| Community resistance to changes | Medium | High | Backward compatibility, gradual migration |
| OEIS API rate limits | Low | Medium | Caching, batch requests |
| Formalization tooling immaturity | High | Medium | Parallel development in multiple provers |
| Computational resource costs | Medium | Low | Volunteer computing, academic partnerships |

---

## Conclusion

These proposals balance **quick wins** (OEIS integration, status taxonomy) with **long-term value** (formalization, connectivity graph). The phased approach allows for iterative improvement while maintaining repository stability.

**Next Steps**:
1. Community feedback on proposals
2. Prototype P2 (OEIS mining) as proof-of-concept
3. Form working groups for P1, P4, P5

---

**Authors**: Repository Meta-Analysis Working Group  
**Contact**: [Maintainer coordination channel]  
**Version**: 1.0
