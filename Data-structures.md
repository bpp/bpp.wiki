Here we describe the various data structures used in BPP. These include the following

* [Species tree](https://github.com/xflouris/bpp/wiki/Data-structures#species-tree)
* [Gene tree](https://github.com/xflouris/bpp/wiki/Data-structures#gene-tree)

## Species tree

The species tree is represented by two data structures: `stree_t` and `snode_t`. The first one is a structure encapsulating all components/properties of a rooted species tree, while the second one, represents the properties of a particular node.

### Species tree structure `stree_t`

* number of tip nodes (`tip_count`)
* number of inner nodes (`inner_count`)
* number of edges (`edge_count`)
* number of loci (`locus_count`)
* `root_age`   (TODO: Rename this to root distance). Equivalent to `sptree.roottau` in bpp 3.4.
* array of tip and inner node structures comprising the tree (`nodes`)
* `root` pointer to the node structure corresponding to the root
* Table of zeroes and ones, representing ancestry relation between populations (`pptable`). 

Assume `stree` is an instance of `stree_t`. `stree->nodes` is an array of `stree->tip_count + stree->inner_count` elements. The first `tip_count` elements are the tip nodes, and the next `inner_count` elements are inner nodes. The `root` points to the node that is the root. The contents of the `nodes` array remain **unchanged** throughout the run. Ofcourse, the relations between the nodes will change (more info in the next section describing `snode_t`) but the pointers in `nodes` remain intact (e.g. no swapping of pointers is ever done). As the node pointer locations are constant in `stree->nodes` throughout the run of the program, there is no guarantee about the order of nodes regarding to a current species tree topology (e.g. postorder or preorder); the only guarantee is the first `tip_count` nodes are tips.

Regarding the ancestry relation table; if `pptable[i][j]==1` then node `stree->nodes[j]` is an ancestor of node `stree->nodes[i]`.

Below is a description of the `stree_t` structure.

```C
typedef struct stree_s
{
  unsigned int tip_count;              /* number of tip (leaf) nodes */
  unsigned int inner_count;            /* number of inner nodes */
  unsigned int edge_count;             /* number of edges */

  unsigned int locus_count;            /* number of loci */
  double root_age;                     /* root age */

  snode_t ** nodes;                    /* array of species tree nodes (immutable) */
  snode_t * root;                      /* pointer to the root node (updated) */
  int ** pptable;                      /* population table */

  /* no-theta related variables */
  double notheta_logpr;                /* precomputed MSC density over all loci */
  double notheta_old_logpr             /* storage space for rollback */
  double notheta_hfactor;              /* precomputed heredity term over all loci */
  double notheta_sfactor;              /* sum of per-locus (sequences-1)*sqrt(2) */
} stree_t;
```

### Species tree node structure `snode_t`

Assume `snode` is an instance of `snode_t`. Some of the important attributes include:

* Node label (`snode->label`)
* pointer to left child node (`snode->left`)
* pointer to right child node (`snode->right`)
* pointer to parent node (`snode->parent`)
* population size times mutation rate (`theta`)
* divergence time (age times evol rate) (`tau`)
* `old_tau` is temporary space for storing `tau` during proposals before proposing new value.
* `old_theta` is temporary space for storing `theta` during proposals before proposing new value.
* number of leaves in subtree rooted at `node` (`node->leaves`)
* Array storing per-locus number of gene node leaves in current subtree rooted at `node` (`node->gene_leaves`)
* bitmask indicating node attributes (`node->mark`)

All remaining attributes are listed below, in the description of `snode_t`.
```C
typedef struct snode_s
{
  char * label;                 /* node label */
  double length;                /* length of branch between node and its parent */
  double theta;                 /* population size */
  double tau;                   /* divergence time */
  double old_tau;               /* storage space for old value of tau */
  double old_theta;             /* storage space for old value of theta */
  struct snode_s * left;        /* pointer to left child node */
  struct snode_s * right;       /* pointer to right child node */
  struct snode_s * parent;      /* pointer to parent node */
  unsigned int leaves;          /* number of tips (leaf nodes) in current subtree */
  unsigned int * gene_leaves;   /* per-locus number of gene node leaves in current subtree */
  int mark;                     /* bitmask for indicating node attributes */

  void * data;                  /* arbitrary data (currently not used) */

  double support;               /* clade support when delimiting species */

  double weight;                /* branch weight when inferring species tree */

  dlist_t ** event;             /* per-locus list of coalescent events (gene tree inner nodes) */
  int * event_count;            /* per-locus number of coalescent events */

  int * seqin_count;            /* number of lineages coming in the population */
  double * logpr_contrib;       /* MSC density contribution from current species tree node */.
  double * old_logpr_contrib;   /* storage space for old logpr_contrib */
  
  unsigned long * bitmask;      /* bitvector representing bipartition for current subtree (when summarizing) */ 
  unsigned int node_index;      /* index of current node in stree_t nodes array */
  unsigned int diploid;         /* for tip nodes indicates whether we have diploid sequences (0 or 1) */
  long has_theta;               /* indicates whether node has a theta parameter (0 or 1) */

  /* no-theta related variables */
  double * t2h;                       /* per-locus precomputed t2h */
  double * old_t2h;                   /* storage space for rollback */
  double t2h_sum;                     /* t2h sum over all loci */
  long event_count_sum;               /* sum of coalescent events count over all loci */
  double notheta_logpr_contrib;       /* MSC density contribution from current node */
  double notheta_old_logpr_contrib;   /* storage space for rollback */
} snode_t;
```

## Gene tree

Similarly to `stree_t`, we have an encapsulating tree structure for gene trees called `gtree_t`. Assume `gtree` is an instance of `gtree_t`.

```C
typedef struct gtree_s
{
  unsigned int tip_count;     /* number of tip nodes */
  unsigned int inner_count;   /* number of inner nodes */
  unsigned int edge_count;    /* number of edges */

  gnode_t ** nodes;           /* array of species tree nodes (immutable) */
  gnode_t * root;             /* pointer to root node (updated) */

  /* auxiliary space for traversals */
  double logl;                /* log-L of current gene tree */
  double logpr;               /* MSC density of current gene tree */
  double old_logpr;           /* store MSC density before proposing new parameter values for gene tree */               
  double old_logl;            /* store log-L before proposing new parameter values for gene tree */

} gtree_t;
```

Again, contents of the nodes array remain **unchanged** throughout the run. The relations (parent<->child) among nodes will eventually change but the pointers in `nodes` array remain intact (e.g. no swapping of pointers is ever done). As the node pointer locations are constant in `gtree->nodes` throughout the run of the program, there is no connection between the order of nodes in `nodes` and the current gene tree topology (e.g. postorder or preorder); the only guarantee is that the first `tip_count` nodes are tips.

Below you can find the description of the `gnode_t` structure reprenting nodes of the gene tree.

```C
typedef struct gnode_s
{
  char * label;                /* node label */
  double length;               /* length of branch between node and its parent */
  double time;                 /* node age */
  double old_time;             /* storage space for old time */
  struct gnode_s * left;       /* pointer to left child node */
  struct gnode_s * right;      /* pointer to right child node */
  struct gnode_s * parent;     /* pointer to parent node */
  unsigned int leaves;         /* number of tips (leaf nodes) in current subtree */

  void * data;                 /* arbitrary data (currently not used) */

  snode_t * pop;               /* pointer to species population (species tree node) */
  snode_t * old_pop;           /* storage space for old pop */

  
  dlist_item_t * event;        /* pointer to the dlist item this node is wrapped into */

  unsigned int node_index;     /* index of current node in gtree_t nodes array */
  unsigned int clv_valid;      /* flag whether CLV needs update (currently not used) */

  unsigned int clv_index;      /* index of CLV buffer associated with current node */
  int scaler_index;            /* index of CLV scaler associated with current node */
  unsigned int pmatrix_index;  /* index of pmatrix associated with current branch length */

  int mark;                    /* bitmask for indicating node attributes */

} gnode_t;
```

Assume an instance `gnode` of `gnode_t`. Each such node has a property `gnode->pop` which is a pointer to the species tree node in which the coalescent event described by `gnode` occurs. `gnode->event` is a pointer to the `dlist_item_t`-wrapped `gnode` (i.e. current node, itself, wrapped), which is essentially an item in a doubly-linked list in the corresponding species tree node (e.g. `gnode->pop->event[k]` where `k` is the index of the gene-tree/locus `gnode` belongs to), and which (i.e. `gnode->pop->event`) is a list of all coalescent events occuring in `pop` for each gene-tree/locus. We need this double book-keeping (i.e. list of entries in species node and also back-pointing from gene tree node) in order to be able to quickly remove (in constant-time) a coalescent event (i.e. gene tree node) from the event list in case `gnode` is moved to a different population. In other words, if we decide to move `gnode` into a different population, we would have to go through the `gnode->pop->event[k]` list sequentially from start to end in order to find which element in the list is representing `gnode` and remove it. Instead, we directly have the pointer to that element in `gnode->event`, and so we remove it in constant-time.

