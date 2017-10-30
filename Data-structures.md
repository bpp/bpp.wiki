Here we describe the various data structures used in BPP. These include the following

* [Species tree](https://github.com/xflouris/bpp/wiki/Data-structures#species-tree)
* [Gene tree](https://github.com/xflouris/bpp/wiki/Data-structures#gene-tree)

## Species tree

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