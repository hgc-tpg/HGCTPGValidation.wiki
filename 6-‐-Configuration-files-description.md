Configuration files


## General presentation 

The HGCAL TPG validation can be run over multiple sets of configurations defined in a yaml file. The name of the subset file (without the extension), stored in the directory HGCTPGValidation/config/, is given as argument to [produceData_multiconfiguration.py script](https://github.com/hgc-tpg/HGCTPGValidation/wiki/5-%E2%80%90-Scripts-description#produce-data)

## Detailed description
 
Each subset configuration file contains a **subset name**, **detailed description** and a **list of pairs of configurations**, one for the reference release, another for the test release.

In the example bellow, we have two pairs of configurations, the first one uses the ``default`` configuration for the reference and test releases, the second one, validation will compare validation results generated with ``bcstc`` configuration.
The configurations are described in yaml files and stored in the directory HGCTPGValidation/config/.

---

`subsetName: default subset`

`description: Default set of comparisons`

`configuration:`

    `- ref: default`

      `test: default`

    `- ref: bcstc`

      `test: bcstc`

