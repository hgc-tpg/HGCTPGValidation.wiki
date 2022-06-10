### Extract the release name from reading the target branch name 
/HGCTPGValidation/scripts/extractReleaseName.sh $CHANGE_TARGET

The target branch name in hgc-tpg/cmssw.git always has the form
hgc-tpg-CMSSW_X_Y
hgc-tpg-devel-CMSSW_X_Y

The script 
1. splits the branch target name using the Internal Field Separator (IFS) (-),  
2. Loop over all elements and split them using the IFS (_)
3. If the element has “CMSSW” string then this element is the name release 

- Get the SCRAM_ARCH
CMSSW is based on SCRAM configuration management tool which is available for a given architecture. SCRAM_ARCH is the variable that should be set in order to use the right architecture for our CMSSW release.
After we getting the name release, we use the following script to extract the scram_arch for the more recent gcc version (if there more than one arches)
/HGCTPGValidation/scripts/getScramArch.sh $REF_RELEASE

The main idea is to use “scram list” command and “grep” to select the lines corresponding to the CMSSW release version we want to use
1. scram list -c display the result in a simple lines, 
2. grep -w show the lines that match exactly to the release name # for ex. we'll see the lines only for CMSSW_12_2_0, not for the pre-releases
3. Write all lines into a text file
4. Loop over all the lines in the file
Every line has the form
CMSSW    CMSSW_12_2_0       /cvmfs/cms.cern.ch/slc7_amd64_gcc10/cms/cmssw/CMSSW_12_2_0

For more technical information, please check the script.

### Install the CMSSW environment 
/HGCTPGValidation/scripts/installCMSSW.sh $SCRAM_ARCH $REF_RELEASE $REMOTE $CHANGE_TARGET $CHANGE_TARGET $LABEL

This script uses specific procedure for installing a CMSSW project area. The same script is used for the validation of the target and fix branches.

### Produce data
/HGCTPGValidation/scripts/produceData.sh $LABEL $PROC_MODIFIER

The produceData.sh script invoques cmsDriver tool that uses a set of parameters to create a configuration file and run the CMSSW simulation. 
The parameters are hardcoded. There are two cases depending if the PROC_MODIFIER is empty or not.

### Create the validation_webpages.txt file
/HGCTPGValidation/scripts/writeToFile.py --dirname $data_dir/PR$CHANGE_ID --prnumber $CHANGE_ID --prtitle "$CHANGE_TITLE (from $CHANGE_AUTHOR, $CHANGE_URL)"

The writeToFile python script create and write into a text file. The file validation_webpages.txt is organised as following
PR# : “Title of the PR” (from “user”, “PR# URL”)
Dir1 : Title1
Dir2 : Title2
……

The first line will be displayed as a title on the webpage. 
The lines bellow correspond to each configuration. 
- The first part “Dir1” is the name of the directory containing the images for config1, (given in the “Display” stage of the Jenkins pipeline)
- The second part “Title1” corresponds to the title that will be displayed on the web page
“Dir1” and “Title1” can be any. They should be separated with “ : “ 


