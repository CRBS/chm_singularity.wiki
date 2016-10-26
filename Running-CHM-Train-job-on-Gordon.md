[gordon]: http://www.sdsc.edu/support/user_guides/gordon.html
[chm]: https://www.sci.utah.edu/software/chm.html

This page provides an example on how to run [CHM][chm] Train on the [Gordon][gordon] cluster

Simple version:
```Bash
ssh gordon.sdsc.edu
module load singularity
qsub -cwd -q all.q -b y bash -c '"./chm-0.1.0.img train ./images ./labels -S 2 -L 2 -m ./mytrainjobmodel"'
```

The actual command **./chm-0.1.0.img train ./images ./labels -S 2 -L 2 -m ./mytrainjobmodel** is run under **bash -c** so the environment variables such as **JOB_ID** are set by SGE. Also in the above command, standard out will be written to **bash.o\#\#** and standard error will be written to **bash.e\#\#** where **\#\#** is set to the ID of the job.


Complex version:

```Bash
qsub -cwd -q all.q -N mytrainjob -l h_rt=259200 -l mem_free=90G -l h_vmem=128G -b y -o mytrainjob.o.\$JOB_ID -e mytrainjob.e.\$JOB_ID bash -c '"./chm-0.1.0.img train ./images ./labels -S 2 -L 2 -m ./mytrainjobmodel"'
```
The above command has lots of flags. 

Here is a breakdown:

* **-q** Specifies the queue. On rocce just use **all.q**
* **-N** Specifies name of job which is visible when running **qstat**
* **-l** This flag lets caller define the type of resource the job can run on values passed to this flag follow the **resource=value** format
 * **h_rt** Specifies amount of time in seconds job is allowed to run
 * **mem_free** Specifies amount of required free memory needed on compute node
 * **h_vmem** Specifies amount of virtual memory that needed on compute node
* **-o** Specifies file path to write standard out output.The \$JOB_ID is replaced by the ID of the job.
* **-e** Specifies file path to write standard error output. The \$JOB_ID is replaced by the ID of the job. 
