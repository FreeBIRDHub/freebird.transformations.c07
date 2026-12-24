# freebird.transformations.c07

SM Cubes 2.0 module in the v1.3.0 publication.

Repository: https://github.com/FreeBIRDHub/freebird.transformations.c07

Import `prototype_repo_manifest.json` using the standard module repository workflow.

The manifest declares this module and its immediate dependencies at the coordinated release tag.

Content is selected from [OpenSINT_COREP_SMC2](https://github.com/RBirdwatcher/OpenSINT_COREP_SMC2/tree/c4454fae9961686085f1bc4988bde0a777217051) and converted to the current SM Cubes 2.0 headers. `PUBLICATION_PROVENANCE.json` records the source revision, selection rule, conversions and payload checksums.

Each of the 870 cells selects the records of its datapoint and sums one figure the bank's credit risk engine has already calculated. A cell selects SA equity exposures (`EXPSR_CLSS` `1`); a cell on `TYPE_OF_RISK` `QX2013`, the total, also selects `QX2016` (credit risk) and `X1` (counterparty credit risk); a sum skips records whose figure is empty. `C07_INPUT_RECORDS.md` in freebird.input-extensions.c07 describes the records. BirdBench's `utils_infrastructure/c07_release/c07_population.py` wrote these three changes into the rules and routines.
