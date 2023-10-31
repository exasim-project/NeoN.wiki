# Meeting Notes:

## Meeting (23.10.23)

Attendance:
* Henning Scheufler
* Gregor Olenik
### Project Goals (agreed)

* rewrite OpenFOAM cores to enable:
    * extensibility
    * developer-friendly
    * performant
    * testable
    * documented (developer facing) (see AMREX docs)
    * simpler support for end user features (GUI ...)
    * support for other numerical schemes (AMR FVM; vertex-centred FVM, FEM)
    * tooling
    * new core can break compatibility
    * transparent (document design decisions) --> enables change over time
        * PEP?

### Language choice

* c++ best choice now for HPC with a healthy HPC ecosystem 
* julia small community; binary are large
* look into carbon (or similar) in the futute
* rust not the best HPC ecosystem  

### Documentation choice (Open)

* jekyll website (current)
* sphinx
* Doxygen <-- only for c++ source code documentation

### License (Open)

* GPLv3 --> copy right derived from openfoam
* check multi license model (legal problems?)
* investigate the implications of the licensing choice

### Build system (cmake)

* cmake --> supports c++ modules
* meson --> does not supports c++ modules (discussion is ongoing for 4 years; maybe switch in the future)
    * pro: more user friendly than cmake

### Near term intermediate Goals (agreed)

* attract more developers and start discussion
* involve more people in the architecture (small selected group at the start)

* Deliver a MVP shortly mid next year
    * external matrix support on CPU with the capability to support GPU assembly
    * multiple linear system backends: PETSC and GINKGO



### Actions: 
* define the license
* decide on library name (NeoFOAM; FoamCore, .....)
* come up with an initial architecture to that fulfills the intermediate goal and enable the project goal