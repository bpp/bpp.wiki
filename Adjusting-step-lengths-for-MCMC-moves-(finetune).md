You can use the automatic adjustment of the [finetune option](https://github.com/bpp/bpp/wiki/Control-file-options-reference#finetune) (MCMC step lengths), which
appears to be reliable, but make sure that the acceptance proportions are neither too small nor
too large. Below are notes for manual adjustments of the step lengths. Automatic adjustment is often used to generate good step lengths which are then copied into the control file, such that the
next time the automatic procedure starts with already good step lengths.
Below are some notes about adjusting the step lengths manually (finetune = 0).

First note the following line in the control file ChenLi2001.bpp.ctl. Here finetune = 0 means
that MCMC step lengths will not be adjusted automatically, and they are used as given.

```
finetune = 0: .01 .02 .03 .04 .05 .01 .01         # auto (0 or 1): MCMC step lengths
```

There are seven finetune step lengths here. They are in a fixed order and always read by the
program even if the concerned proposal is not used. The first five of them are ε1, ε2, ε3, ε4, ε5,
described in [(Rannala and Yang, 2003)](http://www.genetics.org/content/164/4/1645.long). 

These are the step lengths used in the MCMC proposals that:
 1. change internal node ages in the gene tree,
 2. prune and regraft nodes in the gene tree, 
 3. update θs,
 4. update τs using the rubber-band algorithm, and
 5. implements the mixing step,
 6. change the locus rates or heredity multipliers, and 
 7. change the sequencing errors.

If the model assumes the same rate for all loci and does not use heredity multipliers, the 6th proposal step
is not used. If the model assumes no sequencing errors, the 7th step is not used.

The acceptance proportions for the first five proposals are always printed out on the screen, but
those for the 6th and 7th are printed out only if the concerned proposal is used in the model. In
the example above, only the first five proposals are used in the algorithm and we will change
the step lengths so that the acceptance proportions become close to 30%. If the acceptance
proportion is too small (say, <0.10)), decrease the corresponding finetune parameter. If the
acceptance proportion is too large (say, >0.80), increase the finetune parameter.