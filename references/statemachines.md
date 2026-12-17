# State machines in USE (protocol state machines)

Every claim below was reproduced against USE 7.5.0 (`skill-verification-sm/RESULTS.md`, claims SM-a to SM-m; the id is given in brackets). USE 7.5.0 has **protocol** state machines only, keyword `psm`. The behavioural `sm` keyword is rejected by the parser (SM-h), and so are nested or composite states (SM-m).

## What a state machine is for

A protocol state machine says **which operations are allowed when**. It does not say what an operation does. Use one where the order of calls matters (a flight is boarded before it departs; a dispenser brews only after enough coins). If the only thing that varies is a value, an attribute with an invariant is simpler.

## Shape of the declaration

```
class Flight
  operations
    board()  begin end
    depart() begin end
  statemachines
    psm Lifecycle
      states
        start    : initial
        planned
        boarding
        landed   : final
      transitions
        start   -> planned  { create }
        planned -> boarding { board() }
        boarding -> landed  { depart() }
    end
end
```

Rules that bit people, each checked:

1. **Exactly one `create` transition out of the initial state.** Without it a new object has no current state, and the first `oclIsInState` on it throws a NullPointerException inside USE (SM-k). The shell survives, but the verdict is lost.
2. **The trigger is written `op()` with empty parentheses**, even when the operation has parameters; `accept(i)` in a transition is a parse error (`extraneous input 'i' expecting )`). Parameters are referred to by name in the guard (SM-i, SM-d).
3. **A guard in brackets** (`[withKey]`) must be true for the transition to fire; a false guard refuses the call (SM-d).
4. **A class may have several `psm` blocks**, each closed by its own `end`; each tracks its own state (SM-l). A missing `end` after the first block gives the misleading parse error `missing 'end' at 'psm'`.
5. **State invariants** are written in brackets after the state name (`one [x = 1]`).

## What USE does at run time

- **Query the state** with `obj.oclIsInState(planned)` (SM-a). It tracks legal calls.
- **An illegal call is refused and changes nothing** (SM-b): out of order, repeated, or from a final state. USE answers `No valid transition available in protocol state machine ... for operation call ...`, naming the current state.
- **A state invariant that is false after the operation refuses the call and rolls the effects back** (SM-e): `No valid transition after operation call ...` with `Target state invariant result: false`. This is a different refusal text from the previous one; the first means no transition was enabled, the second means one was and its target state's rule failed.
- **Neither refusal pauses the shell** (SM-c). A failed *precondition* still does (gotchas 1 and 2). Through the tools you never need the bare `c`.

## State invariants and `check` (decision A)

`check` does **not** evaluate state invariants (SM-f). Write `a.x := 7` directly while `a` is in a state that demands `x = 1`: `oclIsInState(one)` stays true, `x` is 7, and `check` reports no failure. State invariants guard transitions only.

So, as with preconditions (rules live twice):

- If the rule must hold **at all times**, also write it as an ordinary invariant. This is the idiom, and it works as the state machine's own rule through `oclIsInState` (SM-g):
  `inv airborneHasPax: self.oclIsInState(airborne) implies self.pax > 0`
- **Vacuity applies**: for an object not in `airborne` the invariant is true without looking at `pax`. Probe it with a flight that is airborne and has `pax = 0`; `check -d` must name the offender (SM-g).
- With the use-mcp tools, `use_check` ignores state invariants by default, as USE does, and lists the current state invariants it evaluated under `state_invariants`. Pass `include_state_invariants: true` to count their violations as failures. Use that for review, not as a replacement for the ordinary invariant.

## Authoring and testing a state machine

1. Start from the **life of one object** in plain words; list the operations and the states between them. Mark initial and final.
2. Write the transitions, with the `create` transition first.
3. **Walk every transition once** with a legal call and query the state after each (SM-a).
4. **Refuse on purpose**: from each state, call an operation that is not allowed there, and check that the refusal comes and the state is unchanged (SM-b). One probe per state is a good minimum; a machine whose illegal calls were never tried has not been tested.
5. **Break each state invariant** with one direct write, then run `check` both ways (SM-f).
6. Count transitions, refusals tried, and states reached by the scenarios, as you count invariants violated.

## Worked example

Flight: planned, boarding, airborne, landed (landed is final).

```
model FlightModel
class Flight
  attributes
    pax : Integer init = 0
  operations
    board()  begin end
    depart() begin end
    land()   begin end
  constraints
    inv airborneHasPax: self.oclIsInState(airborne) implies self.pax > 0
  statemachines
    psm Lifecycle
      states
        start : initial
        planned
        boarding
        airborne
        landed : final
      transitions
        start    -> planned  { create }
        planned  -> boarding { board() }
        boarding -> airborne { depart() }
        airborne -> landed   { land() }
    end
end
```

```
!new Flight('f')
? f.oclIsInState(planned)        -- true
!f.depart()                       -- refused: No valid transition available (planned)
? f.oclIsInState(planned)        -- still true
!f.board()
!f.depart()
-- next: airborneHasPax FAILED, offender f (pax = 0)
check -d
!f.pax := 3
-- next: 0 failures
check -d
!f.land()
!f.board()                        -- refused: final state
```

The probe that matters is the `check -d` with `pax = 0` while airborne: before it, `airborneHasPax` had only been true by vacuity on `planned` and `boarding`.

## Not supported in 7.5.0, so not to be promised to a learner

Behavioural `sm`, nested or composite states, parameters in transition triggers. Orthogonal lifecycles are modelled as two `psm` blocks (rule 4) or two classes.
