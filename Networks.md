The [dev branch](https://github.com/bpp/bpp/tree/dev) implements a new method for inferring the timing, direction and intensity of admixture (hybridization) among species, including newly formed hybrid species (manuscript, draft).

Hybridization events are incorporated in BPP with the use of phylogenetic networks.

Models 1a,b,c use the same newick notation as follows:

```
((A,(C)H)S,(H,B)T)R;
```

To specify the genetic contribution parameters (&gamma;'s), we annotate the hybridization nodes with the **gamma** tag. Note that, the label of a hybridization node appears twice in the newick notation, each time with a different parent, to denote the two parents. Depending on where we place the annotation, the tag defines the genetic contribution coming from the corresponding parent node.

```
((A,(C)H[&gamma=0.3])S,(H,B)T)R;
```

The example indicates that we have a &gamma;=0.3 from S&rarr;H and 1-&gamma;=0.7 from T&rarr;H. Note, the genetic contribution from the other parent is calculated automatically as 1-&gamma;. It is valid to specify the genetic contribution for both parents, however they must add up to 1. For example,

```
((A,(C)H[&gamma=0.3])S,(H[&gamma=0.7],B)T)R;
```
is also a perfectly valid, although unnecessarily complicated, input.

The above notations if kept as they are, reflect the model in figure 1c, where the three nodes S,H and T share the same &tau; parameter. To specify a free &tau; parameter for a particular node, we use the **tau-parent** tag with a value of **yes** or **no** in the same way we specify the &gamma; parameter. The following examples illustrate all possible combinations for models in figure 1a and 1b.

The following corresponds to model in Figure 1a  (each of the parents S and T have one free parameter):
```
((A,(C)H[&gamma=0.3,tau-parent=yes])S,(H[&gamma=0.7,tau-parent=yes],B)T)R;
```

In the following, only parent S and node H have a free parameter (figure 1b):
```
((A,(C)H[&gamma=0.3])S,(H[&gamma=0.7,tau-parent=yes],B)T)R;
```

In the last example,  only parent T and node H have a free parameter (figure 1b):
```
((A,(C)H[&gamma=0.3,tau-parent=yes])S,(H[&gamma=0.7],B)T)R;
```

Note that, not specifying the tau-parameter, is equivalent to specifying **tau-parent=no**. For instance, the last example can be written also as:
```
((A,(C)H[&gamma=0.3,tau-parent=yes])S,(H[&gamma=0.7,tau-parent=no],B)T)R;
```

