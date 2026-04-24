If the pipeline terminates due to an oom (out of memory) kill, we recommend going to your nextflow.config and increase the `memory` to more than 7x of that originally provided (based on empirical experiences where 6x was insufficent to resume the nextflow run when this error was encountered).

If it terminates due to 'terminated by external system', please go to your nextflow.config and increase the `time` to more than 7x that originally provided (again, based on our experience).

You can also use nextflow to investigate any errors encountered by the pipeline:
- `nextflow run ...` will print the progress state and if terminated, it will print error messages along with work directory location of the temrinated process. Since the process is run and recorded in the corresponding work directory, you could go to the directory to check the run script (.command.sh), sbatch parameters (.command.run), or error or logs (.command.error, .command.out).


- If you want to check the error and output message for each process, then use `nextflow run ... -with-trace`
You can look up the trace_runIDXXX.txt (one line of example shown below), and go to the work dir of the process by `cd work/33/c6183f[press tab to autocomplete]` and then check `cat .command.error` `cat .command.out` for the error or output message.

```
22      33/c6183f       19667719        MASK_MICROBIAL_LIKE_REGION:merge_bam (2) 
```