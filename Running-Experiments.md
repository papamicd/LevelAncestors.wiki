## Submitting a job

Experiments are conducted by submitting a job to the HPC Cluster where it will run on dedicated nodes.

There are many nodes available (a current list can be found on the HPC Cluster's wiki), but we choose to use the AMD nodes since they had 512GB of RAM which allowed us to run very large experiments without them being affected by major page faults.

A submission script must first be created before a job can be submitted. A example submission script file would be: **submit.sh**

To submit this file, you would run the following command in the project directory.
> sbatch submit.sh

An example submission script for the dynamic algorithms can be found here:
https://github.com/mattmabrey1/LevelAncestors/blob/dynamic-la/submit_dynamic.sh

The submission scripts for these experiments copy over the executables and generate the tree and queries on the node, then run the experiments. The standard output for the program is then automatically saved to a new file in the directory you submitted the job from.

More information on the cluster can be found on the cluster's wiki through the dashboard here: https://ondemand.hpc.tcnj.edu/pun/sys/dashboard 

The cluster wiki provides up-to-date information on how to construct a submission script for the cluster.

You can also reach out to the current system administrator for cluster related support.


---
## Additional commands

Additional commands can be used to get more information about the algorithm being run.

To see maximum resident set size in memory you can use the time command as such:
> /usr/bin/time -v ./algorithm_executable

To view cache statistics you can use the perf command (the CPU must also support recording these hardware events and the perf package must be installed on the HPC node by the system administrator) as such:
> perf stat -B -e L1-dcache-loads,L1-dcache-load-misses,LLC-loads,LLC-load-misses,cache-references,cache-misses,minor-faults,major-faults ./algorithm_executable