# *artdaq* Release Notes 1.06.02 (17-Jul-2014)

The v1_06_xx releases of *artdaq* are targeted for the NOvA data-driven
trigger which needs an updated version of *art*, but doesn’t have a
strong opinion on which version of *artdaq* is used. As such, these
releases use the same version of *artdaq* code as [[Release Notes
1.05.10\|v1_05_10]], but are compiled against newer versions of *art*.

-   Previous version’s [[Release Notes 1.06.01\|release notes]]
-   Downloads: http://oink.fnal.gov/distro/packages/artdaq
-   Nodes where this release has been deployed:

## External Package Changes

-   [art
    v1_10_00b](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11000b)
    -   As part of this upgrade, we needed to modify
        makeFragmentGenerators to get LibraryManager from cetlib rather
        than art.

## *artdaq* **v1_06_02**

### New features:

-   none

### Bug fixes:

-   none

### Operational changes:

-   none

### Known issues:

-   One of the unit tests had to be commented out until we can determine
    why it isn’t compiling with the new *art* suite.
