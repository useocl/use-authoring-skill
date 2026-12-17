# Questions that found gaps (observed in the airport run, 2026-11-05)

Each was asked by a person of a model that already passed its checks, and each led to an experiment in USE, not a claim. Names are generic here.

| Question | What it found |
|---|---|
| Can the same resource be allocated to two overlapping activities (a crew on two simultaneous flights)? | A missing rule, proved by a probe that USE accepted with a clean check; fixed by reusing the interval logic already in the model |
| Is there a distribution of invariants, preconditions and postconditions, and of conditions across the abstract classes? | The balance was lopsided; most postconditions only restated assignments; contracts and frame conditions were added |
| Are there whole-system conditions? How are instances constructed, from a collection at the start or created as the system runs? | A root object for the day, constructor-style operations, rules that only make sense for the whole |
| Do you have vacuous truth issues? | Three vacuous rules, labelled, with scenario evidence |
| Is there a way to formulate the cascade as a derived attribute or by recursion? | It works and was tried in a scratch copy; the explicit repair was kept for teaching |
| Where is behaviour not present? Could those subclasses be enumeration values? | Behaviour-free subclasses became values; classes without any instance were removed |
| Are we still within the size bounds? | The bound had never been a number; the model had more than doubled in operations |
| What metric of complexity are you using? | None had been used; counts and a crude token measure were added |
| Is the abstraction right, and how do we know? | Many-instance probes (attribute mutation, operation sweeps) and the coverage numbers |

Use them as a checklist after every substantial change.
