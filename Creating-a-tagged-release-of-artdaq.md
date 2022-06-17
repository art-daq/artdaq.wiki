# Creating a tagged release of *artdaq*

This procedure outlines the steps necessary to create a new tagged
release of *artdaq* and related products.

## Release Checklist

Use this matrix to help keep track of the status of each product through
the release cycle. Products are **listed in build-dependency order**
(i.e. by following this order, you should have all artdaq dependencies
built by the time you get to each package)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| \| \| \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| \| \| \|
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| \| \| \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| \| \| \|
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| \| \| \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_pcp_mmv_plugin \| \| \| \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 7.\| artdaq \| \| \| \|
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| \| \| \|
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| \| \| \|
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| \| \| \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| \| \| \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| \| \| \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_demo_hdf5 \| \| \| \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

Key product deps:  
\|/2.No.\|/2. Product \|\2=. Version \|  
\|current \| next\|  
\|1.\| art \| \| \|  
\|2.\|cetbuildtools\| \| \|

## Help Hint

Assuming the head of develop is the starting point of many of the
packages, the demo script can be used to  
fetch several of the software packages and does the required ‘git flow
init’ for them.

    wget https://cdcvs.fnal.gov/redmine/projects/artdaq-demo/repository/revisions/develop/raw/tools/quick-mrb-start.sh
    chmod +x quick-mrb-start.sh
    ./quick-mrb-start.sh --develop -w

Also, if the head is the starting point, a compile will be done.

## Per-package Instructions

1.  Ensure that target version builds correctly (In most cases, this
    will be develop branch)
2.  Determine next version number (For point releases,
    `git tag -l --sort creatordate`, use next available version number),
    record in tracking matrix
3.  Use gitflow to create release branch
    (`git flow release start $version`) (`git flow init` will be
    required if git clone, as opposed to mrb gitCheckout, was used.)
4.  Increment version numbers in product_deps (Make sure to do the
    “parent” line, “defaultquals” and any dependent products)
5.  Add any new qualifiers to table in product_deps, commit any changes
    (`git commit -am"Update product version numbers"`)
6.  Tag version
    (`git flow release finish $version;git push --all; git push --tags`),
    Use “<product> <version>” for tag message when asked. Check “Tag
    Applied” in tracking matrix. Note: changes in release branch
    are/will be merged into develop by the `release finish`.
7.  Add release notes wiki page and add/update redmine issues for all
    changes.(`git diff ${previous_version}`, use best judgement), Check
    “Release Notes” in tracking matrix

## Creating Jenkins bundle configurations

