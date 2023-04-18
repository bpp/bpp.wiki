Below are data structures and variables introduced for the **Isolation-with-Migration** model. The following acronyms are used:
* **FIT** (forward-in-time)
* **BIT** (backwards-in-time)

### Structures for representing migration events on gene trees

`migevent_t` holds the information of a single migration event, and `miginfo_t` is a wrapper structure within the gene tree node that holds the migration events occuring on a single gene tree branch.

```C
typedef struct migevent_s
{
  double time;             /* migration time */
  double old_time;         /* space for storing old time during proposals */
  snode_t * source;        /* source population (BIT) */
  snode_t * target;        /* target population (BIT) */

  dlist_item_t * di_src;   /* pointer to the dlist_item_t within the source population's doubly-linked list */
  dlist_item_t * di_tgt;   /* pointer to the dlist_item_t within the target population's doubly-linked list */
} migevent_t;

typedef struct miginfo_s
{
  long alloc_size;         /* allocated size of time,old_time,source,target arrays */
  long count;              /* number of elements in time,old_time,source,target */

  migevent_t * me;
} miginfo_t;
```

`count` is the number of migration events on the given gene tree branch/lineage.

All functions operating on the `miginfo_t` structure such as adding and deleting records are located in `miginfo.c`. To minimize the number of allocs/deallocs, we use a default initial size of `alloc_initial = 128` records, which is extended by `alloc_extend = 128` (in `miginfo.c`) when necessary.

The `migbuffer_t` structure stores information about a population's time segments.

```C
typedef struct migbuffer_s
{
  double time;        /* time of time segment's end */
  long type;          /* type of event */
  double * mrsum;     /* sum of migration rates for current time segment (array is of size active_count) */
  long active_count;  /* number of active elements (1 or nloci) -- e.g. nloci if we have variable migration rates */
} migbuffer_t;
```

`migbuffer_t` is used in two scenarios:

1. For calculating the gene tree density given the species tree in function `gtree_update_logprob_contrib_mig(...)`. In this case `time` holds the time of an event, and `type` holds the type of the event which is specified using four values: `EVENT_COAL` (coalescent event), `EVENT_TAU` (species divergence time), `EVENT_MIG_SOURCE` (migration event in source population, BIT) and `EVENT_MIG_TARGET` (migration event in target population, BIT). Variable `mrsum` is not used in this case. The first record/entry for population `snode` is: `time = snode->tau` and `type = EVENT_TAU`.

2. It is also used for storing the **total rate of migration** (BIT) of each time segments of a population (species tree node).
In this case, `type` is always `EVENT_TAU`, and `time` holds the **end time** of the time segment. Thus `snode->tau` does not appear in `migbuffer_t` for `snode`. `mrsum` holds the sum of migration rates from all populations leading to the given time segment.

**Important:** When calculating the gene tree density (Point 1), `EVENT_MIG_SOURCE` and `EVENT_MIG_TARGET` are assumed **backwards-in-time**. That is, the number of lineages increases by 1 when `EVENT_MIG_TARGET` occurs, and decreased by 1 in the case of `EVENT_MIG_SOURCE`.

### Global variables

| Variable               | Type        | Description                                                                      |
| ---------------------- | ----------- | -------------------------------------------------------------------------------- |
| `opt_migration_matrix` | `double **` | Element [*i*,*j*] holds the migration rate from pop *i* to pop *j*                   |
| `opt_migration_events` | `double **` | Element [*i*,*j*] holds the number of migration events from pop *i* to pop *j* (FIT). **Used in simulation option only.** |
| `opt_migration`        | `long`      | number of migration 'bands' on the species tree (if 0, IM model is not used)     |
| `opt_migration_labels` | `char **`   | Array of labels (tip and inner nodes) for defining the migration rate matrix. **Used in simulation option only.** |
| `opt_mig_alpha`        | `double`    | alpha value for the migration rate gamma prior |
| `opt_mig_beta`         | `double`    | beta value for the migration rate gamma prior  |
| `opt_mig_bitmatrix`    | `long **`   | Matrix of bits (0s and 1s) where element [*i*,*j*] indicates whether there is migration from pop *i* to pop *j* |
| `opt_mig_source`       | `char **`   | Array of size `opt_migration` containing the source populations for the user defined migration bands in the control file (FIT) |
| `opt_mig_target`       | `char **`   | Array of size `opt_migration` containing the target populations for the user defined migration bands in the control file (FIT) |

