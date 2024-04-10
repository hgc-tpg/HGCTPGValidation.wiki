[The pipeline](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/Jenkinsfile) is organised in 5 mains stages each of them divided in sub-stages:

- Set environment variables

- Initialize

  - Clean the working environment

  - Install automatic validation package HGCTPGValidation

  - Set CMSSW environment variables

- Build CMSSW Test release

  - Install
 
  - Quality Checks

  - Produce

- Build CMSSW Ref release

  - Install

  - Produce

- Display

We will describe each of the stages.

## Set environment variables

This stage sets all the global environment variables:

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

The values to these variables are assigned in the "Jenkins System configuration". To change them, please connect to Jenkins as administrator, then go to "Manage Jenkins->System".

For the job validating the validation, some variables as ``BRANCH_HGCTPGVAL``, ``CHANGE_TARGET_HGCTPGVAL``, ``REMOTE_HGCTPGVAL``, are set depending on the PR. 

## Initialize

The ``Initialize`` stage performs three main tasks: ``Clean the working environment``, ``Install automatic validation package HGCTPGValidation``and ``Set CMSSW environment variables``.

### Clean the working environment

The purpose of this “clean environment” stage is to remove the directory containing the histograms for the PR (``/data/jenkins/workspace/validation_data/PR$CHANGE_ID``) in the case it was created during a previous build. 

### Install automatic validation package HGCTPGValidation

The next sequence is very important for the validation process as we install the validation code from the branch main in the repository ``https://github.com/hgc-tpg/HGCTPGValidation`` for the job validating the CMSSW code, and from the changed branch in the related repository for the job validating the validation.

### Set CMSSW environment variables

In this stage we set CMSSW environment variables depending on the job: CMSSW validation or Validation of the validation. 

For the both types of jobs we have a set of variables, different scripts are used to get the right value for each of them. The scripts are in the directory [HGCTPGValidation/scripts](https://github.com/hgc-tpg/HGCTPGValidation/tree/master/scripts), they will be described in the section ["5 ‐ Scripts description"](https://github.com/hgc-tpg/HGCTPGValidation/wiki/5-%E2%80%90-Scripts-description target="_blank").

| CMSSW validation | Validation of the validation | Scripts giving the value to assign to the variable |
| :--------------- | :--------------------------- | :--------------------------------------------------|
|   REF_RELEASE    | REF_RELEASE                  | extractReleaseName.sh                              |
|   SCRAM_ARCH     | SCRAM_ARCH                   | getScramArch.sh                                    |
|   REMOTE         | REMOTE                       |                                                    |
|                  | BASE_REMOTE                  | get_remoteParam.py                                 |
|                  | REF_BRANCH                   | get_cmsswRefBranch.py                              |


## Build CMSSW Test release

During this stage we install, compile and run the code from the PR. If there are any problems, the job stops. 

The stage has 3 parts:

### Install
The purpose of this stage is to install CMSSW work directory and compile the code.
There are the following steps:
- Extract the release name from the target branch using the script ``HGCTPGValidation/scripts/extractReleaseName.sh``
The target branch name is given by the Jenkins variable ``$CHANGE_TARGET``

-  Extract the SCRAM_ARCH from the reference release name. This is done by the script
``/HGCTPGValidation/scripts/getScramArch.sh``

- Get the remote name

The PR can be done from a fork (Jenkins variable ``$CHANGE_FORK``) or from the origine, which is hgc-tpg.
In the case the PR is done from the origin, the ``$CHANGE_FORK=“ “``.

- Install the CMSSW working environment and compile : this is done by the script
``/HGCTPGValidation/scripts/installCMSSW.sh $SCRAM_ARCH $REF_RELEASE $REMOTE $CHANGE_BRANCH $CHANGE_TARGET $LABEL``

The script will be presented bellow in the "scripts description" section.

### Quality Checks
Any pull request to CMSSW is reviewed against code quality checks applying the commands:

```
scram build code-checks

scram build code-format
```

Several checks are run and changes are applied if it is needed. We check the git status. If some changes were applied, the job stops. The author of the PR should re-do the same checks and commit the changes. 
 

### Produce 
Once the stage "Quality checks" is done successfully, the “Produce” stage is run for the "test release" over all the configuration sets given with the argument "--subsetconfig ${CONFIG_SUBSET}":

``python ../../../HGCTPGValidation/scripts/produceData_multiconfiguration.py --subsetconfig ${CONFIG_SUBSET} --label ${LABEL_TEST}``


It is important to notice that at every new stage a new environment is created. It doesn’t inherit the environment variables created previously. 
That’s why we should again extract the REF_RELEASE with 

``./HGCTPGValidation/scripts/extractReleaseName.sh from the branch target ($CHANGE_TARGET)``


## Build CMSSW Ref release

In this stage, the code build and tests are done in the reference target branch from https://github.com/hgc-tpg/cmssw.git.
The stages “Install” and “Produce” as in the stage 'Build CMSSW Test release' are run.

The “Quality Checks” is not relevant for the reference code study, so these checks are not added in this stage.


## Display

This stage is performed only if the two previous stages, 'Build CMSSW Test release' and 'Build CMSSW Ref release', finished successfully.

In this stage, the data generated during the previous stages are used to create histograms and to display them on a webpage. 

This is performed by the script /HGCTPGValidation/scripts/displayHistos.py that takes the following arguments:

``--subsetconfig ${CONFIG_SUBSET}`` is the name of the configuration set

``--refdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_REF}/src`` is the CMSSW reference working directory

``--testdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_TEST}/src`` is the CMSSW test working directory

``--datadir ${DATA_DIR}`` gives the name directory where the generated pictures are stored 

``--prnumber $CHANGE_ID --prtitle "$CHANGE_TITLE (from $CHANGE_AUTHOR, $CHANGE_URL)"`` are the PR number and title are given with the two last arguments, they will be displayed on the web page.

All the histograms are defined in the file HGCTPGValidation/data/HGCALTriggerPrimitivesHistos.txt. During the validation process we extract some addition information: CMSSW modules usage of time and memory.  



## Post actions

At the end of the pipeline, a post section allows to perform several actions depending on the job status. In the case of success or failure, an email is sent to the administrator of the HGCal TPG validation. Regardless of the completion status of the Pipeline, some information about the Jenkins job are printed on the Jenkins console output and into a logfile.
