# Example FHiCL file

    genToArt:
    {
      run_number: 10
      events_to_generate: 5
      fragment_receiver:  # See <notextile>artdaq::FragmentReceiver</notextile>

    {
        generators: [ gen ]

\# See artdaq::[[FragmentGenerator]]; demo::V172xSimulator

     
       gen:
        {
          generator: V172xSimulator
          fragments_per_event: 1
          freqs_file: "V1720_sample_freqs.dat"
          freqs_path: "."
       }
      }

    event_builder: # See artdaq::EventBuilderApp ; artdaq::EventStore
      {
        queue_size: 20
        timeout: 5.0
        print_stats: false
      }
    }


    process_name: TEST

    source:
    {
      module_type: RawInput
      waiting_time: 25.0
    }
