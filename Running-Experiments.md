Experiments are run by submitting a job to the HPC Cluster where it will run on dedicated nodes.

There are many nodes available (a current list can be found on the HPC Cluster's wiki), but we choose to use the AMD nodes since they had 512GB of RAM which allowed us to run very large experiments without them being affected by page faults.

A submission script must first be created before a job can be submitted. A example submission script file would be: **submit.sh**

To submit this file, you would run the following command in the project directory.
> sbatch submit.sh

The submission scripts for these experiments copy over the executables and generate the tree and queries on the node, then run the experiments.

The standard output for the program is saved to a file in the directory you submitted the job from.

More information on the cluster and how to use it can be found here: https://ondemand.hpc.tcnj.edu/pun/sys/dashboard

Additionally you can reach out the system administrator for help.
