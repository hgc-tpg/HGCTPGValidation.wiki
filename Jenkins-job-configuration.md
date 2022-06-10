We created a multibranch pipeline job “HGC TPG Automatic Validation” that trigger on PRs from origin and from forks 
in https://github.com/hgc-tpg/cmssw.

We chose to turn off some notifications by checking on
- Suppress progress updates in jobs check
- Skip GitHub Source notification 

In fact, these notifications are irrelevant because we don’t use the default checkout. 

The main script launched by Jenkins is the Jenkinsfile placed in the root of
https://github.com/hgc-tpg/HGCTPGValidation.git

The repository https://github.com/hgc-tpg/cmssw is scanned every minutes.

Scripts description
The code used in the Jenkins job and in the validation can be find in the 
https://github.com/hgc-tpg/HGCTPGValidation
There is two main parts:
- a Jenkinsfile with the pipeline description.
- the directory /scripts containing all the scripts used in Jenkinsfile
