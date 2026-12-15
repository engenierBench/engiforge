# Examples

Two example task specifications are provided:

- [electric_toothbrush.yaml](electric_toothbrush.yaml) — Tier 1, an electromechanical consumer product.
- [mechanical_watch.yaml](mechanical_watch.yaml) — Tier 1, a precision mechanical product.

Both use the same draft schema (`engiforge.task.v0`) and include an example scoring rubric. They are examples of the format, not final benchmark items and not released test tasks.

## Fields

| Field | Meaning |
| --- | --- |
| `id` | Stable task identifier |
| `tier` | 1 to 4 |
| `brief` | What the participant sees first |
| `mission` | The design goal in plain language |
| `requirements` | Functional, performance, constraints, environment, lifetime |
| `deliverables` | What must be submitted |
| `required_analysis` | Expected physics, chemistry, geometry, durability, manufacturing work |
| `scoring` | Example weights and anchor scale |
| `reference_comparison` | Public product class for sanity checks |
| `out_of_scope` | Exclusions specific to the task |

## A note on the rubrics

The rubrics are illustrative. They show how a dimension is weighted and what a strong answer contains. They are not calibrated yet. A later phase would test them on sample submissions, measure inter-rater agreement, and revise them in public.

## Contributing a task

See [../CONTRIBUTING.md](../CONTRIBUTING.md). Tasks must be civilian, use public knowledge only, and pass the scope rules in [../docs/SCOPE_AND_SAFETY.md](../docs/SCOPE_AND_SAFETY.md).
