The configuration of the jobs is essential for the Jenkins continuous integration. 

There are two main parts:

- ``Branch Sources``: contains the name of the GitHub repository HTTPS URL to be scanned 

and 

- ``Build Configuration``: gives information about the Jenkinsfile via the Remote Jenkinsfile Provider Plugin, this includes the name of the Jenkinsfile and the repository URL where it is stored.

As mentioned in the [introductory part](https://github.com/hgc-tpg/HGCTPGValidation/wiki/1-%E2%80%90-General-Information), we created two main jobs, one for validating the HGCal TPG CMSSW code, another for validating the validation code. Each of these jobs has particular configuration that we will present below.

## HGC TPG CMSSW Validation

We created a multibranch pipeline job “HGC TPG CMSSW Validation” that triggers on PRs from origin and from forks in https://github.com/hgc-tpg/cmssw. When an event happens in this repository, Jenkins is informed and the job is triggered.

The main script launched by Jenkins is the Jenkinsfile, placed in the ``master`` branch of https://github.com/hgc-tpg/HGCTPGValidation.git repository.

## HGC TPG Validation Validation

A second  multibranch pipeline job, “HGC TPG Validation Validation”, was created. It triggers only on PRs from the origin  https://github.com/hgc-tpg/HGCTPGValidation.git. PRs from fork don't trigger the job for the validation of the validation. One should push the changed branch to the origin before creating the PR.

In this job, the Jenkinsfile that is used is the one placed in the changed branch.




