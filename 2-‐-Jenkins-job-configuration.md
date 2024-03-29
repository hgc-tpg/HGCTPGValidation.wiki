The configuration of the jobs is essential in Jenkins continuous integration. 
There are two main parts,

- Branch Sources: repository to be scanned 

and 

- Build Configuration: gives the information of the Jenkinsfile via the Remote Jenkinsfile Provider Plugin, tihs information includes a repository URL and the name of the Jenkinsfile.

 

## HGC TPG CMSSW Validation

We created a multibranch pipeline job “HGC TPG CMSSW Validation” that triggers on PRs from origin and from forks in https://github.com/hgc-tpg/cmssw. This repository is scanned every minute.

The main script launched by Jenkins is the Jenkinsfile, placed at master of https://github.com/hgc-tpg/HGCTPGValidation.git repository.

## HGC TPG Validation Validation

A second  multibranch pipeline job, “HGC TPG Validation Validation”, was created. It runs every time  when a PR is made. It triggers on PRs from origin in https://github.com/hgc-tpg/HGCTPGValidation.git.

In this job the Jenkinsfile that is used is the one placed at the changed branch. 




