# *artdaq* Release Notes 1.12.04 (16-Oct-2014)

This version of *artdaq* can be built against *art* v1_12_02, v1_11_03,
or v1_10_00b (through *artdaq_core* v1_04_06). However, the standard
distributions available from scisoft.fnal.gov only include builds with
*art* v1_12_02 and v1_11_03.

It can also be build with *gcc* v4_9\_1 or v4_8\_2. However, the
distributions available from scisoft.fnal.gov primarily include builds
with *gcc* v4_9\_1.

For reference, the *e6* qualifier indicates *gcc* v4_9\_1, and *e5*
indicates *gcc* v4_8\_2.

The *s5* qualifier indicates *art* v1_12_02, *s4* indicates *art*
v1_11_03, and *s3* indicates *art* v1_10_00b.

Valid combinations of these two types of qualifiers are *e6:s5*,
*e6:s4*, *e5:s5*, *e5:s4*, and *e5:s3*.

And of course, *artdaq* can be built with the Infiniband or Ethernet MPI
libraries, and these are controlled by qualifiers *ib* and *eth*.

The default set of qualifiers for this version of *artdaq* is
*e6:s5:eth*.

-   Previous version’s [[Release Notes 1.12.03\|release notes]]
-   Downloads: http://scisoft.fnal.gov/scisoft/packages/artdaq/v1_12_04
-   Nodes where this release has been deployed:
    -   ds50.fnal.gov
    -   dsfr1 (LNGS), dsfr5 (LNGS), dsfr6 (FNAL)

## External Package Changes

-   [artdaq_core
    v1_04_06](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10406)
    -   [art
        v1_12_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11202)

## *artdaq* version:“v1_12_04”

### New features:

-   none

### Bug fixes:

-   Changes were made to the NetMonInput_source and NetMonOutput_module
    to prevent Aggregator crashes when using gcc 4.9.1 and the latest
    cetlib.
    -   Issue \#7114: The Aggregator crashes whne using e6:s5
    -   Issue \#7115: v1_07_03
        registry_via_id.h:cet::registry_via_id\<K,V\>::put(
        collection_type const & c ) SEGV

### Operational changes:

-   none

### Known issues:

-   none

## Dependent Package Notes

-   [artdaq_core
    v1_04_06](https://cdcvs.fnal.gov/redmine/projects/artdaq/wiki/Artdaq_core_Release_Notes_10406)
-   [art
    v1_12_02](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11202)
-   [art
    v1_11_03](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11103)
-   [art
    v1_10_00b](https://cdcvs.fnal.gov/redmine/projects/art/wiki/Release_Notes_11000b)
-   *gcc* v4_9\_1
-   *cetbuildtools* v4_02_02

To download and install the packages that are necessary for using
*artdaq* v1_12_04, the following steps can be used:

-   download the <code>pullProductsAD-v1_12_04</code> file from
    http://oink.fnal.gov/distro/packages/artdaq and copy it to the
    computer where you want to install the packages
-   change the permissions on the <code>pullProducts</code> file to make
    it executable:
    -   <code>‘chmod +x pullProductsAD-v1_12_04’</code>
-   run the <code>pullProducts</code> script, telling it the location of
    your “products” area, the software bundle that you want downloaded,
    and other parameters.
    -   this script downloads UPS product tar files to the current
        directory when it is run. Because of this, you may want to run
        the command from a directory that won’t be cluttered by the
        addition of a number of tar files. One option is to create a
        “tarfiles” subdirectory under your “products” area and run the
        command from there.
    -   the software bundles that are available can be found by running
        the <code>pullProductsAD-v1_12_04</code> script without any
        arguments and reading through the help information that is
        printed out. Some useful bundles for downloading *artdaq* are:
        -   “artdev” - this will download the required version of *art*
            and all of the software packages that it needs
        -   “artdaq_eth” - this will download the Ethernet variant of
            the *artdaq* package and all of the software packages that
            it needs (including *art*)
        -   “artdaq_ib” - the Infiniband variant of *artdaq*, etc.
    -   some examples:
        -   <code>‘pullProductsAD-v1_12_04 <products_area> slf6
            artdaq_eth e6 prof’</code>
        -   <code>‘pullProductsAD-v1_12_04 <products_area> slf6
            artdaq_ib e6 debug’</code>

Please note that these instructions will change to make use of an
improved <code>pullProducts</code> script with later releases of
*artdaq*.
