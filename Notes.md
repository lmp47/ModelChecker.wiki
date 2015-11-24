### Week 5 - 6

* Updated Minisat interface to be more functional
    * New Solver type
      * Initially tried to have a record type contain the current Solver type (so that a Solver would
        would keep track of the number of variables it has), but this approach did not work
      * Wrote getLiterals that requires the number of variables to be specified (not ideal)
    * Updated partial IC3 implementation to work with the new interface
* Set up Cabal and the Minisat submodule
    * Included aiger.h and aiger.c (possibly not good to do this)
    * Seems to build fine except for an issue with hsc2hs
* Misc changes suggested by HLint

### Week 6 - 7

* Strengthening (based on CTI) portion of IC3 algorithm written
* Wrote example that requires strengthening to prove
    * Wrote in BLIF and used AIGER utilities to convert BLIF circuit into AIGER format
    * Debugging based on results from testing on the example in progress
        * Updating Minisat interface so that conflict vectors can be used for CTI
* Compared results with reference implementation
    * Agreement on all simple examples that do not require strengthening
    * Notes: README has wrong usage information; the reference implementation reads from stdin