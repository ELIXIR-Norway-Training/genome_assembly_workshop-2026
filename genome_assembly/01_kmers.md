# Counting k-mers

Both [GenomeScope2](https://github.com/tbenavi1/genomescope2.0)and [Smudgplot](https://github.com/KamilSJaron/smudgeplot) require k-mers from the reads to be able to provide different characteristics of the genome. 

Here we count k-mers with [FastK](https://github.com/thegenemyers/FASTK), which is quick program. We will not delve much on k-mers here, but you are encouraged to explore them on your own ([this](https://github.com/WCSCourses/K-mer_Biodiversity_Genomics_2025) is a good starting point.)

This script is used to count k-mers:
```
#!/bin/bash
#SBATCH --job-name=fastk
#SBATCH --account=nn9986k
#SBATCH --time=1:0:0
#SBATCH --mem-per-cpu=10G
#SBATCH --ntasks-per-node=10


eval "$(/cluster/projects/nn9986k/miniforge3/bin/conda shell.bash hook)" 

conda activate fastk

prefix=${2}

mkdir -p ${prefix}_fastk_temp
FastK -v -t1 \
-T10 \
-k32 \
-M160000 \
-P${prefix}_fastk_temp \
$1 \
-N${prefix}_reads.kmer.db
Histex -G ${prefix}_reads.kmer.db \
> ${prefix}_reads.histo
rm -r ${prefix}_fastk_temp
```

This is set up for you. Currently, you should be in `/cluster/projects/nn9986k/work/` on Saga. If not, please log in and navigate to it (if you have forgotten how, take a look at the [previous page](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/00_introduction.md)).

In order to keep your analyses tidy, and to make it easier to help you out if things go wrong, you have to first set up a user-specific working directory in `/cluster/projects/nn9986k/work/`. This can be done by running the following command:
```
mkdir -p /cluster/projects/nn9986k/work/$USER
```

Then, navigate to this location (`cd /cluster/projects/nn9986k/work/$USER`) and create a subfolder called 'kmers' (`mkdir kmers`) and enter that folder using the `cd` command: `cd kmers`. 

What you need to do is to create a `run.sh` in your working folder (`/cluster/projects/nn9986k/work/$USER/kmers`), containing the following content: (you can use `nano` or `cat` for instance):
```
sbatch /cluster/projects/nn9986k/scripts/count_kmers.sh /cluster/projects/nn9986k/data/ggAmyRoux1.50x.ont.fastq.gz ont
sbatch /cluster/projects/nn9986k/scripts/count_kmers.sh /cluster/projects/nn9986k/data/ggAmyRoux1.40x.pb.fastq.gz pacbio
```

When you have done this, you can run the script, which will submit the script to the cluster by typing `sh run.sh`.

Can you understand what you are doing here?

This should take a minute or two to run. 

## Software versions used
```
eval "$(/cluster/projects/nn9986k/miniforge3/bin/conda shell.bash hook)" 
conda activate fastk
conda list
```
fastk version 1.2


|[Previous](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/00_introduction.md)|[Next](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/02_genomescope.md)|
|---|---|
