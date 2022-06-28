We created a multibranch pipeline job “HGC TPG Automatic Validation” that trigger on PRs from origin and from forks 
in https://github.com/hgc-tpg/cmssw. This repository is scanned every minute.

The main script launched by Jenkins is the Jenkinsfile placed in the root of
https://github.com/hgc-tpg/HGCTPGValidation.git
This script for installing, running and testing the code to be integrated.



