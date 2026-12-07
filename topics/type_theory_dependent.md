---
title: dependent type theory
area: logic
rigor: city
---

The city of dependent type theory is relatively new. It's distinct culture stems from its role as a melting pot as more and more people from other fields have moved here to study in the college of machine verification. Dependent type theory has the same primitives and world view as simple type theory, except that it's constitution preserves the ability for values and types to freely mix as a fundamental right.

Notation-wise, this gives the local language two additional symbols:
- $\Pi (a : A) \rightarrow B$ is a function that takes a value $a$ of type $A$ and returns a type
- $\Sigma A, A \rightarrow B$ is a pair of elements where the type of the second elemment ($B$) is allowed to depend on the value of ($A$)

Additionally, it means that structure definitions in dependent languages can themselves take a parameter.

For example, sugar gliders are social creatures, and should never be kept in isolation. In a simply typed language, we might model this as

```
function play(pets : List SugarGlider)
{
    if (pets.length < 2) throw SadCreatureException
    ...
}

function sleep(pets : List SugarGlider)
{
    if (pets.length < 2) throw SadCreatureException
    ...
}
```

However, this adds complexity to the code, because everywhere `play` or `sleep` is referenced may fail. It also performs the safety check every call, even when the given list is already known to be safe.

Instead, in dependent type theory, we can move all the complexity to the type system. This lets our `play` and `sleep` functions take evidence that the check would pass if they call it, making them infallable and thus simpler:

```
function safety_check (pets : List SugarGlider)
{
    if (pets.length < 2) return false
    return true
}

let safe_pets = Σ (p : List SugarGlider), safety_check p = true

funciton play  (pets : safe_pets) { ... }
function sleep (pets : safe_pets) { ... }
```

Again, because dependent type theory lets values and types freely mix, `safety_check` can appear both as a value in an if-statement (where it gets executed) or as the type of an argument (that asserts it would evaluate to a particular value if it was hypothetically run). `safe_pets` then represents a pair of pets and proof that `safety_check` is true for _that specific_ set of pets. Because the type of the second element in the pair depends on the value of the first, it's a dependent pair $\Sigma$.

## Curry Howard Isomorphism

The Curry-Howard isomorphism states that programs and proofs are two interpretations of the same thing. The starting point is the assumption that a type that is "real" or "inhabited" by a value is True, and a type that cannot be materialized is "uninhabited" or False. This is the basis of "[Propositions](./logic_zero_order.html) as Types".

This then leads to variables having dual interpretations:

```
let a : number = 1
```

Reads as "the name `a` is `number` of value `1`" in a programming context, but it's also valid to read it as "`a` is a proof that `number`s are real, by the evidence of `1`". More generally, variables prove that their type is true, evidenced by their definition.

Functions also have a dual interpretation:

```
function get_fur (s : SugarGlider) -> Fur
{
    return s.body.material
}
```

Reads as "`get_fur` takes an `s` that is a `SugarGlider` and yields a `Fur` by selecting `s`'s body's material. As a proof though, it asserts that "When `SugarGlider`s are real, then `Fur` is real, by evidence of `s`'s body's material.

## The Halting Problem

Unfortunately, dependent type theory makes [the halting problem](./problem_halting.html) even worse. Typically, it (roughly) asserts that you cannot judge if any program will eventually complete when run.

Because dependently typed programs can run other programs as part of the type system, this lifts the entire problem to mean that you cannot judge if any program will eventually compile.

As such, most (all?) dependently typed languages require dependent functions to prove that they do terminate.

---

<details markdown="1">
<summary><em>In <a href="/mapth/appendix/mathlib.html">Mathblib</a>...</em></summary>

Mathlib is written in Lean4, a dependently typed language. All functions are allowed to appear in value or type positions, and dependent pairs are implemented with the [Sigma type](https://lean-lang.org/doc/reference/latest/Basic-Types/Tuples/#sigma-types)

</details>
s