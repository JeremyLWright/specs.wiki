# Reading Notes

- [DieHard Demo](https://youtu.be/XbObuLvcT7Q)

## 2021.03.06

Proposed by my friend, I started trying to use my Diehard specification as the basis for a new logic problem [The Goat, The Cabbage & the Wolf](PersonalSpecs-GoatCabbageWolf)

## 2021.03.08

Following links I found the [L∃∀N](http://leanprover.github.io/) community, and specifically the mathematician [Kevin Buzzard](http://wwwf.imperial.ac.uk/~buzzard/). Lean is a theorum proof assistant in the vein of Coq and Isabel. LEAN attempts to reduce all software down to axioms.

- Definition
    - Axiom
        - Lemma
            - Theorem

I'm curious how TLAPS interacts or differs from LEAN. 

There is an open source course: [Logic and Proof](https://leanprover.github.io/logic_and_proof/introduction.html)

## 2021.03.11

Implemented [Euclid's Algorithm](https://github.com/JeremyLWright/specs/blob/algorithm/max/algorithm/GCD/Euclid.tla). Ran full model, and checked for correctness and termination (without the presence of stuttering).

Tuples are defined with the << >>. These aren't "sets" as I thought originally.

> a temporal formula is a predicate on a behavior.

Thwo kinds of properties: Safety and Liveness.

1. If the algorithm terminates, then x = y = GCD(M,N). This is a safety property.
1. The algorithm terminates. This is a liveness property.

In this case correctness depends on both safety and liveness. 

Int is not enumerable (since it is infinite). Thus we override Int to be a range sane *for our specific purpose*. In this case, specific purpose means, within the scope of the given Model. We can define different models to attack different aspects of the specification. 

> Elegance of mathematics comes at a high price of execution efficiency. However, checking *all model behaviors* is better than checking *randomly choosen" implementation behavors. 

Here the *randomly choosen* stresses the nature of unit-testing and in the presence of a lack of full branch coverage, some behaviors are not evaluated. 

> For single process applications we only care about the answer and not what delineates a step.

[Chapter 10 - Proof Track](Chapter-10-Proof-Track) 


# Discussion 


# Follow-up (Homework)
