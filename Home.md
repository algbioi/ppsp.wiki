### Method description

https://peerj.com/articles/1603/

### Installation instructions, Tutorial

https://github.com/algbioi/ppsp

### Benchmark Datasets

https://github.com/algbioi/datasets

### Repositories (source code)

PPS+ python scripts:
https://github.com/algbioi/ppsplus

The k-mer counting algorithm:
https://github.com/algbioi/kmer_counting

### (PPS+ VM - alternative installation instructions)

(https://research.bifo.helmholtz-hzi.de/software/ppsp/readme_vm_release.txt)

### News
* **The data was moved to a different server, please use this link to download the VM:** https://research.bifo.helmholtz-hzi.de/software/ppsp/1_4/ppsp_1_4_vm_64bit.ova. Before running the "update" command, run "wget https://raw.githubusercontent.com/algbioi/ppsplus/master/algbioi/ref/update.py -O /apps/pps/sys/update.py" - this will tell the VM to use the new location of the source files (Please do not run "update -s", as this would reverse the change).
* PPS+ version 1.5c in a Docker container is in preparation, see: https://hub.docker.com/r/ivan737/ppsp/
* There is an updated reference database available. Run "update -r NCBI201502" to get the new reference. The paths in the configuration file has to be set accordingly.
* [How to add additional marker genes](https://github.com/algbioi/ppsp/wiki/Use-additional-marker-genes).