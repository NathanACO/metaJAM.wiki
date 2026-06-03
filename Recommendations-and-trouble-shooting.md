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