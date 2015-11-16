### Week 5 - 6

* Updated Minisat interface to be more functional
    * New Solver type
      * Initially tried to have a record type contain the current Solver type (so that a Solver would
        would keep track of the number of variables it has), but this approach did not work
    * Updated partial IC3 implementation to work with the new interface
      * Wrote getLiterals that requires the number of variables to be specified (not ideal)
* Set up Cabal and the Minisat submodule
    * Included aiger.h and aiger.c (possibly not good to do this)
    * Seems to build fine except for an issue with hsc2hs
* Misc changes suggested by HLint