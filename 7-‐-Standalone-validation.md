The HGCal TPG validation can be run in standalone mode with the script
``/HGCTPGValidation/scripts/standalone_hgctpg_validation.sh``

It is similar to the Jenkins pipeline and uses the same scripts and configuration files for the simulation.

The user should give some environment variables in the file ``/HGCTPGValidation/config/user_envvar.sh``. They correspond to the environment variables defined in the stages 'Set environment variables' and 'Build CMSSW Test release' of the Jenkins pipeline.

Variables relative to the CMSSW code target (reference) and change (test) branches:

``SCRAM_ARCH``

``REF_RELEASE``

``BASE_REMOTE``

``REMOTE``

``CHANGE_BRANCH``

``CHANGE_TARGET``

``CONFIG_SUBSET``

``CHANGE_ID``

``WEBPAGE_TITLE``

``LABEL_TEST='test'``

``LABEL_REF='ref'``

``DATA_DIR``

The validation code is installed by the user before running the standalone validation, so one can validate the changes in the CMSSW code or in the validation code.
