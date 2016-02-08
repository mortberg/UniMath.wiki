# To do

* Replace Coproduct_functor_precat in FunctorPointwiseCoproduct with the general result for colimits (and the same for FunctorPointwiseProduct once we have the theorem for limits).

* Finish list example. Define recursion and induction. Implement some operations (head, tail, ++...) and prove properties.

* Prove that any binding signature is given by a "good" functor, ie polynomial functors are "good". (see http://www.pps.univ-paris-diderot.fr/~metayer/PDF/fix.pdf)

* A set is the colimit of its finite subsets (see https://github.com/UniMath/UniMath/issues/139)

* Finitary functors (https://github.com/UniMath/UniMath/issues/140)

* Implement some examples from: http://kodu.ut.ee/~varmo/papers/thesis.pdf ?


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



# Done

* definition of colimits - via cocones, i.e. as dualization of limits/cones?
* colimits in HSET (see formula here: http://math.stackexchange.com/questions/567994/what-really-is-a-colimit-of-sets)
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

* Prove Lambek's lemma: http://www.cs.indiana.edu/cmcs/categories.pdf (a)

* Prove that HSET has limits: http://ncatlab.org/nlab/show/limits+and+colimits+by+example#limcoliminset (b)

* Define pullbacks+products+terminal as limits, and pushouts+coproducts+initial as colimits. (b)

* Get simple proofs that HSET has products, initial, coproducts and terminal. 
