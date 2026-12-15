# EngiForge

**Status: DRAFT PROPOSAL (v0.1, December 2026). Not a launched benchmark.**

This repository describes a proposed public benchmark. It contains no results, no participants, no endorsements, and no partnerships. Nothing here should be cited as evidence that an evaluation has taken place.

## Motivation

Current AI benchmarks mostly test whether a system can answer questions about engineering. Engineering itself is different: it starts from an incomplete requirement and ends with a design that must survive physics, chemistry, geometry, manufacturing, wear, cost, and time.

An engineer does not only calculate. They decide which calculations matter, which tolerances are tight and which are loose, where a safety factor is worth its mass and cost, and where it is not. They notice that a seal determines a bearing life, that a battery's chemistry sets a thermal limit, that a 0.05 mm stack-up makes a 0.2 mm gap impossible, and that a part which does not exist yet has to be invented, dimensioned, and justified.

EngiForge asks AI systems to do that whole job, end to end, at four levels of scale. The proposal is deliberately demanding: the goal is a hard, useful test, not a marketing demo.

## Task tiers

| Tier | Example tasks | Typical scale | What the tier stresses |
| --- | --- | --- | --- |
| 1 — Simple | Electric toothbrush; mechanical watch | 10 to 200 parts | Coupled small-scale physics, micron-level tolerances, tribology, battery and lubricant chemistry, lifetime and serviceability |
| 2 — Medium | E-bike; pump; drone | 200 to 1,000 parts | Systems integration, thermal management, dynamics and control, fatigue, safety, manufacturability and certification |
| 3 — Complex | Ship; aircraft | 1,000 to 100,000 parts | Hydrodynamics or aerodynamics, structural analysis, propulsion, stability, redundancy, regulation and lifecycle cost |
| 4 — Extreme | Rocket; satellite; airframe | 10,000+ parts or extreme environments | Mass and energy margins, extreme environments, reliability, novel materials, launch or deployment constraints, fault tolerance |

"Airframe" at Tier 4 means a civil high-performance airframe. Defence platforms, weapons, and export-controlled technologies are out of scope; see [docs/SCOPE_AND_SAFETY.md](docs/SCOPE_AND_SAFETY.md).

## What the AI system must do

For every task, a participant receives a public design brief and must produce a complete, self-contained engineering package.

1. **Turn a brief into requirements.** Identify the real constraints, resolve ambiguities, state assumptions, and define measurable acceptance criteria.
2. **Do the physics and chemistry.** Energy and power budgets, forces, kinematics, thermodynamics, fluid mechanics, electromagnetics, electrochemistry, material properties, corrosion and degradation. Calculations must be traceable and dimensionally consistent.
3. **Set dimensions, tolerances, and dimension chains.** Produce a coherent geometry, choose fits and tolerances, and show that tolerance stacks, thermal expansion, deflection, and assembly variation still meet the requirement.
4. **Analyze wear and service life.** Bearings, seals, gears, batteries, coatings, fatigue, creep, corrosion, and maintenance intervals. State the failure mode, the model, and the uncertainty.
5. **Allocate effort and margin.** Decide where accuracy matters and where an estimate is enough; where mass, cost, or complexity should be spent on safety margin and where it should not. Justify each significant margin or its absence.
6. **Invent new parts when necessary.** If no suitable part exists, design one, define its material and manufacturing process, explain why it works, and show how it would be made and tested.
7. **Integrate and verify.** Check interfaces, packaging, loads, thermal paths, and controls. Verify with independent checks: conservation laws, limiting cases, simulation, and comparison with publicly documented real products.
8. **Document the design.** Provide drawings or CAD, a bill of materials, calculations, a test plan, a failure-mode analysis, and a service or maintenance concept.

## Evaluation in one page

- **Scoring:** ten weighted dimensions covering requirements, physics and chemistry, geometry and tolerances, systems integration, durability, manufacturing and cost, margin discipline, justified invention, verification and documentation, and safety.
- **Automated checks:** dimensional and unit analysis, conservation laws, numerical simulation, CAD validity and tolerance stack-ups, and comparison with public real-product data.
- **Human review:** a domain expert panel plus an independent audit, with scores and disagreements published.
- **Contamination control:** a private held-out task set, never released, with task variants and leakage checks.
- **Two tracks:** Track A allows no tools and pure reasoning. Track B provides one identical standard toolkit to every participant, including Python and open-source simulation tools.
- **Publication:** all results, including failures, per-task breakdowns, and negative findings.

See [docs/METHODOLOGY.md](docs/METHODOLOGY.md) for the full proposal. The tool policy for Track B is explicitly open for community feedback.

## Repository map

| File | Purpose |
| --- | --- |
| [docs/METHODOLOGY.md](docs/METHODOLOGY.md) | Scoring dimensions, automated checks, expert review, held-out set, tracks |
| [docs/EQUAL_FOOTING.md](docs/EQUAL_FOOTING.md) | Identical rules, budgets, and scoring for every participant |
| [docs/SCOPE_AND_SAFETY.md](docs/SCOPE_AND_SAFETY.md) | Public knowledge only; no weapons; no export-controlled data |
| [docs/OPEN_LETTER.md](docs/OPEN_LETTER.md) | Short open invitation to AI labs worldwide |
| [examples/](examples/) | Sample task specifications and example rubrics |
| [ROADMAP.md](ROADMAP.md) | Proposed phases, from draft to a possible v1.0 |
| [CONTRIBUTING.md](CONTRIBUTING.md) | How to propose tasks, review, or object |
| [LICENSE](LICENSE) | CC BY 4.0 for the specification text |
| [LICENSE-CODE](LICENSE-CODE) | MIT for code |

## Status and feedback

This is a draft for public discussion. Task lists, weights, budgets, and scoring anchors are proposals, not settled decisions. No lab has agreed to participate, and no evaluation has been run.

Feedback is welcome through GitHub issues, including the "Lab feedback / participation interest" template. A participation expression of interest is not an endorsement and creates no obligation.

Maintainer: Romeo, Independent AI Researcher  
Contact: alegsey3535@gmail.com

## License

Specification text and documentation: CC BY 4.0. Code: MIT. See [LICENSE](LICENSE) and [LICENSE-CODE](LICENSE-CODE).
