This section describes the validation package (https://github.com/hgc-tpg/HGCTPGValidation) organisation.

There are four directories

### Config/

This package contains all the yaml configuration files for the standalone and the Jenkins multi configuration validation.

### Data/

The package contains the text file HGCALTriggerPrimitivesHistos.txt that lists all the histogrames names that are displayed on the web pages.

### Hgctpgvalidation/

* ``Display/`` => the package collects the scripts for extracting some additional information from the validation, creating web pages and displaying the pictures.


### Scripts/

The package collects all the scripts necessary for running the validation by Jenkins and for the standalone validation. The different scripts will be described in more detail in the next section. We present here the general use of these scripts.

- Get information from the PullRequest

```
extractReleaseName.sh

getScramArch.sh

get_cmsswRefBranch.py

get_remoteParam.py
```

- Main scripts used in the pipeline

``installCMSSW.sh`` => install CMSSW workdir

``produceData_multiconfiguration.py`` => run the validation

``displayHistos.py`` => display results on a web page

- Standalone validation

``standalone_hgctpg_validation.sh`` => runs the standalone validation

- Help scripts

``configFunctions.py`` => this module contains all the functions allowing to process multiconfiguration validation

### Jenkinsfile

The package [/HGCTPGValidation](https://github.com/hgc-tpg/HGCTPGValidation/tree/master) contains also the [Jenkinsfile](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/Jenkinsfile) used by Jenkins for the continuos integration. It is described in [the following twiki page](https://github.com/hgc-tpg/HGCTPGValidation/wiki/3-%E2%80%90-Pipeline-description).

