# Behavior Modeling - Colored Petri Nets

Protocols can have one or more Colored Petri Nets attached, used to model concurrent protocol behavior with typed tokens.

## Color Sets

Four types are supported:
- `unit` - single anonymous token (equivalent to a plain P/T net place)
- `bool` - true or false
- `int` - bounded integer; requires `intMin` and `intMax`
- `enum` - finite set of named values; requires `enumValues`

See [ColorSet](Front-end#colorset) model.

## Markings and Inscriptions

Place markings and arc inscriptions are multiset expression strings, e.g. `1`CONNECT ++ 2`ACK`. An empty string means the place starts empty.

## Utilities

- `tokenEvaluator.ts` - evaluates arc inscriptions and guard expressions against a given marking
- `stateSpace.ts` + `stateSpace.worker.ts` - state-space exploration; runs in a Web Worker and posts back `CPNVerificationResults`
- `properties.ts` - boundedness check over the explored state space
- `pnml.ts` - exports a CPN as HL-PNML (ISO 15909-2)
- `cpntools.ts` - exports a CPN as CPNpy

## Property Verification

The in-browser verification checks four properties, results stored in `CPNVerificationResults`:

- **Reachability** - whether a target marking is reachable from the initial marking
- **Deadlock-freedom** - whether any state exists where no transition can fire
- **Boundedness** - maximum token count per place across all reachable markings
- **Liveness** - whether each transition can fire in at least one reachable marking
