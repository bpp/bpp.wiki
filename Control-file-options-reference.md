### Control file options reference

[arch](https://github.com/bpp/bpp/wiki/Control-file-options-reference#arch) | [bayesfactorbeta](https://github.com/bpp/bpp/wiki/Control-file-options-reference#bayesfactorbeta) | [burnin](https://github.com/bpp/bpp/wiki/Control-file-options-reference#burnin) | [checkpoint](https://github.com/bpp/bpp/wiki/Control-file-options-reference#checkpoint) | [cleandata](https://github.com/bpp/bpp/wiki/Control-file-options-reference#cleandata) | [finetune](https://github.com/bpp/bpp/wiki/Control-file-options-reference#finetune) | [gammaprior](https://github.com/bpp/bpp/wiki/Control-file-options-reference#gammaprior) | [heredity](https://github.com/bpp/bpp/wiki/Control-file-options-reference#heredity) | [imapfile](https://github.com/bpp/bpp/wiki/Control-file-options-reference#imapfile) | [locusrate](https://github.com/bpp/bpp/wiki/Control-file-options-reference#locusrate) | [mcmcfile](https://github.com/bpp/bpp/wiki/Control-file-options-reference#mcmcfile) | [nloci](https://github.com/bpp/bpp/wiki/Control-file-options-reference#nloci) | [nsample](https://github.com/bpp/bpp/wiki/Control-file-options-reference#nsample) | [outfile](https://github.com/bpp/bpp/wiki/Control-file-options-reference#outfile) | [phase](https://github.com/bpp/bpp/wiki/Control-file-options-reference#phase) | [print](https://github.com/bpp/bpp/wiki/Control-file-options-reference#print) | [sampfreq](https://github.com/bpp/bpp/wiki/Control-file-options-reference#sampfreq) | [scaling](https://github.com/bpp/bpp/wiki/Control-file-options-reference#scaling) | [seed](https://github.com/bpp/bpp/wiki/Control-file-options-reference#seed) |  [seqfile](https://github.com/bpp/bpp/wiki/Control-file-options-reference#seqfile) | [sequenceerror](https://github.com/bpp/bpp/wiki/Control-file-options-reference#sequenceerror) | [speciesdelimitation](https://github.com/bpp/bpp/wiki/Control-file-options-reference#speciesdelimitation) | [speciesmodelprior](https://github.com/bpp/bpp/wiki/Control-file-options-reference#speciesmodelprior) | [speciestree](https://github.com/bpp/bpp/wiki/Control-file-options-reference#speciestree) | [species&tree](https://github.com/bpp/bpp/wiki/Control-file-options-reference#speciestree-1) | [tauprior](https://github.com/bpp/bpp/wiki/Control-file-options-reference#tauprior) | [thetaprior](https://github.com/bpp/bpp/wiki/Control-file-options-reference#thetaprior) | [usedata](https://github.com/bpp/bpp/wiki/Control-file-options-reference#usedata)

#### arch

```
arch = CPU | SSE | AVX | AVX2
```

Defines the [SIMD](https://en.wikipedia.org/wiki/Streaming_SIMD_Extensions) instruction set extension to be used for faster, vectorized computation of the conditional probabiltities. Supported extensions are [SSE-3](https://en.wikipedia.org/wiki/SSE3) (keyword `SSE`), [Advanced Vector Extensions](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions) (keyword `AVX`), [Advanced Vector Extensions 2](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions#Advanced_Vector_Extensions_2) (keyword `AVX2`) or no vectorized instruction set (keyword `CPU`). Please note that BPP automatically selects the **best** architecture that is available on your system, when this option is not specified. BPP will select the first instruction set found on your computer in the following order: AVX2, AVX, SSE, CPU. **Therefore, the recommended setting is not to define the `arch` option and let BPP select the best setting**. Specify it only if you wish to force a specific instruction set (e.g. a worse one), or if you wish to disable vectorization.

###### Example
> arch = AVX

#### bayesfactorbeta

```
bayesfactorbeta = FLOAT
```

Specifies the beta value when running BPP to sample from different power posterior distributions.

###### Example
> bayesfactorbeta = 0.122298

#### burnin

```
burnin = INTEGER
```

Defines the number of initial MCMC samples to be discarded by the programme. To allow BPP auto-adjust [step lengths](https://github.com/bpp/bpp/wiki/Control-file-options-reference#finetune), *burnin* must be set to at least 200.

###### Example
> burnin = 100000

#### checkpoint

```
checkpoint = INTEGER | INTEGER INTEGER
```
Instructs BPP to create a checkpoint file after a specified amount of MCMC iterations. The MCMC loop in BPP consists of N=[burnin](https://github.com/bpp/bpp/wiki/Control-file-options-reference#burnin) + [sampfreq](https://github.com/bpp/bpp/wiki/Control-file-options-reference#sampfreq)*[nsample](https://github.com/bpp/bpp/wiki/Control-file-options-reference#nsample) iterations, numbered as 1,2,...,N. There are two formats, where X,Y are whole numbers:
1. `checkpoint = X`
2. `checkpoint = X Y`

In the first format, a single checkpoint is created after X MCMC iterations (including [burnin](https://github.com/bpp/bpp/wiki/Control-file-options-reference#burnin)). In the second format, a checkpoint is created after X steps, and then additional checkpoints every Y steps. For example, if X=10000 and Y=10000, the first checkpoint is created at MCMC iteration 10000, and further checkpoints at iterations 20000, 30000, etc.

The checkpoint files will are named `OUTFILE.Z.chk`, where OUTFILE is the label specified for the [outfile](https://github.com/bpp/bpp/wiki/Control-file-options-reference#outfile) option, and Z is the number of the checkpoint file, starting from  and incrementing with every new checkpoint file.

To resume from a checkpoint file, use the `--resume` switch, i.e. `bpp --resume checkpoint-file.chk`.

###### Example
> checkpoint = 1000000 <br />
> checkpoint = 1000000 500000

The first example creates a single checkpoint file `OUTFILE.1.chk` after MCMC iteration 1000000. The second example creates the first checkpoint file called `OUTFILE.1.chk` after 1000000 MCMC iterations, and new checkpoint files every 500000 iterations, i.e. 1500000, 2000000 etc, named `OUTFILE.2.chk`, `OUTFILE.3.chk` etc.

#### cleandata

```
cleandata = 0 | 1
```

When reading the sequence alignment data, BPP will delete/ignore all sites containing at least one ambiguity (e.g. character states R,Y,S,W,K,M,B,D,H,V,N,-,?,X) if cleandata = 1.

###### Example
> cleandata = 0

> cleandata = 1

#### finetune

```
finetune = 0 : FLOAT-LIST | 1 : FLOAT-LIST
FLOAT-LIST = FLOAT | FLOAT-LIST
```

This is about the step lengths used in the proposals in the MCMC algorithm. The first  value before the colon, is a switch, with 0 meaning no automatic adjustments by the program and 1 meaning automatic adjustments by the program. Following the colon are the step lengths for the proposals used in the program. If you choose to let the program adjust the step lengths, [burnin](https://github.com/bpp/bpp/wiki/Control-file-options-reference#burnin) has to be greater than 200, the step lengths specified here will be the initial step lengths, and the program will try to adjust them using hte information collected during the burnin step. See also the notes about [manually adjusting finetune step lengths](https://github.com/bpp/bpp/wiki/Adjusting-step-lengths-for-MCMC-moves-(finetune)) which also describe the order of step length parameters
.
###### Example
> finetune = 0 : .01 .02 .03 .04 .05 .01 .01

> finetune = 1 : .01 .02 .03 .04 .05 .01 .01

#### gammaprior
#### heredity

```
heredity = 0 | 1 FLOAT FLOAT | 2 STRING
```
**heredity = 0** is the **default** and means that _&theta;_ is the same for all loci. **heredity = 1** or **2** specifies two models taht allow _&theta;_ to vary among loci, which may be useful for combined analysis of data from autosomal, mitochondrial, X and Y loci. With such mixed data, the effective population sizes are different among loci, so that a heredity multiplier [inheritance scalars, see (Hey and Nielsen, 2004)] should be applied. Other factors such as natural selection may also cause _&theta;_ to deviate from the nautral expectation. BPP implements two options for this. The first option (**heredity = 1 _&alpha;_ _&beta;_**) is to estimate the multipliers from the data, using a Gamma prior with parameters _&alpha;_ and _&beta;_. In the examples below, a gamma prior Gamma(4,4), with mean 4/4=1, is specified for the multiplier for each locus. The MCMC should then generate a posterior for the multiplier for each locus. The second option (**heredity = 2 _filename_**) is for the user to specify the multipliers in a file, and the multipliers will then be used as fixed constants in the MCMC run. The file simply contains as many numerical values as the number of loci, separated by spaces or line breaks.

**Note.** The effect of the locus-specific mutation rates and the locus-specific heredity multipliers are different. A locus rate is used to multiply all _&theta;_ s and _&tau;_ s for the locus, while a heredity multiplier is used to multiply all _&theta;_ parameters for the locus but not the _&tau;_ s. Nevertheless, those parameters are quite likely to be strongly correlated, especially when the species tree is small.
###### Example
> heredity = 0

> heredity = 1 4 4

> heredity = 2 heredity.txt

#### imapfile
#### locusrate

```
locusrate = 0 | 1 FLOAT | 2 STRING
```
**locusrate = 0** is the **default** and means that all loci have the same mutation rate. **locusrate = 1** or **2** specifies two models for variable mutation rates among loci [(Burgess and Yang, 2008)](https://doi.org/10.1093/molbev/msn148). **locusrate = 1 _&alpha;_** specifies the random-rates model of Burgess & Yang (Burgess and Yang, 2008: equation 4). The averate rate for all loci is fixed at 1, while the rates among loci are assumed to be generated from the Dirichlet distribution _D(&alpha;)_. Parameter &alpha; is inversely related to rate variation, with a large _&alpha;_ meaning similar rates among loci. If all loci are noncoding, the rates are probably similar, so _&alpha;_ = 10 or 20 may be reasonable, while _&alpha;_ = 2 or 1 may be too small. The MCMC generates the posterior for rates at loci.
**locusrate = 2 _filename_** specifies the fixed-rates model of Burgess & Yang. This is the strategy used in [(Yang, 2002)](http://www.genetics.org/content/162/4/1811) with the relative rates estimated by the distance to an outgroup species. The relative locus rates are listed in the file: there should be as many numbers in the file, separated by spaces or line returns, as the number of loci ([nloci](https://github.com/bpp/bpp/wiki/Control-file-options-reference/_edit#nloci)). The program re-scales those rates so that the averate among all loci is 1 and then use those relative rates as fixed constants.

**Note.** The model of variable rates among loci implemented here has some differences from a similar model implemented in the IMa program [(Hey and Nielsen, 2004)](https://doi.org/10.1534/genetics.103.024182). The biggest difference appears to be the parameterization. BPP defines mutation rate on a per-nucleotide basis, so the prior specifies that the expectation of the mutation rate per site is constant among loci. IMa defines mutation rate on a per-locus basis, so its prior specifies that the expectation of the mutation rate per locus is the same among loci. If locus one has 100 sites and locus two has 1000 sites, then IM assumes that the per-site rate for locus one is 10 times for locus two, while BPP assumes the same per-site rate. Also IMa constrains the geometric mean of rates across loci to be one, while BPP constrains their arithmetic mean to be one. The IM assumptions do not appear to me to be realistic.
###### Example
> locusrate = 0

> locusrate = 1 2.0

> locusrate = 2 locusrate.txt

#### mcmcfile
#### nloci

```
nloci = INTEGER
```

Specifies the number of loci (alignments) to use. If you have 200 loci in the data file and choose `nloci = 2`, BPP will read the first two loci only.

###### Example
> nloci = 5

#### nsample

```
nsample = INTEGER
```

Specifies the number of samples to log after the burnin phase. Please note, that the total number of samples is `burnin + sampfreq*nsample`. A sample will be logged every `sampfreq` steps after the burnin.

###### Example
> nsample = 1000000

#### outfile

#### phase

```
phase = 0|1  0|1  ...  0|1
```
This specifies a switch for each species defined in [species&tree](https://github.com/bpp/bpp/wiki/Control-file-options-reference#speciestree-1), with 1 meaning diploid sequences and 0 phased haploid sequences. 

If the indicator is 1 for a species, **all** sequences from that species are assumed to be diploid unphased. The program does not allow some sequences from a species to be phased sequences while other sequences from the same species to be unphased. In an unphased sequence, a heterozygote site is represented using the ambiguity characters R,Y,S,W,K,M. Characters N,X,- and ? are allowed, but other ambiguities (H, B, V, D) are not allowed. In a phased sequence, ambiguities R,Y,S,W,K,M,B,D,H,V,N,-,?,X are all treated as ambiguities in the usual way.
If `diploid` option is not specified, it is assumed that all sequences for all species are phased haploid sequences.

###### Example
```
 species&tree = 4 H C G O
                  1 1 1 1
                  (((H,C),G),O);
```

> phase = 1 0 1 0

The example assumes that the sequences in species H and G are diploid sequences, and species C and O consist of phased haploid sequences.

#### print
#### sampfreq
#### scaling

```
scaling = 0 | 1
```

Enables (`scaling = 1`) or disables (`scaling = 0`) scaling of partial likelihoods for preventing numerical underflow, which in turn results in negative infinity (`-inf`) as the log-likelihood.

 
###### Example
> scaling = 1

> scaling = 0


#### seed

```
seed = INTEGER
```

Defines the seed for the pseudo-random number generator. If you use a positive integer, the program will produce
identical results in different runs. This is useful for debugging. If you use −1, the program
will use the curent time at execution as the seed, and different runs will produce different results. It
is recommended that you run the same analysis at least twice using different seeds to confirm
that the results are stable across runs.

###### Example
> seed = -1

> seed = 666

#### seqfile
#### sequenceerror
#### speciesdelimitation
#### speciesmodelprior
#### speciestree
#### species&tree
#### tauprior
#### thetaprior

###### Example
```
thetaprior = FLOAT FLOAT OPTIONAL-E
```

Option **thetaprior = _&alpha;_ _&beta;_ specifies the inverse-gamma prior IG(&alpha;,&beta;) for the _&theta;_ parameters, with the mean to be _&beta;_ / (_&alpha;_ - 1). In the examples below, the mean is 0.002/(3-1) = 0.001 (one difference per kb). Note that **all** _&theta;_ parameters in the MSC model (for both modern species and extinct ancestral species) are assigned the inverse-gamma prior with **the same** parameters. The inverse-gamma is a conjugate prior for _&theta;_ [(Hey and Nielsen, 2007)](https://doi.org/10.1073/pnas.0611164104), which means that both the prior and the posterior of _&theta;_ will be inverse-gamma. Use of the conjugate priors allows the _&theta;_ parameters to be integrated out analytically, and thus the dimension of the parameter space is reduced. This typically leads to improved mixing of the MCMC. However, with this option, the posterior of the _&theta;_ parameters will not be produced. **To estimate the _&theta;_ parameters, add the letter `e` (or `E`) at the end of the line as follows:
```
thetaprior = 3 0.002 E
```
> thetaprior = 3 0.002 E

> thetaprior = 3 0.002 
#### usedata