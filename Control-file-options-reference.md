### Control file options reference

[arch](https://github.com/bpp/bpp/wiki/Control-file-options-reference#arch), [bayesfactorbeta](https://github.com/bpp/bpp/wiki/Control-file-options-reference#bayesfactorbeta), [burnin](https://github.com/bpp/bpp/wiki/Control-file-options-reference#burnin), [checkpoint](https://github.com/bpp/bpp/wiki/Control-file-options-reference#checkpoint), [cleandata](https://github.com/bpp/bpp/wiki/Control-file-options-reference#cleandata), [diploid](https://github.com/bpp/bpp/wiki/Control-file-options-reference#diploid), [finetune](https://github.com/bpp/bpp/wiki/Control-file-options-reference#finetune), [gammaprior](https://github.com/bpp/bpp/wiki/Control-file-options-reference#gammaprior), [heredity](https://github.com/bpp/bpp/wiki/Control-file-options-reference#heredity), [imapfile](https://github.com/bpp/bpp/wiki/Control-file-options-reference#imapfile), [locusrate](https://github.com/bpp/bpp/wiki/Control-file-options-reference#locusrate), [mcmcfile](https://github.com/bpp/bpp/wiki/Control-file-options-reference#mcmcfile), [nloci](https://github.com/bpp/bpp/wiki/Control-file-options-reference#nloci), [nsample](https://github.com/bpp/bpp/wiki/Control-file-options-reference#nsample), [outfile](https://github.com/bpp/bpp/wiki/Control-file-options-reference#outfile), [print](https://github.com/bpp/bpp/wiki/Control-file-options-reference#print), [sampfreq](https://github.com/bpp/bpp/wiki/Control-file-options-reference#sampfreq), [scaling](https://github.com/bpp/bpp/wiki/Control-file-options-reference#scaling), [seed](https://github.com/bpp/bpp/wiki/Control-file-options-reference#seed),  [seqfile](https://github.com/bpp/bpp/wiki/Control-file-options-reference#seqfile), [sequenceerror](https://github.com/bpp/bpp/wiki/Control-file-options-reference#sequenceerror), [speciesdelimitation](https://github.com/bpp/bpp/wiki/Control-file-options-reference#speciesdelimitation), [speciesmodelprior](https://github.com/bpp/bpp/wiki/Control-file-options-reference#speciesmodelprior), [speciestree](https://github.com/bpp/bpp/wiki/Control-file-options-reference#speciestree), [species&tree](https://github.com/bpp/bpp/wiki/Control-file-options-reference#speciestree-1), [tauprior](https://github.com/bpp/bpp/wiki/Control-file-options-reference#tauprior), [thetaprior](https://github.com/bpp/bpp/wiki/Control-file-options-reference#thetaprior), [usedata](https://github.com/bpp/bpp/wiki/Control-file-options-reference#usedata)

#### arch

```
arch = CPU | SSE | AVX | AVX2
```

Defines the [SIMD](https://en.wikipedia.org/wiki/Streaming_SIMD_Extensions) instruction set extension to be used for faster, vectorized computation of the conditional probabiltities. Supported extensions are [SSE-3](https://en.wikipedia.org/wiki/SSE3) (keyword `SSE`), [Advanced Vector Extensions](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions) (keyword `AVX`), [Advanced Vector Extensions 2](https://en.wikipedia.org/wiki/Advanced_Vector_Extensions#Advanced_Vector_Extensions_2) (keyword `AVX2`) or no vectorized instruction set (keyword `CPU`). Please note that BPP automatically selects the **best** architecture that is available on your system, when this option is not specified. BPP will select the first instruction set found on your computer in the following order: AVX2, AVX, SSE, CPU. **Therefore, the recommended setting is not to define the `arch` option and let BPP select the best setting**. Specify it only if you wish to force a specific instruction set (e.g. a worse one), or if you wish to disable vectorization.

###### Example
> arch = AVX

#### bayesfactorbeta
#### burnin

```
burnin = INTEGER
```

Defines the initial number of MCMC iterations for which BPP will discard samples. If you choose to let BPP adjust the [step lengths](https://github.com/bpp/bpp/wiki/Control-file-options-reference#finetune), burnin must be set to over 200.

###### Example
> burnin = 100000

#### checkpoint
#### cleandata
#### diploid
#### finetune
#### gammaprior
#### heredity
#### imapfile
#### locusrate
#### mcmcfile
#### nloci
#### nsample
#### outfile
#### print
#### sampfreq
#### scaling
#### seed
#### seqfile
#### sequenceerror
#### speciesdelimitation
#### speciesmodelprior
#### speciestree
#### species&tree
#### tauprior
#### thetaprior
#### usedata