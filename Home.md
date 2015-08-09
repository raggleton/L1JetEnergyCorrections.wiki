Welcome to the L1JetEnergyCorrections wiki!

##Overview

This is the code that is used to derive and test jet energy corrections (JEC) for jets in the L1 trigger. This tackles 3 systems: the legacy GCT, the Stage 1 upgrade (specifically the Layer 2), and the 2016 _aka_ Stage 2 _aka_ TDR trigger upgrade. Of course, one could adapt it easily to any other type of calibration system.

Most of this code is designed to be fairly generic - only the NTuple-making is system-specific. Very roughly, the workflow is:

1) Make some Ntuples from data or MC. We need at minimum the L1 jets, and the reference jets you want to calibrate against. For more info, see XXX

2) Run the jet matcher. This will match L1 jets to reference jets, and store various quantities for each matched pair. For more info, see XXX

3) Use this pairs file as input to several scripts:

a) derive calibrations curves (see XXX)

b) make plots of the jet energy resolution (see XXX)

c) make plots to show how well calibrated the jets are (or aren't) by plotting the jet energy response as a function of various quantities (see XXX)


##System specifics.
The following pages contain more info specific to each trigger system:

- [GCT](GCT specifics.md)

- [Stage 1](Stage 1 specifics.md)


##Computing practicalities
Step 1 is the longest in terms of processing time: jobs are large datasets and theus require the use of CRAB 3. The rest of the steps can be executed interactively, run on a batch system. There are scripts for both PBS-based (e.g. LXBATCH) and HTCondor-based batch systems.

The output from step 1 is a set of NTuples. These can be very large - a full set from teh binned QCD sample can take up ~40GB. This is very dependent on which trees you include - inclusion of the `l1NtupeTreeProducer` module for example will inflate the size considerably. The pairs file is slimmer, at around 10 GB.