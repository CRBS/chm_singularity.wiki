[comet]: http://www.sdsc.edu/support/user_guides/comet.html
[chm]: https://www.sci.utah.edu/software/chm.html
[slurm]: http://slurm.schedmd.com/

This page provides an example on how to run [CHM][chm] Train on the [Comet][comet] cluster

In the simple version below be sure to replace **\<ACCOUNT\>** with your account (found via **show_accounts** command) and replace **\<PATH TO IMG\>** with the full path to **chm.img** file on [Comet][comet]. Finally replace **\<CURDIR\>** with the directory where job and its outputs will run and **cjob.sh** script is located.

```Bash

```

```Bash
ssh comet.sdsc.edu

echo -e '#!/bin/sh\n\n' > cjob.sh
echo -e '#SBATCH -D <CURDIR>\n' >> cjob.sh
echo -e '#SBATCH -A <ACCOUNT>' >> cjob.sh
echo -e '#SBATCH -p compute' >> cjob.sh
echo -e '#SBATCH -t 00:10:00' >> cjob.sh
echo -e '#SBATCH --nodes=1' >> cjob.sh
echo -e '#SBATCH --export=SLURM_UMASK=0022' >> cjob.sh
echo -e 'module load singularity/2.2' >> cjob.sh
echo -e 'cd <CURDIR>' >> cjob.sh
echo '<PATH TO IMG>/chm.img train ./images ./labels -S 2 -L 1 -m ./mytrainjobmodel' >> cjob.sh
# Be sure to edit myjob.sh and replacing <CURDIR>, <ACCOUNT>, and <PATH TO IMG>
# with correct values
chmod a+x cjob.sh
sbatch cjob.sh
```
