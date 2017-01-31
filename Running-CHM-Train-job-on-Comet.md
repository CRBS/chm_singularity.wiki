[comet]: http://www.sdsc.edu/support/user_guides/comet.html
[chm]: https://www.sci.utah.edu/software/chm.html
[slurm]: http://slurm.schedmd.com/

This page provides an example on how to run [CHM][chm] Train on the [Comet][comet] cluster

In the simple version below be sure to replace **\<ACCOUNT\>** with your account (found via **show_accounts** command) and replace **\<PATH TO IMG\>** with the full path to **chm.img** file on [Comet][comet]. Finally replace **\<CURDIR\>** with the directory where job and its outputs will run and **cjob.sh** script is located.

Connect to [Comet][comet] and write the following to a **cjob.sh** script file:

```Bash

#!/bin/sh\n\n
#SBATCH -D <CURDIR>
#SBATCH -A <ACCOUNT>
#SBATCH -p compute
#SBATCH -t 00:10:00
#SBATCH --nodes=1
#SBATCH --export=SLURM_UMASK=0022

module load singularity/2.2

<PATH TO IMG>/chm.img train ./images ./labels -S 2 -L 1 -m ./mytrainjobmodel
# Be sure to edit cjob.sh and replacing <CURDIR>, <ACCOUNT>, and <PATH TO IMG>
# with correct values
```

Be sure to also make **cjob.sh** executable

```Bash
chmod a+x cjob.sh
```

Finally submit the job:

```Bash
sbatch cjob.sh
```