1.  Check out [build-framework, for_artdaq
    branch](https://cdcvs.fnal.gov/redmine/projects/build-framework/repository?utf8=✓&rev=for_artdaq)
    `git clone -b for_artdaq ssh://p-build-framework`cdcvs.fnal.gov/cvs/projects/build-framework@
2.  Edit CMakeLists.txt and update versions of all artdaq products, and
    any new dependencies
3.  Check in changes, and apply tag
        git tag artdaq-v$version
4.  Add new qualifiers as appropriate to art_externals/artdaq.in,
    artdaq-cfg.in, artdaq_demo.in, artdaq_demo-cfg.in
5.  In another directory, run `cmake <build-framework dir>`
6.  Upload product cfgs to SciSoft  
    Use copyToSciSoft script, available at
    http://scisoft.fnal.gov/scisoft/bundles/tools/copyToSciSoft.
        perl <(curl -s http://scisoft.fnal.gov/scisoft/bundles/tools/copyToSciSoft) artdaq-*$dotver*
7.  Attempt build of artdaq bundle on Jenkins. Fix issues as/if they
    appear.
    1.  goto https://buildmaster.fnal.gov/, if “tbrooks” appears in
        top-right corner, get a CILogon certificate from
        https://cilogon.org
    2.  click artdaq-release-build
    3.  click “Build with Parameters” on left
    4.  change version
    5.  click “Build”
8.  Fill out [[Artdaq_Release_testing_documentation_and_results]]
    for new release
9.  copy from Jenkins to scisoft:
    1.  mkdir tmp;cd tmp
    2.  Using the copyFromJenkins script
        [here](http://scisoft.fnal.gov/scisoft/bundles/tools/copyFromJenkins)
        run
            copyFromJenkins -q [qualifiers from Jenkins page, e.g.] -q s46-e10 -q s46-e14 artdaq-release-build
    3.  copyToSciSoft **.bz2**.txt

# Tagged Releases

## *artdaq* v3_11_02 (All packages additionally tagged with “artdaq-v3_11_02”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_17_03 \| v3_17_04 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_08_01 \| v3_08_04 \|=. X \|=.
[[Release_Notes\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_07_01 \| v1_07_02 \|=. X \|=.
[[artdaq-utilities:\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_07_01 \| v1_07_02 \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_04_01 \| v1_04_02 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_pcp_mmv_plugin \| v1_02_01 \| v1_02_02 \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 7.\| artdaq \| v3_11_01 \| v3_11_02 \|=. X \|=.
[[Release_Notes_31102\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_09_01 \| v1_09_02 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_11_01 \| v3_11_02 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_05_09 \| v1_06_01 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_11_01_01 \| v3_11_02 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_02_02 \| v1_02_02 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_demo_hdf5 \| v1_03_01 \| v1_03_02 \|=. X \|=.
[[artdaq-demo:Artdaq-demo-hdf5\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_11_01 (All packages additionally tagged with “artdaq-v3_11_01”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_17_03 \| v3_17_03 \|=. X \|=.
[[trace:Release_Notes_31703\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_08_00 \| v3_08_01 \|=. X \|=.
[[Release_Notes\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_07_00 \| v1_07_01 \|=. X \|=.
[[artdaq-utilities:\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_07_00 \| v1_07_01 \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_04_00 \| v1_04_01 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_pcp_mmv_plugin \| v1_02_00 \| v1_02_01 \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 7.\| artdaq \| v3_11_00 \| v3_11_01 \|=. X \|=.
[[Release_Notes_31101\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_09_00 \| v1_09_01 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_11_00 \| v3_11_01 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_05_07 \| v1_05_09 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_11_00 \| v3_11_01_01 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_02_02 \| v1_02_02 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_demo_hdf5 \| v1_03_00 \| v1_03_01 \|=. X \|=.
[[artdaq-demo:Artdaq-demo-hdf5\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_11_00 (All packages additioanlly tagged with “artdaq-v3_11_00”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_17_01 \| v3_17_03 \|=. X \|=.
[[trace:Release_Notes_31703\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_07_05 \| v3_08_00 \|=. X \|=.
[[Artdaq_core_Release_Notes_30800\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_06_03 \| v1_07_00 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10700\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_06_03 \| v1_07_00 \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_03_03 \| v1_04_00 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_pcp_mmv_plugin \| v1_01_03 \| v1_02_00 \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 7.\| artdaq \| v3_10_03 \| v3_11_00 \|=. X \|=.
[[Release_Notes_31100\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_08_03 \| v1_09_00 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_10_03 \| v3_11_00 \|=. X \|=.
[[artdaq-demo:Release_Notes_31100\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_05_06 \| v1_05_07 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_10_03_01 \| v3_11_00 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_02_02 \| v1_02_02 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_demo_hdf5 \| v1_02_03 \| v1_03_00 \|=. X \|=.
[[artdaq-demo:Artdaq-demo-hdf5\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_10_03 (All packages additioanlly tagged with “artdaq-v3_10_03”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_17_01 \| v3_17_01 \|=. X \|=.
[[trace:Release_Notes_31701\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_07_03 \| v3_07_05 \|=. X \|=.
[[Artdaq_core_Release_Notes_30705\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_06_02 \| v1_06_03 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10603\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_06_02 \| v1_06_03 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10603\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_03_02 \| v1_03_03 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_03_02 \| v1_03_03 \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_01_02 \| v1_01_03 \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_10_02 \| v3_10_03 \|=. X \|=.
[[Release_Notes_31003\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_08_02 \| v1_08_03 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_10_02 \| v3_10_03 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_05_04 \| v1_05_06 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_10_02 \| v3_10_03_01 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_02_02 \| v1_02_02 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_01_02 \| v1_01_03 \|=. X \|=.
[[artdaq-utilities:artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \| v1_02_02 \| v1_02_03 \|=. X \|=.
[[artdaq-demo:Artdaq-demo-hdf5\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_10_02 (All packages additioanlly tagged with “artdaq-v3_10_02”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_17_01 \| v3_17_01 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_07_01 \| v3_07_03 \|=. X \|
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_06_01 \| v1_06_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_06_01 \| v1_06_02 \|=. X \|
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_03_01 \| v1_03_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_03_01 \| v1_03_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_01_01 \| v1_01_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_10_01 \| v3_10_02 \|=. X \|
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_08_01 \| v1_08_02 \|=. X \|
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_10_01 \| v3_10_02 \|=. X \|
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_05_02 \| v1_05_04 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_10_01 \| v3_10_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_02_02 \| v1_02_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_01_01 \| v1_01_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \| v1_02_01 \| v1_02_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_10_01 (All packages additioanlly tagged with “artdaq-v3_10_01”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_17_01 \| v3_17_01 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_07_00 \| v3_07_01 \|=. X \|
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_06_00 \| v1_06_01 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_06_00 \| v1_06_01 \|=. X \|
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_03_00 \| v1_03_01 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_03_00 \| v1_03_01 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_01_00 \| v1_01_01 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_10_00 \| v3_10_01 \|=. X \|
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_08_00 \| v1_08_01 \|=. X \|
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_10_00 \| v3_10_01 \|=. X \|
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_05_00 \| v1_05_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_10_00 \| v3_10_01 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_02_02 \| v1_02_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_01_00 \| v1_01_01 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \| v1_02_00 \| v1_02_01 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_10_00 (All packages additioanlly tagged with “artdaq-v3_10_00”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_17_01 \| v3_17_01 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_06_12 \| v3_07_00 \|=. X \|
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_11 \| v1_06_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_05_06 \| v1_06_00 \|=. X \|
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_18 \| v1_03_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_24 \| v1_03_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_09 \| v1_01_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_09_06 \| v3_10_00 \|=. X \|
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_07_05 \| v1_08_00 \|=. X \|
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_09_06 \| v3_10_00 \|=. X \|
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_93 \| v1_05_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_09_08 \| v3_10_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_02_02 \| v1_02_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_19 \| v1_01_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \| v1_01_05 \| v1_02_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_09_06 (All packages additionally tagged with “artdaq-v3_09_06”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_17_01 \| v3_17_01 \|=. X \|=.
[[trace:Release_Notes_31701\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_06_10 \| v3_06_12 \|=. X \|=.
[[Artdaq_core_Release_Notes_30612\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_11 \| v1_05_11 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10511\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_05_05 \| v1_05_06 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10506\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_18 \| v1_02_18 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_24 \| v1_02_24 \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_09 \| v1_00_09 \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_09_05 \| v3_09_06 \|=. X \|=.
[[Release_Notes_30906\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_07_04 \| v1_07_05 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_09_05 \| v3_09_06 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_93 \| v1_04_93 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_09_05 \| v3_09_08 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_02_02 \| v1_02_02 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_18 \| v1_00_19 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \| v1_01_04 \| v1_01_05 \|=. X \|=.
[[artdaq-demo:Artdaq-demo-hdf5\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_09_05 (All packages additionally tagged with “artdaq-v3_09_05”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_16_02 \| v3_17_01 \|=. X \|=.
[[trace:Release_Notes_31701\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_06_08 \| v3_06_10 \|=. X \|=.
[[Artdaq_core_Release_Notes_30610\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_10 \| v1_05_11 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10511\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_05_04 \| v1_05_05 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10505\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_17 \| v1_02_18 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_23 \| v1_02_24 \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_08 \| v1_00_09 \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_09_04 \| v3_09_05 \|=. X \|=.
[[Release_Notes_30905\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_07_03 \| v1_07_04 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_09_04 \| v3_09_05 \|=. X \|=.
[[artdaq-demo:Release_Notes_30905\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_91 \| v1_04_93 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_09_04 \| v3_09_05 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_02_02 \| v1_02_02 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_17 \| v1_00_18 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \| v1_01_03 \| v1_01_04 \|=. X \|=.
[[artdaq-demo:Artdaq-demo-hdf5\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_09_04 (All packages additionally tagged with “artdaq-v3_09_04”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\| previous \| new \|  
\| 1.\| TRACE \| v3_16_02 \| v3_16_02 \|=. X \|=.
[[trace:Release_Notes_31602\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_06_05 \| v3_06_08 \|=. X \|=.
[[Artdaq_core_Release_Notes_30608\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_09 \| v1_05_10 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10510\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_05_03 \| v1_05_04 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10504\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_16 \| v1_02_17 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_22 \| v1_02_23 \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_07 \| v1_00_08 \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_09_03 \| v3_09_04 \|=. X \|=.
[[Release_Notes_30904\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_07_02 \| v1_07_03 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_09_03 \| v3_09_04 \|=. X \|=.
[[artdaq-demo:Release_Notes_30904\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_90 \| v1_04_91 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_09_03 \| v3_09_04 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_02_02 \| v1_02_02 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_16 \| v1_00_17 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \| v1_01_02 \| v1_01_03 \|=. X \|=.
[[artdaq-demo:Artdaq-demo-hdf5\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

Doxygen API Documentation is
[here](https://artdaq.fnal.gov/Doxygen/v3_09_04/)  
Integration test results are
[[Artdaq_Release_testing_documentation_and_results#v3_09_04\|here]]

## *artdaq* v3_09_03 (All packages additionally tagged with “artdaq-v3_09_03”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_16_00 \| v3_16_02 \|=. X \|=.
[[trace:Release_Notes_31602\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_06_03 \| v3_06_05 \|=. X \|=.
[[Artdaq_core_Release_Notes_30605\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_08 \| v1_05_09 \|=. X \|=.
[[artdaq-utilities:\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_05_02 \| v1_05_03 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10503\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_15 \| v1_02_16 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_21 \| v1_02_22 \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_06 \| v1_00_07 \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_09_02 \| v3_09_03 \|=. X \|=.
[[Release_Notes_30903\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_07_01 \| v1_07_02 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_09_02 \| v3_09_03 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_89 \| v1_04_90 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_09_02 \| v3_09_03 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_02_01 \| v1_02_02 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_15 \| v1_00_16 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \| v1_01_01 \| v1_01_02 \|=. X \|=.
[[artdaq-demo:Artdaq-demo-hdf5\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

Doxygen API Documentation is
[here](https://artdaq.fnal.gov/Doxygen/v3_09_03/)  
Integration test results are
[[Artdaq_Release_testing_documentation_and_results#v3_09_03\|here]]

## *artdaq* v3_09_02 (All packages additionally tagged with “artdaq-v3_09_02”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous \| new\|  
\| 1.\| TRACE \| v3_15_09 \| v3_16_00 \|=. X \|=.
[[trace:Release_Notes_31600\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_06_01 \| v3_06_03 \|=. X \|=.
[[Artdaq_core_Release_Notes_30603\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_07 \| v1_05_08 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10508\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_05_01 \| v1_05_02 \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_14 \| v1_02_15 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_20a \| v1_02_21 \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_05a \| v1_00_06 \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_09_01 \| v3_09_02 \|=. X \|=.
[[Release_Notes_30902\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_07_00a \| v1_07_01 \|=. X \|=.
[[artdaq-core-demo:Artdaq_core_demo_Release_Notes_10701\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_09_01 \| v3_09_02 \|=. X \|=.
[[artdaq-demo:Release_Notes_30902\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_88 \| v1_04_89 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_09_01 \| v3_09_02 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_02_01 \| v1_02_01 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_14a \| v1_00_15 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \| v1_01_00a \| v1_01_01 \|=. X \|=.
[[artdaq-demo:Artdaq-demo-hdf5\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_09_01 (All packages additionally tagged with “artdaq-v3_09_01”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_15_09 \| v3_15_09 \|=. X \|=.
[[trace:Release_Notes_31509\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_06_00 \| v3_06_01 \|=. X \|=.
[[Artdaq_core_Release_Notes_30601\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_06 \| v1_05_07 \|=. X \|=.
[[artdaq-utilities:\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_05_00 \| v1_05_01 \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_13 \| v1_02_14 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_20 \| v1_02_20a \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_05 \| v1_00_05a \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_09_00 \| v3_09_01 \|=. X \|=.
[[Release_Notes_30901\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_07_00 \| v1_07_00a \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_09_00 \| v3_09_01 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_86 \| v1_04_88 \|=. X \| \|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_09_00 \| v3_09_01 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_02_01 \| v1_02_01 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_14 \| v1_00_14a \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \| v1_01_00 \| v1_01_00a \|=. X \|=.
[[artdaq-demo:Artdaq-demo-hdf5\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_09_00 (All packages additionally tagged with “artdaq-v3_09_00”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_15_07 \| v3_15_09 \|=. X \|=.
[[trace:Release_Notes_31509\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_05_14 \| v3_06_00 \|=. X \|=.
[[Artdaq_core_Release_Notes_30600\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_05 \| v1_05_06 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10506\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_04_01 \| v1_05_00 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10500\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_12 \| v1_02_13 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_19 \| v1_02_20 \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_04 \| v1_00_05 \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_08_00 \| v3_09_00 \|=. X \|=.
[[Release_Notes_30900\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_06_20 \| v1_07_00 \|=. X \|=.
[[artdaq-core-demo:Artdaq_core_demo_Release_Notes_10700\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_08_00 \| v3_09_00 \|=. X \|=.
[[artdaq-demo:Release_Notes_30900\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_84 \| v1_04_86 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_08_00 \| v3_09_00 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_02_00 \| v1_02_01 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_13 \| v1_00_14 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin_Release_Notes_10014\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \| v1_00_00 \| v1_01_00 \|=. X \|=.
[[artdaq-demo:Artdaq_demo_hd5_Release_Notes_10100\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5
\|

## *artdaq* v3_08_00 (All packages additionally tagged with “artdaq-v3_08_00”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_15_05 \| v3_15_07 \|=. X \|=.
[[trace:Release_Notes_31507\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_05_10 \| v3_05_14 \|=. X \|=.
[[Artdaq_core_Release_Notes_30514\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_04 \| v1_05_05 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10505\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_04_00 \| v1_04_01 \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_11 \| v1_02_12 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_18 \| v1_02_19 \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_03 \| v1_00_04 \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_07_02 \| v3_08_00 \|=. X \|=.
[[Release_Notes_30800\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_06_19 \| v1_06_20 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_07_02 \| v3_08_00 \|=. X \|=.
[[artdaq-demo:Release_Notes_30800\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_83 \| v1_04_84 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_07_02 \| v3_08_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_01_07 \| v1_02_00 \|=. X \|=.
[[artdaq-utilities:Artdaq_node_server_Release_Notes_10200\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_12 \| v1_00_13 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|  
\|15.\| artdaq_demo_hdf5 \|=. N/A \| v1_00_00 \|=. X \|=.
[[artdaq-demo:Artdaq_demo_hd5_Release_Notes_10000\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo-hdf5 \|

## *artdaq* v3_07_02 (All packages additionally tagged with “artdaq-v3_07_02”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_15_05 \| v3_15_05 \|=. X \|=.
[[trace:Release_Notes_31505\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_05_09 \| v3_05_10 \|=. X \|=.
[[Artdaq_core_Release_Notes_30510\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_03 \| v1_05_04 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10504\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_08 \| v1_04_00 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10400\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_10 \| v1_02_11 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_17 \| v1_02_18 \|=. X \|=.
[[artdaq-utilities:artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_02 \| v1_00_03 \|=. X \|=.
[[artdaq-utilities:artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_07_01 \| v3_07_02 \|=. X \|=.
[[Release_Notes_30702\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_06_18 \| v1_06_19 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_07_01 \| v3_07_02 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_80 \| v1_04_83 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_07_00 \| v3_07_02 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_01_07 \| v1_01_07 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_11 \| v1_00_12 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_07_01 (All packages additionally tagged with “artdaq-v3_07_01”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_15_03 \| v3_15_05 \|=. X \|=.
[[trace:Release_Notes_31505\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_05_07 \| v3_05_09 \|=. X \|=.
[[Artdaq_core_Release_Notes_30509\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_02 \| v1_05_03 \|=. X \|=.
[[artdaq-utilities:\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_07 \| v1_03_08 \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_09 \| v1_02_10 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_16 \| v1_02_17 \|=. X \|=.
[[artdaq-utilities:artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_01 \| v1_00_02 \|=. X \|=.
[[artdaq-utilities:artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_07_00 \| v3_07_01 \|=. X \|=.
[[Release_Notes_30701\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_06_17 \| v1_06_18 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_07_00 \| v3_07_01 \|=. X \|=.
[[artdaq-demo:Release_Notes_30701\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_77 \| v1_04_80 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_06_02 \| v3_07_00 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_01_06 \| v1_01_07 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_10 \| v1_00_11 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_07_00 (All packages additionally tagged with “artdaq-v3_07_00”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_15_03 \| v3_15_05 \|=. X \|=.
[[trace:Release_Notes_31505\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_05_07 \| v3_05_09 \|=. X \|=.
[[Artdaq_core_Release_Notes_30509\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_02 \| v1_05_03 \|=. X \|=.
[[artdaq-utilities:\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_07 \| v1_03_08 \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_09 \| v1_02_10 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_16 \| v1_02_17 \|=. X \|=.
[[artdaq-utilities:artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_01 \| v1_00_02 \|=. X \|=.
[[artdaq-utilities:artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_06_02 \| v3_07_00 \|=. X \|=.
[[Release_Notes_30700\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_06_17 \| v1_06_18 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_06_02 \| v3_07_00 \|=. X \|=.
[[artdaq-demo:Release_Notes_30700\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_77 \| v1_04_80 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_06_02 \| v3_07_00 \|=. X \|=.
[[artdaq-utilities:Artdaq-daqinterface\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_01_06 \| v1_01_07 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_09 \| v1_00_10 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_06_02 (All packages additionally tagged with “artdaq-v3_06_02”

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_15_02 \| v3_15_03 \|=. X \|=.
[[TRACE:Release_Notes_31503\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_05_03 \| v3_05_07 \|=. X \|=.
[[Artdaq_core_Release_Notes_30507\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_01 \| v1_05_02 \|=. X \|=.
[[artdaq-utilities:\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_06 \| v1_03_07 \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_08a \| v1_02_09 \|=. X \|=.
[[artdaq-utilities:artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_15 \| v1_02_16 \|=. X \|=.
[[artdaq-utilities:artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_00b \| v1_00_01 \|=. X \|=.
[[artdaq-utilities:artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_06_01 \| v3_06_02 \|=. X \|=.
[[Release_Notes_3.06.02\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_06_16 \| v1_06_17 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_06_01 \| v3_06_02 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_76 \| v1_04_77 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_06_01 \| v3_06_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_01_05a \| v1_01_06 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_08a \| v1_00_09 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_06_01 (All packages additionally tagged with “artdaq-v3_06_01”

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_14_02 \| v3_15_02 \|=. X \|=.
[[TRACE:Release_Notes_31502\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_05_00 \| v3_05_03 \|=. X \|=.
[[Artdaq_core_Release_Notes_30503\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_05_00 \| v1_05_01 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10501\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_05 \| v1_03_06 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10306\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_08 \| v1_02_08a \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_14a \| v1_02_15 \|=. X \|=.
[[artdaq-utilities:Artdaq_ganglia_plugin_Release_Notes_10215\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_00a \| v1_00_00b \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_06_00 \| v3_06_01 \|=. X \|=.
[[Release_Notes_30601\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_06_15 \| v1_06_16 \|=. X \|=.
[[artdaq-core-demo:Artdaq_core_demo_Release_Notes_10616\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_06_00 \| v3_06_01 \|=. X \|=.
[[artdaq-demo:Release_Notes_30601\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_74 \| v1_04_76 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_06_00 \| v3_06_01 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_01_05 \| v1_01_05a \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_08 \| v1_00_08a \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_06_00 (All packages additionally tagged with “artdaq-v3_06_00”

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_13_13 \| v3_14_02 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_04_16 \| v3_05_00 \|=. X \|=.
[[Artdaq_core_Release_Notes_30500\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_11 \| v1_05_00 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10500\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_04 \| v1_03_05 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10305\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_07 \| v1_02_08 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_14 \| v1_02_14a \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| v1_00_00 \| v1_00_00a \|=. X \|=.
[[artdaq-utilities:Artdaq-pcp-mmv-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_05_00 \| v3_06_00 \|=. X \|=.
[[Release_Notes_30600\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_06_14 \| v1_06_15 \|=. X \|=.
[[artdaq-core-demo:Artdaq_core_demo_Release_Notes_10615\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_05_00 \| v3_06_00 \|=. X \|=.
[[artdaq-demo:Release_Notes_30600\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_71 \| v1_04_74 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_05_00 \| v3_06_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_01_04 \| v1_01_05 \|=. X \|=.
[[artdaq-utilities:Artdaq_node_server_Release_Notes_10105\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_07 \| v1_00_08 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin_Release_Notes_10008\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_05_00 (All packages additionally tagged with “artdaq-v3_05_00”

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\| previous \| new\|  
\| 1.\| TRACE \| v3_13_12 \| v3_13_13 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_04_11 \| v3_04_16 \|=. X \|=.
[[Artdaq_core_Release_Notes_30416\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_10 \| v1_04_11 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10411\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_03a \| v1_03_04 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10304\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_06a \| v1_02_07 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_13 \| v1_02_14 \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq_pcp_mmv_plugin \| N/A \| v1_00_00 \|=. X \|=.
[[artdaq-utilities:Artdaq_pcp_mmv_plugin_Release_Notes_10000\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-pcp-mmv-plugin
\|  
\| 8.\| artdaq \| v3_04_01 \| v3_05_00 \|=. X \|=.
[[Release_Notes_30500\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 9.\| artdaq_core_demo \| v1_06_13 \| v1_06_14 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\|10.\| artdaq_demo \| v3_04_01 \| v3_05_00 \|=. X \|=.
[[artdaq-demo:Release_Notes_30500\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|11.\| artdaq_database \| v1_04_70 \| v1_04_71 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|12.\| artdaq_daqinterface \| v3_04_01 \| v3_05_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|13.\| artdaq_node_server \| v1_01_03 \| v1_01_04 \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|14.\| artdaq_mpich_plugin \| v1_00_06a \| v1_00_07 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin_Release_Notes_10007\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_04_01 (All packages additionally tagged with “artdaq-v3_04_01”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_13_12 \| v3_13_12 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_04_11 \| v3_04_11 \|=. X \|=.
[[Artdaq_core_Release_Notes_30411\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_10 \| v1_04_10 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10410\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_03a \| v1_03_03a \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_06a \| v1_02_06a \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_13 \| v1_02_13 \|=. X \|=.
[[artdaq-utilities:Artdaq_ganglia_plugin_Release_Notes_10213\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v3_04_00 \| v3_04_01 \|=. X \|=.
[[Release_Notes_30401\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_13 \| v1_06_13 \|=. X \|=.
[[artdaq-core-demo:Artdaq_core_demo_Release_Notes_10613\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_04_00 \| v3_04_01 \|=. X \|=.
[[artdaq-demo:Release_Notes_30401\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_70 \| v1_04_70 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_04_00 \| v3_04_01 \|=. X \|=.
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_01_03 \| v1_01_03 \|=. X \|=.
[[artdaq-utilities:Artdaq_node_server_Release_Notes_10103\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_mpich_plugin \| v1_00_06 \| v1_00_06a \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_04_00 (All packages additionally tagged with “artdaq-v3_04_00”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_13_11 \| v3_13_12 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_04_09 \| v3_04_11 \|=. X \|=.
[[Artdaq_core_Release_Notes_30411\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_09 \| v1_04_10 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10410\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_03 \| v1_03_03a \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_06 \| v1_02_06a \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_12 \| v1_02_13 \|=. X \|=.
[[artdaq-utilities:Artdaq_ganglia_plugin_Release_Notes_10213\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v3_03_02 \| v3_04_00 \|=. X \|=.
[[Release_Notes_30400\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_12b \| v1_06_13 \|=. X \|=.
[[artdaq-core-demo:Artdaq_core_demo_Release_Notes_10613\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_03_02 \| v3_04_00 \|=. X \|=.
[[artdaq-demo:Release_Notes_30400\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_69 \| v1_04_70 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_03_02 \| v3_04_00 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_daqinterface_Release_Notes_30400\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_01_02 \| v1_01_03 \|=. X \|=.
[[artdaq-utilities:Artdaq_node_server_Release_Notes_10103\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_mpich_plugin \| v1_00_05 \| v1_00_06 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin_Release_Notes_10006\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_03_02 (All packages additionally tagged with “artdaq-v3_03_02”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_13_07 \| v3_13_11 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_04_03 \| v3_04_09 \|=. X \|=.
[[Artdaq_core_Release_Notes_30409\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_08 \| v1_04_09 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10409\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_02a \| v1_03_03 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10303\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_05b \| v1_02_06 \|=. X \|=.
[[artdaq-utilities:Artdaq_epics_plugin_Release_Notes_10206\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_11b \| v1_02_12 \|=. X \|=.
[[artdaq-utilities:Artdaq_ganglia_plugin_Release_Notes_10212\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v3_03_01 \| v3_03_02 \|=. X \|=.
[[Release_Notes_30302\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_12a \| v1_06_12b \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_03_01 \| v3_03_02 \|=. X \|=.
[[artdaq-demo:Release_Notes_30302\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_66 \| v1_04_69 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_03_01 \| v3_03_02 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_daqinterface_Release_Notes_30302\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_01_01c \| v1_01_02 \|=. X \|=.
[[artdaq-utilities:Artdaq_node_server_Release_Notes_10102\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_mpich_plugin \| v1_00_04 \| v1_00_05 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin_Release_Notes_10005\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_03_01 (All packages additionally tagged with tag “artdaq-v3_03_01”)

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_13_07 \| v3_13_07 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_04_02 \| v3_04_03 \|=. X \|=.
[[Artdaq_core_Release_Notes_30403\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_08 \| v1_04_08 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10408\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_02a \| v1_03_02a \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_05b \| v1_02_05b \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_11b \| v1_02_11b \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v3_03_00 \| v3_03_01 \|=. X \|=.
[[Release_Notes_30301\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_12 \| v1_06_12a \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_03_00 \| v3_03_01 \|=. X \|=.
[[artdaq-demo:Release_Notes_30301\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_61 \| v1_04_66 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_03_00 \| v3_03_01 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_01_01b \| v1_01_01c \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_mpich_plugin \| v1_00_03 \| v1_00_04 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin_Release_Notes_10004\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_03_00

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|previous\| new\|  
\| 1.\| TRACE \| v3_13_07 \| v3_13_07 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_03_00 \| v3_04_02 \|=. X \|=.
[[Artdaq_core_Release_Notes_30402\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_07 \| v1_04_08 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10408\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_02 \| v1_03_02a \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_05a \| v1_02_05b \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_11a \| v1_02_11b \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v3_02_01 \| v3_03_00 \|=. X \|=.
[[Release_Notes_30300\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_11 \| v1_06_12 \|=. X \|=.
[[artdaq-core-demo:artdaq_core_demo_Release_Notes_10612\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_02_01 \| v3_03_00 \|=. X \|=.
[[artdaq-demo:Release_Notes_30300\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_55 \| v1_04_61 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_02_01 \| v3_03_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_01_01a \| v1_01_01b \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_mpich_plugin \| v1_00_02 \| v1_00_03 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin_Release_Notes_10003\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_02_01

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|current \| next\|  
\| 1.\| TRACE \| v3_13_07 \| v3_13_09 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_02_01 \| v3_03_00 \|=. X \|=.
[[Artdaq_core_Release_Notes_30300\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_06 \| v1_04_07 \|=. X \|=.
[[artdaq-utilities:Artdaq_utilities_Release_Notes_10407\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_01 \| v1_03_02 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10302\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_05 \| v1_02_05a \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_11 \| v1_02_11a \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v3_02_00 \| v3_02_01 \|=. X \|=.
[[Release_Notes_30201\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_10 \| v1_06_11 \|=. X \|=.
[[artdaq-demo:\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_02_00 \| v3_02_01 \|=. X \|=.
[[artdaq-demo:Release_Notes_30201\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_54 \| v1_04_55 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_02_00 \| v3_02_01 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_01_01 \| v1_01_01a \|=. X \|=.
[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_mpich_plugin \| v1_00_01 \| v1_00_02 \|=. X \|=.
[[artdaq-utilities:Artdaq-mpich-plugin_Release_Notes_10002\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_02_00

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|current \| next\|  
\| 1.\| TRACE \| v3_13_06 \| v3_13_07 \|=. X
\|=.[[trace:Release_Notes_31307\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_02_00 \| v3_02_01 \|=. X
\|=.[[Artdaq_core_Release_Notes_30201\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_05 \| v1_04_06 \|=. X
\|=.[[artdaq-utilities:Artdaq_utilities_Release_Notes_10406\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_03_00 \| v1_03_01 \|=. X \|=.
[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_04 \| v1_02_05 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_10 \| v1_02_11 \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v3_01_00 \| v3_02_00 \|=. X
\|=.[[Release_Notes_30200\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_09 \| v1_06_10 \|=. X
\|=.[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_01_00 \| v3_02_00 \|=. X
\|=.[[Release_Notes_30200\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_48 \| v1_04_54 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_01_00 \| v3_02_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_01_00 \| v1_01_01 \|=. X
\|=.[[artdaq-utilities:Nodejs_server\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_mpich_plugin \| v1_00_00 \| v1_00_01 \|=. X
\|=.[[artdaq-utilities:Artdaq-mpich-plugin_Release_Notes_10001\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_01_00

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|current \| next \|  
\| 1.\| TRACE \| v3_13_04 \| v3_13_06 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_01_05 \| v3_02_00 \|=. X
\|=.[[Artdaq_core_Release_Notes_30200\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_03 \| v1_04_05 \|=. X
\|=.[[artdaq-utilities:Artdaq_utilities_Release_Notes_10405\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_02_02 \| v1_03_00 \|=. X
\|=.[[mf-extensions:Artdaq_mfextensions_Release_Notes_10300\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_03 \| v1_02_04 \|=. X
\|=.[[artdaq-utilities:Artdaq_epics_plugin_Release_Notes_10204\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_09 \| v1_02_10 \|=. X
\|=.[[artdaq-utilities:Artdaq_ganglia_plugin_Release_Notes_10210\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v3_00_03 \| v3_01_00 \|=. X
\|=.[[Release_Notes_30100\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_08 \| v1_06_09 \|=. X
\|=.[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_00_03 \| v3_01_00 \|=. X
\|=.[[artdaq-demo:Release_Notes_30100\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_44 \| v1_04_48 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_00_03 \| v3_01_00 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_00_14 \| v1_01_00 \|=. X
\|=.[[artdaq-utilities:Artdaq_node_server_Release_Notes_10100\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|  
\|13.\| artdaq_mpich_plugin \| N/A \| v1_00_00 \|=. X
\|=.[[artdaq-utilities:Artdaq-mpich-plugin_Release_Notes_10000\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-mpich-plugin
\|

## *artdaq* v3_00_03

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|current \| next\|  
\| 1.\| TRACE \| v3_13_04 \| v3_13_04 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_01_04 \| v3_01_05 \|=. X \|=.
[[artdaq_core_Release_Notes_30105\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_02 \| v1_04_03 \|=. X \|=.
[[artdaq-utilities:\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_02_01 \| v1_02_02 \|=. X \|=.
[[mf-extensions:Artdaq_mfextensions_Release_Notes_10202\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_02 \| v1_02_03 \|=. X \|=.
[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_08 \| v1_02_09 \|=. X \|=.
[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v3_00_02 \| v3_00_03 \|=. X \|=.
[[Release_Notes_30003\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_07 \| v1_06_08 \|=. X \|=.
[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_00_02 \| v3_00_03 \|=. X \|=.
[[artdaq-demo:Release_Notes_30003\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_41 \| v1_04_44 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_00_02 \| v3_00_03 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_00_13 \| v1_00_14 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|

## *artdaq* v3_00_02

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|current \| next\|  
\| 1.\| TRACE \| v3_13_02 \| v3_13_04 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_01_02 \| v3_01_04 \|=. X
\|=.[[artdaq_core_Release_Notes_30104\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_04_01 \| v1_04_02 \|=. X
\|=.[[artdaq-utilities:\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_02_00 \| v1_02_01 \|=. X
\|=.[[mf-extensions:\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_02_01 \| v1_02_02 \|=. X
\|=.[[artdaq-utilities:artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_07 \| v1_02_08 \|=. X
\|=.[[artdaq-utilities:artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v3_00_01 \| v3_00_02 \|=. X
\|=.[[Release_notes_30002\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_06 \| v1_06_07 \|=. X
\|=.[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v3_00_01 \| v3_00_02 \|=. X
\|=.[[artdaq-demo:Artdaq-demo_Release_Notes\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_40 \| v1_04_41 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v3_00_01 \| v3_00_02 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_00_12 \| v1_00_13 \|=. X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|

## *artdaq* v3_00_01

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|current \| next\|  
\| 1.\| TRACE \| v3_09_01 \| v3_13_02 \|=. X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v3_00_00 \| v3_01_02 \|=. X
\|=.[[artdaq_core_Release_Notes_30102\|X]] \|
ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_03_00 \| v1_04_01 \|=. X
\|=.[[artdaq-utilities:Artdaq_utilities_Release_Notes_10401\|X]] \|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_01_12 \| v1_02_00 \|=. X
\|=.[[mf-extensions:Artdaq_mfextensions_Release_Notes_10200\|X]] \|
ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git \|  
\| 5.\| artdaq_epics_plugin \| v1_01_08b \| v1_02_01 \|=. X \|=.X \|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_05b \| v1_02_07 \|=. X
\|=.[[artdaq-utilities:artdaq_ganglia_plugin_Release_Notes_10207\|X]]
\|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v2_03_03 \| v3_00_01 \|=. X
\|=.[[Release_Notes_30001\|X]] \|
ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_04a \| v1_06_06 \|=. X \|=.X \|
ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v2_10_03 \| v3_00_01 \|=. X
\|=.[[artdaq-demo:Release_Notes_30001\|X]] \|
ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_32 \| v1_04_40 \|=. X \| \|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v1_00_06 \| v3_00_01 \|=. X \| \|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_00_11 \| v1_00_12 \|=. X \| \|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|

## *artdaq* v2_03_03

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\| current \| next \|  
\| 1.\| TRACE \| v3_09_00 \| v3_09_01 \|=.X
\|=.[[trace:Release_Notes_30901\|X]] \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v1_07_08 \| v3_00_00 \|=.X
\|=.[[Artdaq_core_Release_Notes_30000\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_02_04a\| v1_03_00 \|=.X
\|=.[[artdaq-utilities:Artdaq_utilities_Release_Notes_10300\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_01_11 \| v1_01_12 \|=.X
\|=.[[mf-extensions:Artdaq_mfextensions_Release_Notes_10112\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_01_08a\| v1_01_08b\|=.X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_05a\| v1_02_05b\|=.X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v2_03_02a\| v2_03_03 \|=.X
\|=.[[Release_Notes_20303\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_04 \| v1_06_04a\|=.X \|
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v2_10_02a\| v2_10_03 \|=.X
\|=.[[artdaq-demo:Release_Notes_21003\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| \| v1_04_32 \|=.X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v1_00_05 \| v1_00_06 \|=.X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_00_10 \| v1_00_11 \|=.X \|
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|

## *artdaq* v2_03_02

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|current \| next \|  
\| 1.\| TRACE \| v3_08_01 \| v3_08_01 \|=.X \|=.\* \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v1_07_08 \| v1_07_08 \|=.X
\|=.[[Artdaq_core_Release_Notes_10708\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_02_03a \| v1_02_04 \|=.X
\|=.[[artdaq-utilities:Artdaq_utilities_Release_Notes_10204\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_01_09 \| v1_01_10 \|=.X
\|=.[[mf-extensions:Artdaq_mfextensions_Release_Notes_10110\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_01_08a \| v1_01_08a \|=.X
\|=.[[artdaq-utilities:Artdaq-epics-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_05a \| v1_02_05a \|=.X
\|=.[[artdaq-utilities:Artdaq-ganglia-plugin\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v2_03_01 \| v2_03_02 \|=.X
\|=.[[Release_Notes_20302\|X]]
\|ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_04 \| v1_06_04 \|=.X
\|=.[[artdaq-core-demo:artdaq_core_demo_Release_Notes_10604\|X]]
\|ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v2_10_01 \| v2_10_02 \|=.X
\|=.[[artdaq-demo:Release_Notes_21002\|X]]
\|ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_26 \| v1_04_26 \|=.X \|=.\*
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v1_00_04 \| v1_00_05 \|=.X \|=.\*
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_00_09 \| v1_00_09 \|=.X
\|=.[[artdaq-utilities:Artdaq_node_server_Release_Notes_10009\|X]]
\|ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|

## *artdaq* v2_03_01

\|/2.No.\|/2. Product \|\2=. Version \|/2. Tag Applied \|/2. Release
Notes \|/2. Repository \|  
\|current \| next\|  
\| 1.\| TRACE \| v3_08_01 \| v3_08_01 \|=.X \| \|
[[trace:Making_a\_TRACE_release_package]] \|  
\| 2.\| artdaq_core \| v1_07_06 \| v1_07_08 \|=.X
\|=.[[Artdaq_core_Release_Notes_10708\|X]] \|
ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq-core \|  
\| 3.\| artdaq_utilities \| v1_02_03 \| v1_02_03a \|=.X
\|=.[[artdaq-utilities:\|X]] \|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities
\|  
\| 4.\| artdaq_mfextensions \| v1_01_08 \| v1_01_09 \|=.X
\|=.[[mf-extensions:Artdaq_mfextensions_Release_Notes_10109\|X]]
\|ssh://p-mf-extensions@cdcvs.fnal.gov/cvs/projects/mf-extensions-git
\|  
\| 5.\| artdaq_epics_plugin \| v1_01_08 \| v1_01_08a \|=.X
\|=.[[artdaq-utilities:Artdaq-epics-plugin\|X]] \|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-epics-plugin
\|  
\| 6.\| artdaq_ganglia_plugin \| v1_02_05 \| v1_02_05a \|=.X
\|=.[[artdaq-utilities:Artdaq-ganglia-plugin\|X]] \|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-ganglia-plugin
\|  
\| 7.\| artdaq \| v2_03_00 \| v2_03_01 \|=.X
\|=.[[Release_Notes_20301\|X]] \|
ssh://p-artdaq@cdcvs.fnal.gov/cvs/projects/artdaq\|  
\| 8.\| artdaq_core_demo \| v1_06_03 \| v1_06_04 \|=.X
\|=.[[artdaq-core-demo:artdaq_core_demo_Release_Notes_10604\|X]] \|
ssh://p-artdaq-core-demo@cdcvs.fnal.gov/cvs/projects/artdaq-core-demo\|  
\| 9.\| artdaq_demo \| v2_10_00 \| v2_10_01 \|=.X
\|=.[[artdaq-demo:Release Notes 2.10.01\|X]] \|
ssh://p-artdaq-demo@cdcvs.fnal.gov/cvs/projects/artdaq-demo\|  
\|10.\| artdaq_database \| v1_04_22 \| v1_04_26 \|=.X \| \|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-database
\|  
\|11.\| artdaq_daqinterface \| v1_00_03 \| v1_00_04 \|=.X \| \|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-daqinterface
\|  
\|12.\| artdaq_node_server \| v1_00_08 \| v1_00_09 \|=.X
\|=.[[artdaq-utilities:Artdaq_node_server_Release_Notes_10009\|X]]
\|
ssh://p-artdaq-utilities@cdcvs.fnal.gov/cvs/projects/artdaq-utilities-node-server
\|
