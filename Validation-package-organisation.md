This section describes the validation package (https://github.com/hgc-tpg/HGCTPGValidation) organisation.

There are four directories

### Config/

This package contains all the yaml configuration files for the Jenkins multi configuration validation. There is also a python script user_parameters_cfg.py that is 
used by a standalone validation.

### Data/

The package contains some files necessary for displaying histograms on web pages. 

### Hgctpgvalidation/

* Parameters.py => contains all the parameters and functions used in the standalone validation 
* Display/ => the package collects the scripts for extracting some additional information from the validation, creating web pages and displaying the pictures.


### Scripts/

The package collects all the scripts necessary for running the validation by Jenkins and for the standalone validation. The different scripts will be described in more detail in the next section. We present here the general use of these scripts.

- Get information from the PullRequest

extractReleaseName.sh

getScramArch.sh

getcmsswRefBranch.py

get_remoteParam.py

- Main scripts used in the pipeline

installCMSSW.sh => install CMSSW workdir

produceData_multiconfiguration.py => run the validation

displayHistos.py => display results on a web page

produceData.sh => old version, not used anymore

displayHistos.sh => displaying the results in the standalone validation

- Help scripts

configFunctions.py => this module contains all the functions allowing to process multiconfiguration validation
writeToFile.py => old script 

### [Jenkinsfile](https://github.com/hgc-tpg/HGCTPGValidation/wiki/Pipeline-description)
