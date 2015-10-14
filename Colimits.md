# To do

* definition of colimits - via cocones, i.e. as dualization of limits/cones?
* colimits in HSET (see formula here: http://math.stackexchange.com/questions/567994/what-really-is-a-colimit-of-sets)
* a set is the colimit of its finite subsets (see https://github.com/UniMath/UniMath/issues/139)
* finitary functors (https://github.com/UniMath/UniMath/issues/140)


# Plan (2015-10-09)

* Adapt colimits in HSET to new definition of colimits
* Given "G : functor C C" and a F-coalgebra (X,f : X -> F x), define the diagram/chain:

    X --f--> F X --Ff--> F^2 X ---F^2f---> ...

  There are different possible approaches:
    - Manually.
    - Build as a functor from the indexing category. Either use N and m<=n, or N and only n<=Sn.

* Main theorem: Prove that for a "good" functor F the colimit of the chain 

     0 --> F0 --> F^2 0 --> ...

  is the initial algebra of F.
  For a proof of this fact, see
  *   http://ncatlab.org/nlab/show/initial+algebra+of+an+endofunctor
  *   http://ncatlab.org/nlab/show/terminal+coalgebra+for+an+endofunctor
  *   https://www.tu-braunschweig.de/Medien-DB/iti/survey_full.pdf (Theorem 2.1.9)
  *   http://www.math.vanderbilt.edu/~tacl2013/coursematerials/TACLconstruction.pdf (page 11)


* Prove "shifting" theorem of chains. Intuition the information at stage n is contained in stage n+1. (Lemma 12 in "Non-wellfounded trees in HoTT").

* Prove that any binding signature is given by a "good" functor, ie polynomial functors are "good". 

* Prove Lambek's lemma?

# Lambda calculus example:

Lam(F) := Id + F * F + F o option

0 is initial in [SET,SET] (ie X |-> {})

This gives:

Lam(0) = Id + 0 + 0 = Id
Lam(Id) = Id + Id * Id + option
...

The intuition is that 

Lam^1(1)   <=>   trees of height <= 1
Lam^2(1)   <=>   trees of height <= 2
...

The construction of colimits in SET mods out Lam^1(1) from Lam^2(1), etc. 