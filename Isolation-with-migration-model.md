Below are the data structures and new variables introduced for the isolation with migration option. The following acronyms are used:
* FIT (forward-in-time)
* BIT (backwards-in-time)

### Structures for representing migration events on gene trees

`miginfo_t` holds the migration events on a single gene tree branch.

```C
typedef struct miginfo_s
{
  long alloc_size;               /* allocated size of time/old_time/source/target arrays */

  long count;                    /* number of elements in time/old_time/source/target */
  double * time;                 /* array of migration times */
  double * old_time;             /* space for storing old time during proposals */
  snode_t ** source;             /* source population (BIT) */
  snode_t ** target;             /* target population (BIT) */
} miginfo_t;
```

`count` represents the number of migrations occuring on the given gene tree branch/lineage.

All functions working with the `miginfo_t` structure, such as adding and deleting records, are located in `miginfo.c`. To minimize the number of allocs/deallocs we use a default initial size of `alloc_initial = 128`, which is extended by `alloc_extend = 128` (in `miginfo.c`) when necessary.

Another structure is `migbuffer_t` which stores information about a population's time segments.

```C
typedef struct migbuffer_s
{
  double time;        /* time of time segment's end */
  long type;          /* type of event */
  double mrsum;       /* sum of migration rates for current segment */
} migbuffer_t;
```

`migbuffer_t` is used in two scenarios.

It is used for calculating the gene tree density given the species tree in function `gtree_update_logprob_contrib_mig(...)`. In this case the `time` hold the time of an event, and `type` holds one of four values: `EVENT_COAL`, `EVENT_TAU`, `EVENT_MIG_SOURCE` and `EVENT_MIG_TARGET`. `mrsum` is ignored. The first entry is: `time = snode->tau` and `type = EVENT_TAU`.

It is also used for precomputing and storing the total rate of migration (BIT) of the time segments of each population (species tree nodes).
In that case, `type` is always `EVENT_TAU`, and `time` holds the **end time** of the time segment. Thus `snode->tau` does not appear in `migbuffer_t` for `snode`.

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