#Stage 1 specifics

This page deals with items that are specific to the Stage 1 (emulator) setup.

##Brief overview

The Stage 1 upgrade specifically refers to the Layer 2 upgrade, which replaces the GCT. Like the GCT. it still receives regions from the RCT, and feeds its output to the GT. The jet algorithm is very similar to that in the GCT. Unlike the GCT, the regions have pileup subtraction (PUS) applied before being passed to the jet algorithm. This should improve performance.

##Config files
In the directory `python`:

- `SimL1Emulator_Stage1_newRCT.py`:

- `SimL1Emulator_Stage1_data_newRCT.py`:

##JEC in the emulator

The relevant attributes are:

```
process.caloStage1Params.jetCalibrationType = cms.string("Stage1JEC")
process.caloStage1Params.jetCalibrationLUTFile = cms.FileInPath("mylut.txt")
```

##Deriving corrections

To derive corrections we use the preGtJets output collection.

**VERY IMPORTANT:** unlike the GCT, the preGtJets internal collection is **NOT** independent of calibrations. You **MUST** turn off the JECs when deriving calibrations:

```
process.caloStage1Params.jetCalibrationType = cms.string("None")
```