The files are for simulating data under the IM model.  There are 3 species A B C, and 
8 migration events, so the model is saturated with migration rate parameters.

To simulate:

```bash
	bpp --simulate MCcoal.im-3s-saturated.ctl
```

The generated data file `mydata.txt` is be usable by bpp directly.  To run the MCMC analysis using bpp:

```bash
	bpp --cfile bpp.im-3s-saturated.ctl
```

For G-PhoCS, you need to convert the data file.  Make a copy of the data file and convert into the right format.  You may have to edit the script to have the correct number of loci, sequences, and sites.

```bash
	cp mydata.txt mydata-gphocs.txt
```

the analysis of the data is the same as the analysis of your real data.  the difference is that with simulation you know the parameter 
values you used to generate the data.

```bash
	cp mydata.txt mydata-gphocs.txt
	source convert-gphocs.sh
```

If you assign execute permission to the file `convert-gphocs.sh`, you don't need the source command.

```bash
	chmod u+x convert-gphocs.sh
	convert-gphocs.sh
```

This may take some time, depending on the number of loci.  

To run G-PhoCS, using the following.  You may want to edit the control file.

```bash
	G-PhoCS gphocs-im-3s-saturated.ctl
```

### Example files

[MCcoal.im-3s-saturated.ctl](https://raw.githubusercontent.com/xflouris/assets/master/bpp/im-bpp-gphocs/MCcoal.im-3s-saturated.ctl)

[bpp.im-3s-saturated.ctl](https://raw.githubusercontent.com/xflouris/assets/master/bpp/im-bpp-gphocs/bpp.im-3s-saturated.ctl)

[convert-gphocs.sh](https://raw.githubusercontent.com/xflouris/assets/master/bpp/im-bpp-gphocs/convert-gphocs.sh)

[gphocs-im-3s-saturated.ctl](https://raw.githubusercontent.com/xflouris/assets/master/bpp/im-bpp-gphocs/gphocs-im-3s-saturated.ctl)