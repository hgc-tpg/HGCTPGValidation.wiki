* HGC TPG CMSSW Validation
We created a multibranch pipeline job “HGC TPG CMSSW Validation” that triggers on PRs from origin and from forks in https://github.com/hgc-tpg/cmssw. This repository is scanned every minute.


* HGC TPG Validation Validation
A second  multibranch pipeline job “HGC TPG Validation Validation” was created. It runs every time the validation code is updated. It triggers on PRs from origin and from forks in https://github.com/hgc-tpg/HGCTPGValidation.git.


The main script launched by Jenkins is the Jenkinsfile, it is placed at the root of https://github.com/hgc-tpg/HGCTPGValidation.git repository.