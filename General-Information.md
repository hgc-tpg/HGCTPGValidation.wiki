We set up a continuous integration (CI) with Jenkins. Two different jobs allow us
- to validate the HGCAL trigger primitives code in https://github.com/hgc-tpg/cmssw/..../L1Trigger/L1THGCal of CMSSW framework. 
- to validate the validation code itself https://github.com/hgc-tpg/HGCTPGValidation.


The CI flow of each job consists of two main parts:
* Two jobs created on the Jenkins server and the Jenkinsfile executed by the jobs, the jobs use the same Jenkinsfile
* The validation code containing all the scripts needed for the validation process


The validation results are available at the URLs:
* Validation page of the L1Trigger/L1THGCal of CMSSW => https://validation.llrhgcal.in2p3.fr/prod/
* Validation of the HGCTPGValidation code => https://validation.llrhgcal.in2p3.fr/valtest/ 
The two web pages are accessible from outside LLR network.


The latest version of the CI process includes two main improvements:
- the validation using multiple configurations
- the same Jenkinsfile manages the two types of validation mentioned above. 
