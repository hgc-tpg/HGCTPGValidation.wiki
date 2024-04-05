We set up a continuous integration (CI) with Jenkins. Two different jobs allow us

- to validate the HGCAL trigger primitives code in the package /L1Trigger/L1THGCal of the CMSSW framework (https://github.com/hgc-tpg/cmssw) using a validation suite from https://github.com/hgc-tpg/HGCTPGValidation,

- to validate the [validation code](https://github.com/hgc-tpg/HGCTPGValidation) itself.

The main idea of the validation is to compare a “reference release” with a “test release”, where the reference release corresponds to a stable version of CMSSW code, while the “test release” corresponds to a code containing new developments or fixed code.

The validation of the CMSSW code consists of comparing two sets of results. The CI process is triggered by PullRequests (PR) into hgc-tpg/cmssw and each set is characterised by the PR properties (target and source branches in particular). The CMSSW release version is automatically detected from the target branch of the Pull Request. The same CMSSW version is used for the “reference” and for the “test” release. 

The validation of the code of validation uses the same CMSSW release and the same remote/branch for both reference and test sets. These information are given in the configuration file HGCTPGValidation/config/job_val_params.yaml.

The CI flow of each job has two main parts:
* A Jenkinsfile executed by the jobs
* The validation code containing all the scripts needed for the validation process


The validation gives the possibilities to run over multiple configuration subsets. Each subset includes a pair of configurations, for the test and for the reference releases. The files defining the subsets and the configurations are in the package HGCTPGValidation/config.

The validation results are available at the URLs:
* Validation page of the L1Trigger/L1THGCal of CMSSW => https://validation.llrhgcal.in2p3.fr/prod/
* Validation of the HGCTPGValidation code => https://validation.llrhgcal.in2p3.fr/valtest/ 