We set up a continuous integration (CI) with Jenkins. Two different jobs allow us
- to validate the HGCAL trigger primitives code in https://github.com/hgc-tpg/cmssw/..../L1Trigger/L1THGCal of CMSSW framework. 
- to validate the validation code itself https://github.com/hgc-tpg/HGCTPGValidation.

The main idea of the validation is to compare a “reference release” with a “test release”, where the reference release corresponds to a stable version of CMSSW code, while the “test release” corresponds to a code containing new developments or fixed code.

So, the validation of CMSSW code consists of comparing two sets of results. Each set is characterised by a CMSSW version, a GitHub remote and a particular branch using a validation code of hgc-tpg/master branch. The CMSSW release version is automatically detected from the target branch of the Pull Request. The same CMSSW version is used for the “reference” and for the “test” release. 

The validation of the code of validation uses the same CMSSW release and the same remote/branch. These information are given in the configuration file HGCTPGValidation/config/job_val_params.yaml.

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
