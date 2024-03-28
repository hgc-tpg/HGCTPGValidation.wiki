The pipeline is organised in 5 mains stages each of them divided in sub-stages:
https://github.com/hgc-tpg/HGCTPGValidation/blob/master/Jenkinsfile

- 'Set environment variables'

- 'Initialize'

  - 'Clean the working environment'

  - 'Install automatic validation package HGCTPGValidation'

  - 'Set CMSSW environment variables' 

- 'Build CMSSW Test release'

  - 'Install'
 
  - 'Quality Checks'

  - 'Produce'

- 'Build CMSSW Ref release'

  - 'Install'

  - 'Produce'

- 'Display'


## Set environment variables

This stage sets all the global environment variables names. 

EMAIL_TO

BASE_REMOTE

REMOTE_HGCTPGVAL

BRANCH_HGCTPGVAL

CHANGE_TARGET_HGCTPGVAL

DATA_DIR

WEBPAGES_VAL

JOB_FLAG

We assign them variables written in the Jenkins System configuration (connect to Jenkins as admin, then go to Manage Jenkins->System).
For the jobs validating the validation, some variables are set depending on the PR.

## Initialize

### Clean the working environment
The purpose of this “clean environment” stage is to remove the directory containing the histograms for the PR (/data/jenkins/workspace/validation_data/PR$CHANGE_ID ) in the case it was created during a previous build. 

### Install automatic validation package HGCTPGValidation
Get the validation code from https://github.com/hgc-tpg/HGCTPGValidation. The Jenkinsfile from this package and the scripts, will be used during the following stages.

### Set CMSSW environment variables
In this stage we set CMSSW environment variables depending of the job: CMSSW validation or Validation of the validation. 

For the both types of jobs we set:

REF_RELEASE

SCRAM_ARCH

REMOTE

For the Validation of the validation job we have to get also:

REF_BRANCH

BASE_REMOTE.

| Job type             | CMSSW validation | Validation of the validation |
| :------------------- | :--------------: | ---------------------------: |
| Variables            |   REF_RELEASE    | REF_RELEASE                  |
|                      |   SCRAM_ARCH     | SCRAM_ARCH                   |
|                      |   REMOTE         | REMOTE                       |
|                      |                  | BASE_REMOTE                  |
|                      |                  | REF_BRANCH                   |


## Build CMSSW Test release

During this stage we install, compile and run the code from the PR. If there are any problems, the job stops. 

The stage has 3 parts:

### Install
The purpose of this stage is to install CMSSW work directory and compile the code.
There are the following steps:
- Extract the release name from the target branch using the script HGCTPGValidation/scripts/extractReleaseName.sh
The target branch name is given by the Jenkins variable $CHANGE_TARGET

-  Extract the SCRAM_ARCH from the reference release name. This is done by the script
/HGCTPGValidation/scripts/getScramArch.sh

- Get the remote name

The PR can be done from a fork (Jenkins variable $CHANGE_FORK) or from the origine, which is hgc-tpg.
In the case the PR is done from the origin, the $CHANGE_FORK=“ “.

- Install the CMSSW working environment and compile : this is done by the script
/HGCTPGValidation/scripts/installCMSSW.sh $SCRAM_ARCH $REF_RELEASE $REMOTE $CHANGE_BRANCH $CHANGE_TARGET $LABEL

The script will be presented bellow in the "scripts description" section.

### Quality Checks
Any pull request to CMSSW is reviewed against code quality checks applying the commands:

scram build code-checks

scram build code-format

Several checks are run and changes are applied if it is needed. We check the git status. If some changes were applied, the job stops. The author of the PR should re-do the same checks and commit the changes. 
 

### Produce 
Onces the stage "Quality checks" is done successfully, the “Produce” stage is run using the produceData_multiconfiguration.py script:

``python ../../../HGCTPGValidation/scripts/produceData_multiconfiguration.py --subsetconfig ${CONFIG_SUBSET} --label ${LABEL_TEST}``

The script is performed for a particular set of configurations given with:
``--subsetconfig ${CONFIG_SUBSET}``

and for the "test" or "ref" release, ``--label ${LABEL_TEST}`` or ``--label ${LABEL_REF}``.

It is important to notice that at every new stage, a new environment is created. It doesn’t inherit the environment variables created previously. 
That’s why we should again extract the REF_RELEASE with 

``./HGCTPGValidation/scripts/extractReleaseName.sh from the branch target ($CHANGE_TARGET)``


## Build CMSSW Ref release

In this stage, the code build and test is done in the reference target branch from https://github.com/hgc-tpg/cmssw.git.
The stages “Install” and “Produce” as in the stage 'Build CMSSW Test release' are run.

The “Quality Checks” is not relevant for the reference code study, so these checks are not run in this stage.


## Display

This stage is performed only if the two previous stages, 'Build CMSSW Test release' and 'Build CMSSW Ref release', finished successfully.

In this stage, the data generated during the previous stages are used to create histograms and to display them on a webpage. This is performed by the script /HGCTPGValidation/scripts/displayHistos.py: 

``python ../HGCTPGValidation/scripts/displayHistos.py --subsetconfig ${CONFIG_SUBSET}``

``--refdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_REF}/src``

``--testdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_TEST}/src``

``--datadir ${DATA_DIR}``

``--prnumber $CHANGE_ID --prtitle "$CHANGE_TITLE (from $CHANGE_AUTHOR, $CHANGE_URL)"``

--subsetconfig ${CONFIG_SUBSET} is the name of the configuration set

--refdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_REF}/src is the CMSSW reference working directory

--testdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_TEST}/src is the CMSSW test working directory

--datadir ${DATA_DIR} gives the name directory where the generated pictures are stored 

The PR number and title are given with the two last arguments, they will be displayed on the web page.

 


## Post actions

At the end of the pipeline, there is a post section allowing to send an email to report the success or the failure of the job.
