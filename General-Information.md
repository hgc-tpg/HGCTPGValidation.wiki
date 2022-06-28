We set up a continuous integration with Jenkins. The aim is 
- to check all Pull Requests done to https://github.com/hgc-tpg/cmssw
- install, compile the new code
- run the validation, produce and display the results.

The code used in the Jenkins job and in the validation can be find in the 
https://github.com/hgc-tpg/HGCTPGValidation

There are two main parts:
- the Jenkinsfile with the pipeline description
- the directory /scripts, containing all the scripts used in Jenkinsfile

The validation results are available at the URLs:
- Main validation page
https://llrhgcaltpgvalidation.in2p3.fr/

- Page for test results
https://test.llrhgcaltpgvalidation.in2p3.fr/

The two webpages are accessible from outside LLR network.