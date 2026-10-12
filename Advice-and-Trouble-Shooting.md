## Recommendations

### After the pipeline has finished
Once the pipeline has finished, and no re-runs or restarts are necessary, it is highly recommended to delete all intermediate directories within the 'work' folder created from the Nextflow run exepct the conda/-folder (e.g., `find work -mindepth 1 -maxdepth 1 ! -name conda -exec rm -rf {} +`). These folders contain intermediate files and are only useful for re-runs/restarts of the pipeline. They can also get relatively large in terms of files and file sizes. 

If you want to clean memory more conservatively to be able to resume previous run. Use `nextflow clean -f -before run_id`. The run_id is in the format of adjective_scientist printed out at the start of the run.

## Trouble shooting

Each time a process in the pipeline ran into an out of memory kill, it will resume with higher memory and time for maximum 6 times of attempts automatically (memory * number_re-attempt, hence the 6th time it shall have memory * 7).

If the pipeline terminates due to an oom (out of memory) kill after the 6 automatic re-attempts, we recommend going to your nextflow.config and increase the `memory` to more than 7x of that originally provided.

If it terminates due to 'terminated by external system', please go to your nextflow.config and increase the `time` to more than 7x that was originally provided.

You can also use nextflow to investigate any errors encountered by the pipeline:
- `nextflow run ...` will print the progress state and if terminated, it will print error messages along with work directory location of the temrinated process. Since the process is run and recorded in the corresponding work directory, you could go to the directory to check the run script (.command.sh), sbatch parameters (.command.run), or error or logs (.command.error, .command.out).


- If you want to check the error and output message for each process, then use `nextflow run ... -with-trace`
You can look up the trace_runIDXXX.txt (one line of example shown below), and go to the work dir of the process by `cd work/33/c6183f[press tab to autocomplete]` and then check `cat .command.error` `cat .command.out` for the error or output message.

```
22      33/c6183f       19667719        MASK_MICROBIAL_LIKE_REGION:merge_bam (2) 
```

- If you get a `Config parsing failed` error, make sure you are using the correct version of nextflow (25.10.0).

- If you get a `Argument of file function cannot be null`, you can check if your input follows the input readme specification of the format such as sampleID[tab]file. Columns are seperated with tab. Some editors treat typed tab as many spaces. To avoid this and check, when you `cat -A file` in terminal, the seperator shall appear as ^I (tab) rather than empty (space).

- If you get a `Failed to create Conda environment` and, for example, `- package isa-l-2.30.0-ha770c72_4 is excluded by strict repo priority`, then you could run `conda config --set channel_priority flexible` to change the channel priority and then run metajam.

- If you resume the pipeline and it does not start running where you expect (e.g. begins re-running steps that are completed), you should begin the pipeline from the correct step using an override list that contains the completed outputs. The issue is that nextflow has failed to record the outputs in the cache. This sometimes occurs when the name or location of the config file has changed between stages of the same run.