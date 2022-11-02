The input directory contains a set of nexus-formatted multisequence alignments for a group of taxa.  If there are more than 4 taxa, they must be divided into 4 groups subtending the target internal branch in the phylogeny (with one clade designated as the outgroup).

# Requirements
IQTree

Anaconda

GNU Parallel

* Run `conda env create -n ENVNAME --file conda-env.yml && conda activate ENVNAME` to create an anaconda environment with the python requirements.  
* Run XX to construct gene trees and compute the (per-quartet) site concordance factors for each gene.
* Run XX to extract quartets of species from the gene trees and generate the summary statistics; feature vectors will be generated for all quartets and stored in a HDF5-formatted file XX.hdf5
* Run XX to generate the DNN-Pred results.
* Run XX with input target value in the interval (0,1) to obtain the corresponding optimal threshold for DNN-Class.
* Run XX to generate the DNN-Top results.
* Run XX to generate plots 