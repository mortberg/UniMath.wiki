# To do

* definition of colimits - via cocones, i.e. as dualization of limits/cones?
* colimits in HSET (see formula here: http://math.stackexchange.com/questions/567994/what-really-is-a-colimit-of-sets)
* a set is the colimit of its finite subsets (see https://github.com/UniMath/UniMath/issues/139)
* finitary functors (https://github.com/UniMath/UniMath/issues/140)


# Plan (2015-10-09)

* Adapt colimits in HSET to new definition of colimits
* Given "G : functor C C" and a F-coalgebra (X,f : X -> F x), define the diagram:

        f        Ff          F^2f
    X ----> F X ----> F^2 X ------> ...

  There are different possible approaches:
    - Manually.
    - Build as a functor from the indexing category. Either use N and m<=n, or N and only n<=Sn.


# Lambda calculus example:

Lam(F) := Id + F * F + F o option

1 is initial in [SET,SET] (ie X |-> {})

This gives:

Lam(1) = Id + 0 + 0 = Id
Lam(Id) = Id + Id * Id + option
...

The intuition is that 

Lam^1(1)   <=>   trees of height <= 1
Lam^2(1)   <=>   trees of height <= 2
...

The construction of colimits in SET mods out Lam^1(1) from Lam^2(1), etc. 