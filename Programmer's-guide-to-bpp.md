Here, you can get a brief description and documentation of the various structures used in implementing bpp.

### Example run with valgrind

```bash
valgrind --leak-check=full ./bpp --stree_file ../test/frogs.newick --output_file out --msa_file ../test/frogs.txt --map_file ../test/frogs.Imap.txt --thetaprior 3,0.004 --tauprior 3,0.002
```