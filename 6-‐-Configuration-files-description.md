## General presentation 

The HGCAL TPG validation can be run over multiple sets of configurations defined in a yaml file. Each configurations is also described in a separate yaml file stored in the directory [HGCTPGValidation/config/](https://github.com/hgc-tpg/HGCTPGValidation/tree/master/config). 

## Detailed description
 
Each subset configuration file contains a **subset name**, **detailed description** and a **list of pairs of configurations**, one for the reference branch, another for the test branch.

In the subset configuration file presented below, we have two pairs of configurations, the first one uses the ``default`` configuration for the reference and test branches, the second one, validation will compare validation results generated with ``bcstc`` configuration.

Please note, the **subset name** should not contain spaces.

---

```
subsetName: defaultSubset
description: Default set of comparisons
configuration:
    - ref: default
      test: default
    - ref: bcstc
      test: bcstc
```

Each particular configuration includes four types of information: ``shortName``, ``longName``, ``description`` and ``parameters``. The ``parameters`` are needed as input to CMSSW tool cmsDriver in the [HGCAL TPG simulation](https://github.com/hgc-tpg/cmssw/tree/hgc-tpg-devel-CMSSW_14_0_0_pre1/L1Trigger/L1THGCal) while the ``shortName`` and ``longName`` are used for handling the configuration and for some display purposes. 
Please note, the ``shortName`` should not contain spaces.

All the parameters are mandatory, except three of them: procModifiers, customise and customise_commands.

In the following example, we present the yaml file for the [default configuration](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/config/default.yaml):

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

## Writing a new configuration as a GitHub PR message

The Jenkins jobs are run with default sets of configurations given in the yaml file [default_multi_subset.yaml](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/config/default_multi_subset.yaml).
The user has the possibility to run the job with a customised configuration through the PR thread. The configuration has to be written in a clearly identified **unique** yaml block as:
````
```yaml
Write your configuration here
```
````
Please note that if you forget to include the above identifiers, the job will run without error, but your configuration will not be used.    

The yaml block is preceded by a sentence containing the words "Jenkins" and "test". 
The new configuration could include one or several configuration yaml file, and one subsets file. The configuration files have to be separated by "---". If a new subsets file is ommited, one has to use the already existing configurations shortNames. In this case the existing yaml configurations will be replaced with the new ones from the PR message.

Example of a complete RP message:

````
Jenkins please test!
```yaml
---
shortName: s1fw_v2
longName: "Stage 1 firmware emulator"
description: |
    New description
parameters:
    nbOfEvents: 5
    conditions: auto:phase2_realistic_T21
    beamspot: VtxSmearedHLLHC14TeV
    geometry: Extended2026D88
    era: Phase2C17I13M9
    inputCommands: '"keep *"'
    filein: 
        file:file.root
    customise: L1Trigger/L1THGCal/customLayer1.custom_layer1_latestfw
    customise_commands: "...."
---
subsetName: new_default_subset
description: Default set of comparisons
configuration:
  - ref: default
    test: s1fw_v2
```

````

It is strongly advised to check your yaml configuration files before writing the PR message. Please use the following online tools:

https://www.yamllint.com/

https://onlineyamltools.com/validate-yaml

https://yamlchecker.com/