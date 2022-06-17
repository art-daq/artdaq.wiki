# Artdaq repository branches

{{toc}}

Notes:

1.  “Likely Working Branch” means that based on the branch name, I have
    assumed that the branch is not for the purpose of implementing a
    feature or bug fix, but rather serves as a checkpoint of the code
    for a specific purpose (running experiments, testing, etc).
2.  All dates in US format (MM/DD/YYYY)

## artdaq_core Branches

| Branch                                         | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date Merged into Develop | Redmine Issue | Notes                                                                                                                                                                                                                        |
|------------------------------------------------|-----------|-------------|-------------|-------------------|--------------------------|---------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| feature/21937_SMM_StaleSegmentWarnAndContinue  | KAB       | 2/20/2019   |             |                   |                          | \#21937       |                                                                                                                                                                                                                              |
| feature/22533_CFG_getNextWithDestinations      | KAB       | 6/5/2019+   |             |                   |                          | \#22533       | This is still a work in progress                                                                                                                                                                                             |
| feature/22543_Working_Dev2FDA_Merges           | KAB       | 5/8/2019    |             |                   |                          | \#22543       | Working branch                                                                                                                                                                                                               |
| feature/23505_ContainerFragment_AppendFragment | ELF       | 11/02/2019  |             |                   |                          | \#23505       |                                                                                                                                                                                                                              |
| feature/24375_RawDataType_ByteTest             | ELF       | 05/04/2020  |             |                   |                          | \#24375       | This branch is for testing only, we are not considering including it in artdaq-core at the moment. (However some of the changes that allow us the flexibility to change the underlying Fragment data type may be considered) |
| feature/25340_FragmentPerformance              | ELF       | 12/18/2020  |             |                   |                          | \#25340       |                                                                                                                                                                                                                              |
| feature/FreezeTraceBufferOnDetachWithException | ELF       | 8/24/2018   |             |                   |                          | \#21073       |                                                                                                                                                                                                                              |
| for_dune-artdaq                                | KAB       | 1/23/2019   |             |                   |                          | \#21814       | Active working branch for protodune                                                                                                                                                                                          |
| working/22535_protoDFO_testing                 | KAB       | 6/12/2019   |             |                   |                          | \#22535       | Work in progress                                                                                                                                                                                                             |

## artdaq_utilities Branches

| Branch                                 | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date Merged into Develop | Redmine Issue | Notes                               |
|----------------------------------------|-----------|-------------|-------------|-------------------|--------------------------|---------------|-------------------------------------|
| feature/22543_Working_Dev2FDA_Merges   | KAB       | 5/8/2019    |             |                   |                          | \#22543       | Working branch                      |
| feature/23067_Publish_Inhibit_Messages | KAB       | in progress |             |                   |                          | \#23067       |                                     |
| feature/TRACE_Metric                   | ELF       | 9/6/2018    |             |                   |                          | \#20751       |                                     |
| for_dune-artdaq                        | KAB       | 2/12/2019   |             |                   |                          | \#21814       | Active working branch for protodune |

## artdaq_mfextensions Branches

| Branch | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date Merged into Develop | Redmine Issue | Notes |
|--------|-----------|-------------|-------------|-------------------|--------------------------|---------------|-------|

## artdaq_epics_plugin Branches

| Branch | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date Merged into Develop | Redmine Issue | Notes |
|--------|-----------|-------------|-------------|-------------------|--------------------------|---------------|-------|

## artdaq_pcp_mmv_plugin Branches

| Branch | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date Merged into Develop | Redmine Issue | Notes |
|--------|-----------|-------------|-------------|-------------------|--------------------------|---------------|-------|

## artdaq Branches

