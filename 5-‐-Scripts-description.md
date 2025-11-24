We will present the scripts from functionalities point of view. All the scripts are in the directory https://github.com/hgc-tpg/HGCTPGValidation/tree/master/scripts

### Getting the releases information

#### Getting the branches name:

``get_cmsswRefBranch.py``

``get_remoteParam.py``

#### Release name: extract the release name from the target branch name 
The script [extractReleaseName.sh](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/scripts/extractReleaseName.sh) is called in the stage ``Set CMSSW environment variables`` of the pipeline. It takes the target branch ``$CHANGE_TARGET`` as argument and returns the CMSSW release version ``$REF_RELEASE``:

``/HGCTPGValidation/scripts/extractReleaseName.sh $CHANGE_TARGET``

The target branch name in hgc-tpg/cmssw.git always has the form ``*-CMSSW_*``

The script performs three main tasks:

1. splits the branch target name using the Internal Field Separator (IFS) (-),  
2. loops over all elements and split them using the IFS (_)
3. if the element has “CMSSW” string then this element is the name release 

### Get the SCRAM_ARCH 
CMSSW is based on SCRAM configuration management tool which is available for a given architecture. SCRAM_ARCH is the variable that should be set in order to use the right architecture for our CMSSW release.
After getting the name release, we use the following script to extract the ``$SCRAM_ARCH`` for the most recent gcc version (if there are more than one arches)

``/HGCTPGValidation/scripts/getScramArch.sh $REF_RELEASE``

The main idea is to use ``scram list`` command and ``grep`` to select the lines corresponding to the CMSSW release version we want to use and get its SCRAM_ARCH. 

The main steps are described bellow:

1. scram list -c display the result in a simple lines

Every line has the form

``CMSSW    CMSSW_12_2_0       /cvmfs/cms.cern.ch/slc7_amd64_gcc10/cms/cmssw/CMSSW_12_2_0``

2. grep -w shows the lines that match exactly to the release name # for ex. we'll see the lines only for CMSSW_12_2_0, not for the pre-releases

3. Write all lines into a text file

4. Loop over all the lines in the file

For more information, please check the introductory part of the [script](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/scripts/getScramArch.sh).

### Initializing the environment, setting CMSSW parameters

``clean_environment.sh``

This script is launched in the stage ``Clean the working environment``.

Usage: ``./HGCTPGValidation/scripts/clean_environment.sh ${DATA_DIR} PR$CHANGE_ID``


``set_CMSSW_env_variables.groovy``

Run in the stage ``Set CMSSW environment variables``.


### Install the CMSSW environment

The script [installCMSSW_global.sh](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/scripts/installCMSSW_global.sh) is called in the stage ``Install`` of the pipeline. The aim is to install a working directory for the reference and the test CMSSW code. 

``./HGCTPGValidation/scripts/installCMSSW_global.sh $SCRAM_ARCH $REF_RELEASE $REMOTE $BASE_REMOTE $CHANGE_BRANCH $CHANGE_TARGET ${LABEL_TEST}``

``./HGCTPGValidation/scripts/installCMSSW_global.sh $SCRAM_ARCH $REF_RELEASE $BASE_REMOTE $BASE_REMOTE $CHANGE_TARGET $CHANGE_TARGET ${LABEL_REF}``

The script takes as arguments the ``$SCRAM_ARCH``, the release ``$REF_RELEASE`` extracted from the reference branch, the remote name ``$REMOTE``, the change branch name ``$CHANGE_TARGET``, the target branch name ``$CHANGE_TARGET``and the label ``$LABEL``(ref or test).

### Produce data

The data are produced in the stage ``Produce``of the pipeline. It is done separately for the reference and the test branches (``${LABEL_TEST}``) for a given configuration sets (``${CONFIG_SUBSET}``) by running the script ``produceData_multiconfiguration.py``.

```
/HGCTPGValidation/scripts/produceData_multiconfiguration.py  --subsetconfig ${CONFIG_SUBSET} --label ${LABEL_TEST}
```

The produce process has two parts: 

- the HGCal TPG simulation run in the CMSSW working directory previously created, 

and

- the validation that creates relevent histograms from the HGCal TPG simulation data. 

The list of the histograms is given in the file [HGCALTriggerPrimitivesHistos.txt](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/data/HGCALTriggerPrimitivesHistos.txt).

### Displaying data

[displayHistos.py](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/scripts/displayHistos.py) script is called in the last stage ``Display`` of the pipeline. It takes several arguments relative to the reference and the test branches validation. The aim is to compare the histograms from both validations.

```
/HGCTPGValidation/scripts/displayHistos.py  --subsetconfig ${CONFIG_SUBSET}

--refdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_REF}/src

--testdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_TEST}/src

--datadir ${DATA_DIR}  --prnumber $CHANGE_ID

--prtitle "$CHANGE_TITLE (from $CHANGE_AUTHOR, $CHANGE_URL)"
```

### Checks

``geom_check.sh``

Checks the geometry by running the CMSSW script L1Trigger/L1THGCal/test/testHGCalL1TGeometryV16_cfg.py

It is launched in the stahe ``Geom check``.

Usage: ``./HGCTPGValidation/scripts/geom_check.sh ${TEST_RELEASE} ${LABEL_TEST}``

``quality_checks.sh``

The quality checks are part of [the workflow for pull requests to CMSSW](https://cms-sw.github.io/PRWorkflow.html). We integrated them as a part of our validation process. 

Used in the stage ``Quality checks stage``.

Usage: ``./HGCTPGValidation/scripts/quality_checks.sh ${REF_RELEASE} ${LABEL_TEST}``


### Jenkins-GitHub communication

``read_GitHubcomment.py``

It is used in the stage ``Update the configuration``
[[HGCTPGValidation/scripts/read_GitHubcomment.py](https://github.com/hgc-tpg/HGCTPGValidation/tree/master)/[scripts](https://github.com/hgc-tpg/HGCTPGValidation/tree/master/scripts)
/read_GitHubcomment.py)

Usage: ``python ../HGCTPGValidation/scripts/read_GitHubcomment.py --fileGitHub comment.tmp --fileSubset default_multi_subset.yaml``

``write_toGitHub.sh``

This script has two purposes:

1) Generate a temporary token

2) Write into the GitHub PR thread the current build result

It is used in the post actions.

Usage: ``./HGCTPGValidation/scripts/write_toGitHub.sh "$url" "$MESSAGE"``

### Helpers

``configFunctions.py``

This script contains specialized functions for reading and checking the schemas of the YAML configuration files. The functions define the parameters, giving their type and, for some of them, the default values. 

``get_rss_memory.sh``

This script is called in ``HGCTPGValidation/scripts/produceData_multiconfiguration.py`` immediately after running ``cmsDriver.py``. It checks periodically the rss memory of the cmsRun process, if the memory becomes greater than a given limit value, the cmsRun process is killed.

### Standalone validation
The validation can be run in standalone mode. The relevent script is:
[standalone_hgctpg_validation.sh](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/scripts/standalone_hgctpg_validation.sh) 

More details about how to run it are given at the beginning of the script. 