---
title: arithmetic
area: computation
rigor: village
---

The village of Finite State Machines (FSMs) seeks to build machines that can automate problem solving as simply and reliably as possible. They view all solutions as being made up of

- States
- Transitions

A machine is in a single state at all times, and responds to inputs via transition to another state. While simple, these machines can reliably model many problems, including my cat:

```mermaid
stateDiagram-v2
    direction LR

    sleeping
    eating
    tornado

    sleeping --> eating : Fill Food Bowl
    eating   --> tornado : Empty Food Bowl
    tornado  --> sleeping : 10 Minutes
```

Because finite state machines do have to enumerate exactly how many states there are up front, they are unable to count arbitrarily high. As such, they can only have "variables" when every possible state of parameter is known, and transitions can be identified.

This makes FSMs unsuitable for general purpose programming and problem solving, but the local economy thrives off machining solutions to problems that must be reliably and provably solved (typically where safety or finance is involved). Often times, the engineers in this village work on proving out the parts of the problem that must be solved perfectly, and work with foreigners that can more efficiently (but less reliably) solve the remainder.