| Branch                                                      | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date merged into develop | Redmine Issue         | Notes                                                                                                                              |
|-------------------------------------------------------------|-----------|-------------|-------------|-------------------|--------------------------|-----------------------|------------------------------------------------------------------------------------------------------------------------------------|
| bugfix/22979_BuildInfo_AddTLOGs                             | ELF       | 11/04/2019  |             |                   |                          | \#22979               | Aid for debugging                                                                                                                  |
| bugfix/26962_GlobalsWithoutShmem                            | ELF       | 05/20/2022  |             |                   |                          | \#26962               |                                                                                                                                    |
| feature/21925_BoardReaderCore_GetGeneratorPointer           | ELF       | 2/19/2019   |             |                   |                          | \#21925               |                                                                                                                                    |
| feature/22280_RoutingMasterCore_t                           | ELF       | 4/8/2019    |             |                   |                          | \#22280               | ELF, 9/20/2021: Merge issues with develop                                                                                          |
| feature/22531_DataSenderManager_RankParameterToSendFragment | ELF       | 5/30/2019   |             |                   |                          | \#22531               |                                                                                                                                    |
| feature/22532_RequestAcknowledgements                       | ELF       | 5/15/2019   |             |                   |                          | \#22532               | ELF, 9/16/2020: Merge issues with develop                                                                                          |
| feature/22533_CFG_getNextWithDestinations                   | KAB       | 6/5/2019+   |             |                   |                          | \#22533               | ELF, 9/16/2020: Merge issues with develop. This is still a work in progress                                                        |
| feature/22543_Working_Dev2FDA_Merges                        | KAB       | 5/8/2019    |             |                   |                          | \#22543               | Working branch                                                                                                                     |
| feature/22701_RequestMessage_t\_AdditionalTests             | ELF       | 11/08/209   |             |                   |                          | \#22701               | ELF, 9/16/2020: Merge issues with develop. Only changes to RequestMessage_t, built off of feature/22532_RequestAcknowledgements    |
| feature/24375_ByteTest_FixesForArtdaq                       | ELF       | 05/05/2020  |             |                   |                          | \#24375               | Most of the changes on this branch are simply clean-up of places where we made assumptions about the Fragment underlying data type |
| feature/24566_ShmemOutputModules                            | ELF       | 06/26/2020  |             |                   |                          | \#24566               |                                                                                                                                    |
| feature/3186_SMEM_FragmentIDChecking                        | ELF       | 01/19/2021  |             |                   |                          | \#3186                |                                                                                                                                    |
| feature/FixesForIssues_21267_21591                          | KAB       | 1/18/2019   |             |                   |                          | Likely working branch |                                                                                                                                    |
| for_dune-artdaq                                             |           | 1/23/2019   |             |                   |                          | \#21814               | Merged into develop 7/16/2019. Still active.                                                                                       |
| for_novabeamlinedaq                                         |           |             |             |                   |                          |                       |                                                                                                                                    |
| for_sbndaq-artdaq                                           |           |             |             |                   |                          |                       |                                                                                                                                    |
| working/22535_protoDFO_testing                              | KAB       | 6/12/2019   |             |                   |                          | \#22535               | Work in progress                                                                                                                   |
| working/RequestAcksWithMultFragsPerRead                     | KAB       | 6/7/2019    |             |                   |                          | \#22535               | Work in progress                                                                                                                   |

## artdaq_core_demo Branches

| Branch | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date Merged into Develop | Redmine Issue | Notes |
|--------|-----------|-------------|-------------|-------------------|--------------------------|---------------|-------|

## artdaq_demo Branches

| Branch                          | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date Merged into Develop | Redmine Issue | Notes |
|---------------------------------|-----------|-------------|-------------|-------------------|--------------------------|---------------|-------|
| bugfix/26962_UpdateServiceUsage | ELF       | 05/20/2022  |             |                   |                          | \#26962       |       |

## artdaq_database Branches

| Branch                                 | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date Merged into Develop | Redmine Issue | Notes |
|----------------------------------------|-----------|-------------|-------------|-------------------|--------------------------|---------------|-------|
| feature/23490_last_archived_run_number | GAL       | 8/28/2019   |             |                   |                          | \#23490       |       |

## artdaq_daqinterface Branches

| Branch                                     | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date Merged into Develop | Redmine Issue                                        | Notes                                                                                   |
|--------------------------------------------|-----------|-------------|-------------|-------------------|--------------------------|------------------------------------------------------|-----------------------------------------------------------------------------------------|
| feature/23760_resurrect_processes          | JCF       | 12/17/2019  |             |                   |                          | \#23760                                              |                                                                                         |
| feature/23764_analyze_boot_sequence        | JCF       | 12/19/2019  |             |                   |                          | \#23764                                              |                                                                                         |
| feature/24375_ByteTest_SettingsForByteTest | ELF       | 05/05/2020  |             |                   |                          | \#24375                                              | Allows advanced_memory_management to work with different Fragment underlying data types |
| feature/25272_print_all_ssh_calls          | JCF       | 12/02/2020  |             |                   |                          | \#25272                                              |                                                                                         |
| feature/3186_BookkeepFragmentIDs           | ELF       | 01/21/2021  |             |                   |                          | \#3186                                               |                                                                                         |
| feature/CFG_MultipleFragmentsPerRead       | ELF       | 12/07/2018  |             |                   |                          | \#21472                                              |                                                                                         |
| feature/large_container_test               | ELF       | 9/07/2018   |             |                   |                          | \#20743                                              | Contains feature/protodune_mock_system_with_delay                                       |
| feature/mu2edaq_stresstest                 |           | 7/31/2018   |             |                   |                          | \#20388                                              |                                                                                         |
| feature/protodune                          |           | 9/25/2018   |             |                   |                          | DO NOT TOUCH, DO NOT MODIFY                          |                                                                                         |
| feature/protodune_mock_system_with_delay   |           | 8/20/2018   |             |                   |                          | \#20388                                              |                                                                                         |
| feature/reportMetric                       |           | 7/09/2018   |             |                   |                          | \#21066                                              |                                                                                         |
| feature/sbnd                               |           | 10/01/2018  |             |                   |                          | Essentially a way to save Gray and Bill’s local mods |                                                                                         |
| working/22535_protoDFO_testing             | KAB       | 6/12/2019   |             |                   |                          | \#22535                                              | Work in progress                                                                        |

## artdaq_node_server Branches

| Branch | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date Merged into Develop | Redmine Issue | Notes |
|--------|-----------|-------------|-------------|-------------------|--------------------------|---------------|-------|

## artdaq_demo_hdf5 Branches

| Branch | Author(s) | Last Commit | Reviewer(s) | Validation Method | Date Merged into Develop | Redmine Issue | Notes |
|--------|-----------|-------------|-------------|-------------------|--------------------------|---------------|-------|

## [[Branch Graveyard]]
