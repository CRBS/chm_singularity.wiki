[gordon]: http://www.sdsc.edu/support/user_guides/gordon.html
[chm]: https://www.sci.utah.edu/software/chm.html

This page provides an example on how to run [CHM][chm] Train on the [Gordon][gordon] cluster

In the simple version below be sure to replace **\<ACCOUNT\>** with your account (found via **show_accounts** command) and replace **\<PATH TO IMG\>** with the full path to **chm-0.1.0-img** file on [Gordon][gordon]. Finally replace **\<CURDIR\>** with the directory where job and its outputs will run and myjob.sh script is located.

Simple version:
```Bash
ssh gordon.sdsc.edu
module load singularity
echo -e '#!/bin/bash\n\n' > myjob.sh 
echo -e '#PBS -w <CURDIR>\n#PBS -q normal\n#PBS -l nodes=1:ppn=16:native:noflash\n' >> myjob.sh
echo -e '#PBS -l walltime=10:00\n#PBS -A <ACCOUNT>\n#PBS -m n\n#PBS -V\n\n' >> myjob.sh
echo -e 'cd <CURDIR>' >> myjob.sh
echo '<PATH TO IMG>/chm-0.1.0.img train ./images ./labels -S 2 -L 1 -m ./mytrainjobmodel' >> myjob.sh
chmod a+x myjob.sh
qsub myjob.sh
```