### Additional variables on gene tree and nodes
#### Gene tree (`gtree_t`)
| Variable       | Type         | Description                                                                           |
| -------------- | ------------ | ------------------------------------------------------------------------------------- |
| `migcount`     | `long **`    | Element [*i*,*j*] holds the number of migration events from pop *i* to pop *j* (FIT)  |
| `migpops`      | `snode_t **` | Temporary array of size tip_nodes+inner_nodes used when finding source populations    |

#### Gene tree nodes (`gnode_t`)
Each gene tree node has the additional `miginfo_t * mi` structure that stores the migration events on the corresponding branch.


### Additional variables on species tree and nodes
#### Species tree (`stree_t`)
We have the additional variable `miginfo_t ** mi_tbuffer` of size `opt_threads` elements. Each element is an initialized `miginfo_t *` structure (one per thread).
It represents temporary space for each thread and is used when pruning a gene tree lineage during the gene tree simulation (SPR replacement) routine.
Before pruning a gene lineage, we **swap** its `miginfo_t` pointer with the corresponding thread's `mi_tbuffer` element. We use the new (swapped) `migingo_t *` element for simulating the new migration events. If the move is rejected, we swap again the `miginfo_t *` pointers from the `mi_tbuffer`.

We also have the matrix `long ** migcount_sum` that keeps track of the number of migrations across loci for each pair of populations.

#### Species tree nodes (`snode_t`)
| Variable               | Type            | Description                                                                                 |
| ---------------------- | --------------- | ------------------------------------------------------------------------------------------- |
| `migevent_count`       | `long *`        | Per locus number of migration events involved with population (both as source and target)   |
| `migbuffer`            | `migbuffer_t *` | Stores the **total rate of migration** for each time segment of the population (see point 2 above) |
| `mb_count`             | `long`          | Number of time segments in population, i.e. number of entris in `migbuffer`                 |
| `di_src`               | `dlist_t **`    | Per locus doubly-linked list where each `dlist_item_t`'s `data` element contains a pointer to a migration event with `snode_t` as the source population |
| `di_tgt`               | `dlist_t **`    | Per locus doubly-linked list where each `dlist_item_t`'s `data` element contains a pointer to a migration event (`migevent_t *`) with `snode_t` as the target population |

### Integrating out theta parameters

We derived the equations for calculating the gene tree density when thetas are integrated out. However, the simulation move that
changes the gene tree structure and the number of migration events using coalescent simulation requires the theta values.

The necessary data structures in case we want to integrated thetas out in the future are:
| Variable                 | Type            | Description                                                                                 |
| ------------------------ | --------------- | ------------------------------------------------------------------------------------------- |
| `notheta_mcpopsum`       | `long`          | Holds the number of migrations from any population to the current population across all loci. One variable per `snode_t`.  |
| `notheta_mcsum`          | `long **`       | Matrix holding the number of migrations from population *s* to *j* across all loci. Allocated in `stree_t`. |
| `notheta_mcsum_per_locus`| `long *`        | Total number of migrations at a locus. Allocated as an array on `stree_t`.                 |

We update those structures at the points in code where matrix `migcount` (number of migrations between any two populations at a locus) is updated.
We also need to update the `stree->hfactor` and `stree->sfactor` variables as an extra term (4/h<sub>i</sub>) raised on the power `stree->notheta_mcsum_per_locus[i]` is included for each locus.