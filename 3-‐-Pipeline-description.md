This part presents a general overview of the continuous delivery pipeline implemented in [Jenkinsfile](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/Jenkinsfile).

The pipeline is organised into 5 main stages, each of them divided in sub-stages:

- Set environment variables

- Initialize

  - Install automatic validation package HGCTPGValidation  

  - Clean the working environment

  - Set CMSSW environment variables

  - Update the configuration

- Install CMSSW Test release

- Quality Checks

- Compare with CMSSW Ref Release

  - Install Ref Release

  - Produce Ref

  - Produce Test

  - Display

- Geom Check

We will describe each of the stages.

## Set environment variables

Global variables, specific to each job, are defined in the Jenkins system management.

Depending on the job, we assign some of these specific global variables to the following generic environment variables:

```
EMAIL_TO

BASE_REMOTE

REMOTE_HGCTPGVAL

BRANCH_HGCTPGVAL

CHANGE_TARGET_HGCTPGVAL

DATA_DIR

WEBPAGES_VAL

JOB_FLAG
```


For the job validating the validation, some variables as ``BRANCH_HGCTPGVAL``, ``CHANGE_TARGET_HGCTPGVAL``, ``REMOTE_HGCTPGVAL``, are set depending on the PR. 

## Initialize

The ``Initialize`` stage performs three main tasks: ``Install automatic validation package HGCTPGValidation``, ``Clean the working environment``, ``Set CMSSW environment variables`` and ``Update the configuration``.

### Install automatic validation package HGCTPGValidation

The next sequence is very important for the validation process as we install the validation code. 

⁃ For the job validating the CMSSW code, the validation code is in the branch `master` in the [repository](https://github.com/hgc-tpg/HGCTPGValidation) https://github.com/hgc-tpg/HGCTPGValidation 

⁃ For the job validating the validation, the validation code is in the changed branch in "hgc-tpg" repository 

### Clean the working environment

The purpose of the “clean environment” stage is to remove:
- the directory containing the scripts and data files generated during the CMSSW test and ref simulations 
- the directory with the histograms for the PR (``/data/jenkins/workspace/validation_data/PR$CHANGE_ID``) in the case it was created during a previous build

### Set CMSSW environment variables

In this stage we set CMSSW environment variables depending on the job: CMSSW validation or Validation of the validation. 

For the both types of jobs we have a set of variables, different scripts are used to get the right value for each of them. The scripts are in the directory [HGCTPGValidation/scripts](https://github.com/hgc-tpg/HGCTPGValidation/tree/master/scripts), they will be described in the section ["5 ‐ Scripts description"](https://github.com/hgc-tpg/HGCTPGValidation/wiki/5-%E2%80%90-Scripts-description).

| CMSSW validation | Validation of the validation | Scripts giving the value to assign to the variable |
| :--------------- | :--------------------------- | :--------------------------------------------------|
|   REF_RELEASE    | REF_RELEASE                  | extractReleaseName.sh                              |
|   SCRAM_ARCH     | SCRAM_ARCH                   | getScramArch.sh                                    |
|   REMOTE         | REMOTE                       |                                                    |
|                  | BASE_REMOTE                  | get_remoteParam.py                                 |
|                  | REF_BRANCH                   | get_cmsswRefBranch.py                              |

### Update the configuration

This stage is performed only if the job was triggered by a PR comment that contains the keywords “Jenkins” and “test”. The PR comment is analysed by the script [read_GitHubcomment.py](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/scripts/read_GitHubcomment.py), the configurations and the new subset are written in separate yaml files. 

``python ../HGCTPGValidation/scripts/read_GitHubcomment.py --fileGitHub comment.tmp --fileSubset default_multi_subset.yaml``

## Install CMSSW Test release
The purpose of this stage is to install CMSSW work directory and compile the code for the Test release. This is done by the script [``installCMSSW_global.sh``](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/scripts/installCMSSW_global.sh) using the appropriate parameters.

``/HGCTPGValidation/scripts/installCMSSW_global.sh $SCRAM_ARCH $REF_RELEASE $REMOTE $BASE_REMOTE $CHANGE_BRANCH $CHANGE_TARGET ${LABEL_TEST}``


## Quality Checks
Any pull request to CMSSW Test release is reviewed against code quality checks. We do this by applying the commands:

```
scram build code-checks

scram build code-format
```

If some issues are identified by these checks, they must be fixed. The validation is stoped at this level. The author of the PR should apply the needed changes and commit them.

## Compare with CMSSW Ref Release

In the stage we install CMSSW work directory, compile the code and produce data for the Reference release.  The data are produce also for the Test release in already created CMSSW directory. 

###  Install Ref Release

The purpose of this stage is to install CMSSW work directory and compile the code for the reference (ref) release. This is done by the script [installCMSSW_global.sh](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/scripts/installCMSSW_global.sh) using the appropriate parameters.

``python ../../../HGCTPGValidation/scripts/produceData_multiconfiguration.py --subsetconfig ${CONFIG_SUBSET} --label ${LABEL_REF}``

### Produce Ref

The Produce stage is run for the “reference (ref) branch" over all the configuration sets given with the argument ``--subsetconfig ${CONFIG_SUBSET}``:

``python ../../../HGCTPGValidation/scripts/produceData_multiconfiguration.py --subsetconfig ${CONFIG_SUBSET} --label ${LABEL_TEST}``

### Produce Test

The Produce stage is run for the “test branch" over all the configuration sets given with the argument --subsetconfig ${CONFIG_SUBSET}:

``python ../../../HGCTPGValidation/scripts/produceData_multiconfiguration.py --subsetconfig ${CONFIG_SUBSET} --label ${LABEL_TEST}``

### Display

This stage is performed only if the two previous stages, Produce Ref and Produce Test, finished successfully.

The data generated are used to create histograms and to display them on a webpage. All the histograms are defined in the file [HGCALTriggerPrimitivesHistos.txt](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/data/HGCALTriggerPrimitivesHistos.txt).

This is done by the script [displayHistos.py](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/scripts/displayHistos.py). It takes the following arguments:

``--subsetconfig ${CONFIG_SUBSET}`` is the name of the configuration set

``--refdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_REF}/src`` is the CMSSW reference working directory

``--testdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_TEST}/src`` is the CMSSW test working directory

``--datadir ${DATA_DIR}`` gives the name directory where the generated pictures are stored 

``--prnumber $CHANGE_ID --prtitle "$CHANGE_TITLE (from $CHANGE_AUTHOR, $CHANGE_URL)"`` are the PR number and title are given with the two last arguments, they will be displayed on the web page.

During the validation process we extract some additional information: CMSSW modules usage of time and memory.  

## Geom Check

In this stage we run the CMSSW script [testHGCalL1TGeometryV16_cfg.py](https://github.com/hgc-tpg/cmssw/blob/hgc-tpg-devel-CMSSW_14_0_0_pre1/L1Trigger/L1THGCal/test/testHGCalL1TGeometryV16_cfg.py) via the bash script [geom_check.sh](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/scripts/geom_check.sh):

``./HGCTPGValidation/scripts/geom_check.sh ${TEST_RELEASE} ${LABEL_TEST}``

A root file test_triggergeom.root is created. It is possible to access it via the Jenkins Console Output. 

## Post actions

At the end of the pipeline, a post section allows to perform several actions depending on the job status. 

No matter the outcome of the job, a message with the job status is printed to the PR thread. 

In the case of success or failure, an email is sent to the administrator of the HGCal TPG validation giving a information about the Pull Request and the URL of the validation web page.
