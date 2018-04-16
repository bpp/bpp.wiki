The MCMC algorithm involves several proposal steps, each of which updates some parameters in the Markov chain.

Some notation used in the description:

* **t<sub>u</sub>** is the age of gene tree node **u**.
* **&tau;<sub>u</sub>** is the divergence time of species tree node **u**.
* **p(u)** is the parent node of node **u** (either species or gene tree)
* **s(u)** denotes the species (species tree node) in which coalescent event (gene tree node) **u** occurs.


**Step 1. Updating the coalescent times at internal nodes in a gene tree G<sub>i</sub>**



1. For each inner node **u** in **G<sub>i</sub>** do:
    1.   Let **v** and **w** be the two children nodes of **u**
    2.   Let **&sigma;=mrca(s(v),s(w))** be the most recent common ancestor of **s(v)** and **s(w)**.
    3. Compute the lower (**a**) and upper (**b**) bound of the interval (**a**,**b**) from which we will propose the new age of **u**
        * **a** = _max_(**t<sub>v</sub>**,**t<sub>w</sub>**)
        * **b** = **t<sub>p</sub>**
    4. **t<sup>*</sup>** = reflect **t<sub>u</sub>** + **c**&times;**r** into (**a**,**b**), where **c** is a finetune parameter and **r** a random number between (0,1).
    5. **&sigma;<sup>*</sup>** = youngest ancestral population of **&sigma;** (including **&sigma;**) with **&tau;<sub>p(&sigma;<sup>*</sup>)</sub>** > **t<sub>u</sub><sup>*</sup>**.
    6. If no such **&sigma;<sup>*</sup>** exists, then **&sigma;<sup>*</sup>** is set to the species tree root.
