[rocce]: http://nbcr.ucsd.edu/wiki/index.php/Main_Page
[chm]: https://www.sci.utah.edu/software/chm.html

This page provides an example on how to run [CHM][chm] Train on the [Rocce][rocce] cluster

```Bash
ssh rocce.ucsd.edu
cd /data/foo
qsub -cwd -q all.q -N mytrainjob -l h_rt=259200,mem_free=90G,h_vmem=128G -b y -o mytrainjob.o.\$JOB_ID -e mytrainjob.e.\$JOB_ID bash -c './chm-0.1.0.img train ./images ./labels -S 2 -L 2 -m ./mytrainjobmodel'
```