### Project Goals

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

#### Situation

We are starting from scratch, so we have the opportunity to change the license and discuss if GPLv3 is the best choice

#### Context

> Open-source licenses are categorized as [copyleft](https://en.wikipedia.org/wiki/Copyleft) or [permissive](https://en.wikipedia.org/wiki/Permissive_software_license). Copyleft licenses require derivative works to include [source code](https://en.wikipedia.org/wiki/Source_code) under a copyleft license. Permissive licenses do not, and therefore the code can be used within proprietary software. Copyleft can be further divided into strong and weak depending on whether they define derivative works broadly or narrowly. (wikipedia)

> ![grafik](https://github.com/exasim-project/NeoFOAM/assets/16381681/d73da9d4-f0d9-4377-83fd-b00b71a28c8e)
(wikipedia)

MIT (permissive):
can be used proprietary and opensource projects without any restriction
* pro:
    * no legal restriction for users of this library 
    * compatibility with most licenses (or maybe all?)
    * commercial use possible (faster development of GUI and other UX features)
* cons:
    * will code be shared by third parties?
    * no use of GPL libraries
    * splitting of the top-level community( community that writes the applications) maybe?

GPLv3 (strong copy left):
using the library requires that the derived work (includes linking to it) has to be also under GPLv3. If you sell your library you also have to provide the source code which can be published by the seller (please confirm)
* pro:
    * library users have to release the source code (if the distribute the binaries)
    * linking to other GPL license
* cons:
    * this makes commercial use difficult (open source needs founding to have a healthy eco system)

MPL and LGPL ( weak copy left):
using the library requires you to publish the changes you made to the library (MPL:file-based and LGPL: project-based). It can be used in commercial software and other opensource projects. (MPL is less restrictive than LGPL)
* pro:
    * library users have to release the source code (if the modify the project)
    * commercial use possible (faster development of GUI and other UX features)
* cons:
    * no use of GPL libraries (please confirm)
    * splitting of the top-level community( community that writes the applications) maybe?

Conclusion:

Main questions:
* MIT/MPL would enable commercial CFD vendors to adapt the library. (from our point of view) Will they contribute to the code?
* Will commercial software projects (e.g. GUI sellers) invest in downstream projects (this library)?
* Faster adoption (Better GUI & UX) of the library: Will their customers (engineering companies) know that the use an open-source library under the hood?
* Does MIT or MPL/LGPL will results in a split community or more projects?

Main Bet:
Context: Engineering Companies will not be affected by the GPLv3 license. 
Will software companies other opensource projects, GUI vendors or CFD vendors  (--> weak copy left or MIT) outweigh the benefit of not linking to GPL projects?



### Build system (cmake)

* cmake --> supports c++ modules
* meson --> does not supports c++ modules (discussion is ongoing for 4 years; maybe switch in the future?)
    * pro: more user friendly than cmake

### Near term intermediate Goals

* attract more developers and start discussion
* involve more people in the architecture (small selected group at the start)

* Deliver a MVP shortly mid next year
    * external matrix support on CPU with the capability to support GPU assembly
    * multiple linear system backends: PETSC and GINKGO