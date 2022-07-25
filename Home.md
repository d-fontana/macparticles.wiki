Macparticles documentation on LHCb data
==========================
# Introduction

Due to the increased luminosity of modern particle detectors, traditional Monte Carlo techniques for the generation of synthetic data need to be substituted by more efficient algorithms. The macparticles interface provides a faster alternative to traditional methods by using a combination of Neural Network (NN) and Boosted Decision Tree (BDT) classifiers.

The original code was successfully tested on a toy detector, a detailed paper can be found [here](insert the paper when published on arvix). The interface is now tested on data coming from run 2 at LHCb. In particular the $B$ decay channel $insert decay channel$ is explored$.

TO BE CONTINUED...

Things to mention, either briefly here and then later on in dedicated pages, or directly into dedicated pages:

- The simulation process is structured in two parts,
  - acceptance (has the particle been detected?)
  - reconstruction (how/how well are the relevant physical variables reconstructed by the detector? Resolution is the quantitative measure of this)
- departures from the original code (this should definitely be in dedicated pages).