# Behavior Modeling - FSM / EFSM

Protocols can have one or more finite state machines attached, used to model protocol behavior.

## FSM vs EFSM

An FSM consists of nodes (states), edges (transitions), and events. When `variables` are added to a `FiniteStateMachine`, it becomes an EFSM: transitions can include guard conditions referencing those variables.

Both are represented by the same `FiniteStateMachine` model. See [FiniteStateMachine](Front-end#finiteStatemachine) on the front-end page.

## Utilities

- `guardEvaluator.ts` - parses and evaluates guard expressions against EFSM variable state using `expr-eval`
- `scxml.ts` - exports a `FiniteStateMachine` as SCXML (W3C standard); events use dot-notation, e.g. `input.recv_SYN`
- `deadlock.ts` / `deadlockDetectorBFS.ts` - BFS-based deadlock detection over the EFSM state space
- `validation.ts` - structural validation before analysis runs (e.g. missing initial state, disconnected transitions)
- `variableGenerator.ts` - generates EFSM variable state combinations used during analysis
