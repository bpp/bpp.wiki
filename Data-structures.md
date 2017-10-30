Here we describe the various data structures used in BPP. These include the following

* [Species tree](https://github.com/xflouris/bpp/wiki/Data-structures#species-tree)
* [Gene tree](https://github.com/xflouris/bpp/wiki/Data-structures#gene-tree)

## Species tree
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

  long * bitmask;

  unsigned int node_index;      /* index of current node in stree_t nodes array */
} snode_t;
```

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
} stree_t;
```

## Gene tree

```C
typedef struct gnode_s
{
  char * label;                        /* node label */
  double length;                       /* length of branch between node and its parent */
  double time;                         /* node age */
  double old_time;                     /* storage space for old time */
  struct gnode_s * left;               /* pointer to left child node */
  struct gnode_s * right;              /* pointer to right child node */
  struct gnode_s * parent;             /* pointer to parent node */
  unsigned int leaves;                 /* number of tips (leaf nodes) in current subtree */

  void * data;                         /* arbitrary data (currently not used) */

  snode_t * pop;                       /* pointer to species population (species tree node) */
  snode_t * old_pop;                   /* storage space for old pop */

  
  dlist_item_t * event;                /* pointer to the dlist item this node is wrapped into */

  unsigned int node_index;             /* index of current node in gtree_t nodes array */
  unsigned int clv_valid;              /* flag whether CLV needs update (currently not used) */

  unsigned int clv_index;              /* index of CLV buffer associated with current node */
  int scaler_index;                    /* index of CLV scaler associated with current node */
  unsigned int pmatrix_index;          /* index of transition probability matrix associated with current branch length */

  int mark;                            /* bitmask for indicating node attributes */

} gnode_t;
```