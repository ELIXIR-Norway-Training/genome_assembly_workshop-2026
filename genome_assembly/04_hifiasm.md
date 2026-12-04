# hifiasm tutorial

The kind of sequencing data you have determines what kind of assembler you will have to use. Most assemblers have a recommended set of inputs, and this basically guides what kind of sequencing strategy you would use for a particular species. As always, you should start from what you actually want from genome sequencing and assembly project, and then figure out what kind of data and assembly process you need to achieve this. 

In this workshop we have advertised with "telomere-to-telomere genome assembly". There are two main approaches to do this. Either [hifiasm](https://github.com/chhylp123/hifiasm) or [Verkko](https://github.com/marbl/verkko). Both can use various forms of sequencing data, either Oxford Nanopore Technologies and/or PacBio HiFi in different configurations. In addition, some kind of phasing information is needed. Either Hi-C or kmers from parents. You can read more about these programs [here](https://genome.cshlp.org/content/35/7/1583) and [here](https://www.nature.com/articles/s41586-026-10105-6).

Today we will use a beta version of hifiasm that uses both ONT and HiFi reads, and correct them both. This can potentially yield better assemblies than the approach above which generally uses one type or read as the basis, and possibly add the other technology on top.

## Assembling with hifiasm

```
#!/bin/bash
#SBATCH --job-name=assembly
#SBATCH --account=nn9986k
#SBATCH --time=48:0:0
#SBATCH --mem-per-cpu=10G
#SBATCH --ntasks-per-node=10

export PATH=/cluster/projects/nn9986k/opt/hifiasm:$PATH

hifiasm \
-o assembly \
--dual-scaf \
-t10 \
--h1 $1 \
--h2 $2 \
--telo-m CCCTAA \
--ont $3 --hf $4 --hyb-syn 1 

awk '/^S/{print ">"$2"\n"$3}' assembly.hic.hap1.p_ctg.gfa \
| fold > assembly.hic.hap1.p_ctg.fa
awk '/^S/{print ">"$2"\n"$3}' assembly.hic.hap2.p_ctg.gfa \
| fold > assembly.hic.hap2.p_ctg.fa
awk '/^S/{print ">"$2"\n"$3}' assembly.hic.p_ctg.gfa \
| fold > assembly_pri.hic.p_ctg.fa
```

We have set up this script for you. What you need to do is to create a run.sh in your working folder (`/cluster/projects/nn9986k/work/<username>/assembly`) with this content (with `nano` for instance): 
 
```
sbatch /cluster/projects/nn9986k/scripts/do_assembly.sh \
/cluster/projects/nn9986k/data/ggAmyRoux1.50x.hic.R1.fastq.gz \
/cluster/projects/nn9986k/data/ggAmyRoux1.50x.hic.R2.fastq.gz \
/cluster/projects/nn9986k/data/ggAmyRoux1.50x.ont.fastq.gz \
/cluster/projects/nn9986k/data/ggAmyRoux1.40x.pb.fastq.gz  
```


When you have done this, you can submit to the cluster by typing `sh run.sh`.
 
This will run for a while. When testing it ran for 50 minutes. As this step takes a bit longer, we have provided the necessary output in case your analysis didn't finish yet when you need it. You can monitor the progress with `squeue -u <username>`.

For extra fun:
We have other subsampled datasets of the different reads in `/cluster/projects/nn9986k/data/`.  If you have time and/or if you want, you can assemble the genome using that data instead, or in addition. Please don't start all three different assemblies at the same time, but chose one or collaborate with someone else. You will get some different metrics out of these.

## Software versions used
```
git clone -b hybrid_v1 https://github.com/chhylp123/hifiasm.git
```


|[Previous](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/03_smudgeplot.md)|[Next](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/05_yahs.md)|
|---|---|
