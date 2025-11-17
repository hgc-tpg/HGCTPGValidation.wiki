This section describes the validation package (https://github.com/hgc-tpg/HGCTPGValidation) organisation.

There are four directories:

### Config/

The [/config](https://github.com/hgc-tpg/HGCTPGValidation/tree/master/config) directory contains all the yaml configuration files for the standalone and the Jenkins multi configuration validation.

### Data/

The [/data](https://github.com/hgc-tpg/HGCTPGValidation/tree/master/data) directory contains the text file HGCALTriggerPrimitivesHistos.txt that lists all the histograms names that are displayed on the web pages.

### Hgctpgvalidation/

This directory has one subdirectory /display.

[/display](https://github.com/hgc-tpg/HGCTPGValidation/tree/master/hgctpgvalidation/display) => collects the scripts for extracting some additional information from the validation, creating web pages and displaying the pictures.


### Scripts/

[/scripts](https://github.com/hgc-tpg/HGCTPGValidation/tree/master/scripts) directory collects the scripts necessary for running the validation by Jenkins and for the standalone validation. We present here their general use, more detailed information will be given in the next section.

#### - Get information from the PullRequest

``extractReleaseName.sh`` => extracts the CMSSW release version from the branch name

``getScramArch.sh`` => extracts the SCRAM_ARCH for a particular CMSSW release

``get_cmsswRefBranch.py`` => in the validation of validation gets CMSSW branch name from the configuration file [/HGCTPGValidation/config/job_val_params.yaml](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/config/job_val_params.yaml)

``get_remoteParam.py`` => in the validation of validation gets the base remote name from the configuration file [/HGCTPGValidation/config/job_val_params.yaml](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/config/job_val_params.yaml)

#### - Preliminary steps

``clean_environment.sh`` => Removes the main working directory of the validation ``test_dir`` and the directory containing the images with histograms. 

Launched in the stage ``Clean the working environment``.

Usage: ``./HGCTPGValidation/scripts/clean_environment.sh ${DATA_DIR} PR$CHANGE_ID``

``set_CMSSW_env_variables.groovy`` => Sets the CMSSW environment variables depending of the type of validation, validation of the CMSSW code or validation of the validation code.

Run in the stage ``Set CMSSW environment variables``.

#### - Jenkins vs GitHub communication

``read_GitHubcomment.py`` => This script takes the comment from GitHub and split it into two yaml files. It is used in the stage ``Update the configuration``
[[HGCTPGValidation/scripts/read_GitHubcomment.py](https://github.com/hgc-tpg/HGCTPGValidation/tree/master)/[scripts](https://github.com/hgc-tpg/HGCTPGValidation/tree/master/scripts)
/read_GitHubcomment.py)

Usage: ``python ../HGCTPGValidation/scripts/read_GitHubcomment.py --fileGitHub comment.tmp --fileSubset default_multi_subset.yaml``

``write_toGitHub.sh``

This script has two purposes:

1) Generate a temporary token

2) Write into the GitHub PR thread the current build result

It is used in the post actions.

Usage: ``./HGCTPGValidation/scripts/write_toGitHub.sh "$url" "$MESSAGE"``


#### - Main scripts used in the pipeline

``installCMSSW_global.sh`` => installs CMSSW workdir

``produceData_multiconfiguration.py`` => runs the validation

``displayHistos.py`` => displays results on a web page

``geom_check.sh`` => Checks the geometry by running the CMSSW script L1Trigger/L1THGCal/test/testHGCalL1TGeometryV16_cfg.py

It is launched in the stahe ``Geom check``.

Usage: ``./HGCTPGValidation/scripts/geom_check.sh ${TEST_RELEASE} ${LABEL_TEST}``

``quality_checks.sh`` =>  The quality checks are part of [the workflow for pull requests to CMSSW](https://cms-sw.github.io/PRWorkflow.html). We integrated them as a part of our validation process. 

Used in the stage ``Quality checks stage``.

Usage: ``./HGCTPGValidation/scripts/quality_checks.sh ${REF_RELEASE} ${LABEL_TEST}``

./HGCTPGValidation/scripts/quality_checks.sh ${REF_RELEASE} ${LABEL_TEST}


#### - Standalone validation

``standalone_hgctpg_validation.sh`` => runs the standalone validation

#### - Help scripts

``configFunctions.py`` => this module contains all the functions allowing to process multiconfiguration validation

``get_rss_memory.sh`` => This script is called in ``HGCTPGValidation/scripts/produceData_multiconfiguration.py`` immediately after running ``cmsDriver.py``. It checks periodically the rss memory of the cmsRun process, if the memory becomes greater than a given limit value, the cmsRun process is killed.

### Jenkinsfile

The package [/HGCTPGValidation](https://github.com/hgc-tpg/HGCTPGValidation/tree/master) contains also the [Jenkinsfile](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/Jenkinsfile) used by Jenkins for the continuous integration. It is described in [the following twiki page](https://github.com/hgc-tpg/HGCTPGValidation/wiki/3-%E2%80%90-Pipeline-description).

