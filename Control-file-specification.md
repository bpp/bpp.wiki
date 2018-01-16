The control file defines the type and parameters of the analysis to be run. BPP can be used to conduct four different analyses, which are specified using two variables in the control file

* A00 (`speciesdelimitation = 0`, `speciestree = 0`): Estimation of the parameters of species divergence times and population sizes under the MSC model when the species phylogeny is given (Rannala and Yang, 2003).

* A01 (`speciesdelimitation = 0`, `speciestree = 1`): Inference of the species tree when the assignments are given by the user (Rannala and Yang, 2017).

* A10 (`speciesdelimitation = 1`, `speciestree = 0`): Species delimitation using a user-specified guide tree (Yang and Rannala, 2010; Rannala and Yang, 2013);

* A11 (`speciesdelimitation = 1`, `speciestree = 1`): Joint species delimitation and species tree inference, or unguided species delimitation (Yang and Rannala, 2014).