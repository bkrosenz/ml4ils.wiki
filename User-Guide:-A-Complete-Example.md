The input directory contains a set of nexus-formatted multisequence alignments for a group of taxa.  If there are more than 4 taxa, they must be divided into 4 groups subtending the target internal branch in the phylogeny (with one clade designated as the outgroup).

# Requirements
IQTree

Anaconda

GNU Parallel

# Pipeline
* From the `example` directory, run `conda env create -n ENVNAME --file conda-env.yml && conda activate ENVNAME` to create an anaconda environment with the python requirements.  
* Run `infer_trees.sh` to construct gene trees and compute the (per-quartet) site concordance factors for each gene.
* Run `summarize.sh` to extract quartets of species from the gene trees and generate the summary statistics; feature vectors will be generated for all quartets and stored in the HDF5-formatted file `summary_stats.hdf5`.
* Run `./t_opt.sh` with input target value in the interval (0,1) to obtain the corresponding optimal threshold `thresh` for DNN-Class.
* Run `./predict_p.sh <thresh>` to generate the DNN-Pred and DNN-Class results.
* Run `./predict_topo.sh` to generate the DNN-Top results.
* Run `plots.sh` to generate plots.

NOTE: if a GPU is available, conda will install GPU-enabled version of pytorch, which will be used by the DNN-* algorithms.  Although a GPU is recommended for _training_ models, it is not necessary when running the pretrained models on test data.