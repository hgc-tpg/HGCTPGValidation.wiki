## General presentation 

The HGCAL TPG validation can be run over multiple sets of configurations defined in a yaml file. Each configurations is also described in a separate yaml file stored in the directory [HGCTPGValidation/config/](https://github.com/hgc-tpg/HGCTPGValidation/tree/master/config). 

## Detailed description
 
Each subset configuration file contains a **subset name**, **detailed description** and a **list of pairs of configurations**, one for the reference release, another for the test release.

In the subset configuration file presented bellow, we have two pairs of configurations, the first one uses the ``default`` configuration for the reference and test releases, the second one, validation will compare validation results generated with ``bcstc`` configuration.

---

```
subsetName: default subset
description: Default set of comparisons
configuration:
    - ref: default
      test: default
    - ref: bcstc
      test: bcstc
```

Each particular configuration includes four types of information: ``shortName``, ``longName``, ``description`` and ``parameters``. The ``parameters`` are needed as input to cmsDriver tool in the [CMSSW HGCAL TPG simulation](https://github.com/hgc-tpg/cmssw/tree/hgc-tpg-devel-CMSSW_14_0_0_pre1/L1Trigger/L1THGCal) while the ``shortName`` and ``longName`` are used for some display purposes. In the following example, we present the yaml file for the [default configuration](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/config/default.yaml): 

```
---
shortName: default
longName: Default configuration
description: |
    Default TPG configuration, without any customization
parameters:
    nbOfEvents: 50
    conditions: auto:phase2_realistic_T21
    beamspot: VtxSmearedHLLHC14TeV
    geometry: Extended2026D88
    era: Phase2C17I13M9
    inputCommands: '"keep *"'
    procModifiers: empty
    filein: file:/data_CMS_upgrade/data_jenkins/Phase2Fall22DRMiniAOD/TT_TuneCP5_14TeV-powheg-pythia8/GEN-SIM-DIGI-RAW-MINIAOD/PU200_125X_mcRun4_realistic_v2_ext1-v1/000c5e5f-78f7-44ee-95fe-7b2f2c2e2312.root
    customise: empty
    customise_commands: ''
```