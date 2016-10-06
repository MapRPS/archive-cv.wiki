- Cluster-audit.sh (< 2 min duration)
    - Check Linux and Java for consistency across nodes
    - Check system hardware such as CPU speed, DIMM count, NICs, Disks, etc for consistency
    - Output is an inventory of all hardware and software at time of cluster installation
    - Can be run any time, no load generated, system probes only, no modifications
- Memory-test.sh (< 2 min duration)
    - Verify memory bandwidth performance
    - Compare to expected results for DIMM type/speed reported by cluster-audit.sh
    - Indirectly measures CPU performance
    - Stress test the CPU/Memory subsystem
    - Check all nodes for CPU/Memory performance consistency
    - Provides baseline when adding new nodes and when root causing future performance issues
    - Can be run any time, even on quiet installed cluster.  
    - Not to be run while jobs are running.  Consumes extensive CPU and RAM resources when running.
- Network-test.sh (< 5 min duration)
    - Verify network bandwidth meets expectations for given NIC speed
    - Run concurrently to load the switch fabric and measure peak capability
    - Run sequentially (-s) to test node to node links (cables and NICs)
    - Stresses the network fabric to expose network errors and/or dropped packets
    - Provides baseline when adding new nodes and when root causing future performance issues
- Disk-test.sh (< 10 min duration)
    - Measures the sequential and random IO throughput of individual disks
    - Look for consistency across all drives, expose slow drives
    - Look for IO errors only exposed by large load and when disks first used.
    - Runs concurrently to expose disk controller limitations
    - Use the size option to run large IO tests overnight.  Can take hours.
    - Provides baseline when adding new nodes and when root causing future performance issues
- runRWSpeedTest.sh (< 10 min duration)
    - Measures the sequential IO throughput of MapR File System, read and write.
    - Compare to aggregate node level results of disk-test.sh, expect about 65-75%.
    - Provides baseline when adding new nodes and when root causing MFS performance issues
- runTeraGenSort.sh (5 to 90 min duration, depending on cluster size)
    - Measures MapReduce performance using standard Hadoop benchmark.
    - Results can be compared by MapR PS engineers to many existing cluster results.
    - Provides baseline when adding new nodes and when root causing Yarn/MapReduce performance issues

Comparing sub-system benchmark results to cluster level results can help isolate problems.
Cluster level benchmark results can be used to help project compute capacity needs and rough job duration estimates.
This cluster validation package has been used at many customer deployments and has located issues in many cases, which is why it has become standard practice. 

