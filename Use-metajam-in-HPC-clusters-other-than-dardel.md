To use metajam in other cluser, we need to change the maximum memory, time and cpus allowed
```
params {
    project="naiss20xx-xx-xxx" //* Naiss project allocation
    max_memory=1790.GB    //*
    max_time=7.d          //*
    max_cpus=128          //*  
```
and 
```
process {
    resourceLimits=[
        memory: 1790.GB,
        cpus: 128,
        time: 7.d,
    ]
```



If the HPC cluster has different partition setting (allowed memory and time) compared with that of dardel (https://support.pdc.kth.se/doc/run_jobs/job_scheduling/), you could also change the setting according in the codes below in nextflow.config.

Here based on time and memory a node could allow to its maximum, we define which partition (e.g., shared, main, memory in dardel cluster). You could change the requirement and partition name accordingly.


```
            if (time < 1.d) {
                if (mem <= 256.GB) {
                    slurm_opts << "-p main,shared"
                }
                else if (mem <= 1.TB) {
                    slurm_opts << "-p main,memory"
                }
                else if (mem <= 2.TB) {
                    slurm_opts << "-p memory"
                }
            }
            else if (time < 7.d) {
                if (mem <= 256.GB) {
                    slurm_opts << "-p shared"
                }
                else if (mem <= 2.TB) {
                    slurm_opts << "-p memory"
                }
            }

```