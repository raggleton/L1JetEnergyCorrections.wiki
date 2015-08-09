Welcome to the L1JetEnergyCorrections wiki!

This is the code that is used to derive and test jet energy corrections (JEC) for jets in the L1 trigger. This tackles the legacy GCT, the Stage 1 upgrade (specifically the Layer 2), and the 2016 _aka_ Stage 2 _aka_ TDR trigger upgrade.

Most of this code is designed to be fairly generic - only the NTuple-making is trigger-specific. Very roughly, the workflow is:

1) Make some Ntuples from data or MC. We need at minimum the L1 jets and the reference jets you want to calibrate against.

2) Run the jet matcher. This will match L1 jets to reference jets, and store various quantities for each matched pair.

3) Use this pairs file as input to several scripts:

    - derive calibrations curves
    - make plots of the jet energy resolution
    - make plots to show how well calibrated the jets are (or aren't) by plotting the jet energy response as a function of various quantities


Step 1 is the longest in terms of processing time: jobs are large datasets and theus require the use of CRAB 3. The rest of the steps can be executed interactively, or sent to LXBATCH (or any PBS batch system) if running over a large number of events. If running at a site with a HTCondor system, then there are also scripts.