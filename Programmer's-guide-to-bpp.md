Here, you can get a brief description and documentation of the various structures used in implementing bpp.

* [Data structures](https://github.com/xflouris/bpp/wiki/Data-structures)
  * [Species tree](https://github.com/xflouris/bpp/wiki/Data-structures#species-tree)
  * [Gene tree](https://github.com/xflouris/bpp/wiki/Data-structures#gene-tree)
* [Methods description](https://github.com/xflouris/bpp/wiki/Methods-description)
  * [01 - Inference of species tree when assignments specified by user](https://github.com/xflouris/bpp/wiki/Methods-description#01---inference-of-species-tree-when-assignments-specified-by-user)
### Example run with valgrind

```bash
valgrind --leak-check=full ./bpp --stree_file ../test/frogs.newick --output_file out --msa_file ../test/frogs.txt --map_file ../test/frogs.Imap.txt --thetaprior 3,0.004 --tauprior 3,0.002
```
