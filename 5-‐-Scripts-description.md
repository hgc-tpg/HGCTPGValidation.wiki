We will present the scripts from functionalities point of view. All the scripts are in the directory https://github.com/hgc-tpg/HGCTPGValidation/tree/master/scripts

### Extract the release name from the target branch name 
This script is called in the stage ``Set CMSSW environment variables`` of the pipeline. It takes the target branch ``$CHANGE_TARGET`` as argument and return the release name ``$REF_RELEASE``:

``/HGCTPGValidation/scripts/extractReleaseName.sh $CHANGE_TARGET``

The target branch name in hgc-tpg/cmssw.git always has the form ``hgc-tpg-devel-CMSSW_X_Y``

The script performs three main tasks:

1. splits the branch target name using the Internal Field Separator (IFS) (-),  
2. loops over all elements and split them using the IFS (_)
3. if the element has “CMSSW” string then this element is the name release 

### Get the SCRAM_ARCH 
CMSSW is based on SCRAM configuration management tool which is available for a given architecture. SCRAM_ARCH is the variable that should be set in order to use the right architecture for our CMSSW release.
After getting the name release, we use the following script to extract the ``$SCRAM_ARCH`` for the most recent gcc version (if there more than one arches)

``/HGCTPGValidation/scripts/getScramArch.sh $REF_RELEASE``

The main idea is to use ``scram list`` command and ``grep`` to select the lines corresponding to the CMSSW release version we want to use

1. scram list -c display the result in a simple lines

Every line has the form

``CMSSW    CMSSW_12_2_0       /cvmfs/cms.cern.ch/slc7_amd64_gcc10/cms/cmssw/CMSSW_12_2_0``

2. grep -w shows the lines that match exactly to the release name # for ex. we'll see the lines only for CMSSW_12_2_0, not for the pre-releases

3. Write all lines into a text file

4. Loop over all the lines in the file

For more information, please check the script.

### Install the CMSSW environment 
``/HGCTPGValidation/scripts/installCMSSW.sh $SCRAM_ARCH $REF_RELEASE $REMOTE $CHANGE_TARGET $CHANGE_TARGET $LABEL``

This script uses a specific procedure for installing a CMSSW project area. The same script is used for the validation of the target and fix branches.

### Produce data
``/HGCTPGValidation/scripts/produceData_multiconfiguration.py  --subsetconfig ${CONFIG_SUBSET}``

``--label ${LABEL_TEST}``

The produceData_multiconfiguration.py script reads the configuration file, invoques cmsDriver tool that uses a set of parameters to create a configuration file and run the CMSSW simulation.

### Displaying data
``/HGCTPGValidation/scripts/displayHistos.py  --subsetconfig ${CONFIG_SUBSET}``

``--refdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_REF}/src``

``--testdir ${REF_RELEASE}_HGCalTPGValidation_${LABEL_TEST}/src``

``--datadir ${DATA_DIR}  --prnumber $CHANGE_ID``

``--prtitle "$CHANGE_TITLE (from $CHANGE_AUTHOR, $CHANGE_URL)"``

1. For each configuration creates pictures from histograms, creates a web page and displays pictures.

2. Writes information about the Pull Request into a file validation_webpages.txt. This file is stored in a uniquely identified directory, specific for every Pull Request validation.

### Standalone validation
The validation can be run in standalone mode. The relevent script is:
[standalone_hgctpg_validation.sh](https://github.com/hgc-tpg/HGCTPGValidation/blob/master/scripts/standalone_hgctpg_validation.sh) 

More details about how to run the standalone validation is given at the beginning of the script. 