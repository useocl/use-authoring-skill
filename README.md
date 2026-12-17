# use-authoring-skill

An Agent Skill for authoring and validating UML/OCL models, protocol state machines (`psm`), and SOIL scenarios in [USE](https://github.com/useocl/use) (UML-based Specification Environment).

Works alongside [useocl/use-tools](https://github.com/useocl/use-tools) (the Java MCP & LSP servers for USE) or standalone with the `use` CLI (`use -q model.use script.soil`).

## Contents

* [`SKILL.md`](SKILL.md) — Core authoring workflow: the check-after-every-change loop, probing invariants to defeat vacuous truth, responsibility/abstraction guidance, size & complexity measures, views, teaching material, and protocol state machines.
* [`references/gotchas.md`](references/gotchas.md) — 26 verified USE 7.5.0 / SOIL / OCL gotchas.
* [`references/statemachines.md`](references/statemachines.md) — Protocol state machine (`psm`) semantics, rules, and worked example.
* [`references/vacuity.md`](references/vacuity.md) — Detecting and probing vacuously true invariants (`forAll`, `implies`, `if`, empty extents).
* [`references/tools.md`](references/tools.md) — Using the `use-tools` MCP tools and staying within script budgets.
* [`references/questions.md`](references/questions.md) — Domain/model review questions that reliably uncover missing rules and edge cases.

## Installing

Copy or clone this repository into your agent's skills directory, for example:

```sh
git clone https://github.com/useocl/use-authoring-skill.git ~/.claude/skills/use-authoring
```

(Or place it under `.claude/skills/use-authoring/` in a modelling project.)

## Licence

Licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)**. See [LICENSE](LICENSE).
