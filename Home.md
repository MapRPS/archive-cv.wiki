- Cluster-audit.sh (< 2 min duration)
    - Check OS and Java for consistency across nodes
    - Inventory and verify system hardware such as CPU speed, DIMM count, NICs, Disks, etc
    - Can be run any time, no load generated, system probes only
- Memory-test.sh (< 2 min duration)
    - Verify memory bandwidth performance
    - Compare to expected results for DIMM type/speed reported by cluster-audit.sh
    - Indirectly measure CPU performance
    - Stress test the CPU/Memory subsystem
    - Check all nodes for CPU/Memory performance consistency
    - Provides baseline when adding new nodes and when root causing future performance issues
    - Can be run any time, even on quiet installed cluster.  
    - Not to be run while jobs are running.
- Network-test.sh (< 5 min duration)
    - Verify network bandwidth meets expectations for given NIC speed
    - Run concurrently to load the switch fabric and measure peak capability
    - Run sequentially (-s) to test node to node path (cables and NICs)
    - Stress the fabric to expose network errors and/or dropped packets
    - Provides baseline when adding new nodes and when root causing future performance issues
- Disk-test.sh (< 10 min duration)
    - Measure the sequential and random IO throughput of individual disks
    - Look for consistency across all drives, expose slow drives
    - Look for IO errors only exposed by large load and when disks first used.
    - Runs concurrently to expose disk controller limitations
    - Provides baseline when adding new nodes and when root causing future performance issues

By running tests on subsystems first, when benchmarks are run on final installed cluster, benchmark numbers can be estimated/projected.  If there are low system benchmark results but high subsystem results, problem isolation can be expedited.
We have used this procedure at many customer deployments and have found issues in many cases, which is why it has become standard practice.  
The risk of not running benchmark test is if we run into jobs that don't complete for hours or days, we won't have a good idea why?  Nothing to gauge job throughput with.

We need to run post-install cluster-validation tests as well, RWspeedTest and TeraSort.
Metrics from post-install tests can be assessed by using the results from disk-test.sh and network-test.sh.
TeraSort and RWspeedTest metrics can also be indispensable for capacity projection and planning