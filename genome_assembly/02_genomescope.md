# GenomeScope2 tutorial

Before we start assembling the genome, it is good to know some basic statistics about our genome. What is the ploidy of the organism that we are assembling? What is the predicted size of the genome? What is the heterozygosity rate and how many repeats are there? All these parameters, and more, can be determined by running **GenomeScope2** on the sequencing reads. For this tutorial we will be running the code below, but for more information about the software, you can go [*here*.](https://github.com/tbenavi1/genomescope2.0) 

## Creating a k-mer profile plot

```
#!/bin/bash
#SBATCH --job-name=genomescope
#SBATCH --account=nn9986k
#SBATCH --time=1:0:0
#SBATCH --mem-per-cpu=10G
#SBATCH --ntasks-per-node=10

eval "$(/cluster/projects/nn9986k/miniforge3/bin/conda shell.bash hook)" 

conda activate genomescope

prefix=${1}
ploidy=${2}

echo $prefix
echo $ploidy
genomescope2 \
	-i ../kmers/${prefix}_reads.histo \
        -o ${prefix}_ploidy${ploidy} \
        -k 32 \
        -p ${ploidy} \
        1> ${prefix}_genomescope_ploidy${ploidy}.out \
        2> ${prefix}_genomescope_ploidy${ploidy}.err
```

We have set up this script for you, so you don't need to copy the previous block of code.

What you need to do is to create a run.sh in your working folder (`/cluster/projects/nn9986k/work/<username>/genomescope`) with this content (with `nano` for instance): 
 
```
sbatch /cluster/projects/nn9986k/scripts/genomescope.sh pacbio 1
sbatch /cluster/projects/nn9986k/scripts/genomescope.sh pacbio 2
sbatch /cluster/projects/nn9986k/scripts/genomescope.sh pacbio 4
sbatch /cluster/projects/nn9986k/scripts/genomescope.sh ont 1
sbatch /cluster/projects/nn9986k/scripts/genomescope.sh ont 2
sbatch /cluster/projects/nn9986k/scripts/genomescope.sh ont 4
```

When you have done this, you can run the script, which will submit the genomescope script to the cluster by typing `sh run.sh`.

This analysis should finish in a handful of minutes (when testing it ran for 5 minutes). You can monitor the progress with `squeue -u <username>`.

## Interpreting your k-mer profile plot

A typical k-mer profile plot will look like this (this is the k-mer profile plot for Atlantic cod from EBP-Nor): 

![genomescope_plot](genomescope2_linear_plot.png)

The peak on the extreme left are all the kmers that are the result of sequencing errors. The largest peak to the right indicates the homozygous parts of the genomes that account for identical k-mers between the two haplotypes. The smaller peak to the left are the heterozygous kmers, that differentiate the two haplotypes. The smaller bumps on the right are k-mers derived from repeats.

What have you learned about your reads from the k-mer profile plot you created? To look at the plots you created, open a new terminal window, and navigate to a directory where you want to place your files. When you have found the place where you want to save them, use this command to copy them to your local computer:

```
scp -r <username>@saga.sigma2.no:/cluster/projects/nn9986k/work/<username>/genomescope/pacbio_ploidy2/*.png .
#in some shells you might need to do this:
#scp -r <username>@saga.sigma2.no:/cluster/projects/nn9986k/work/<username>/genomescope/pacbio_ploidy2/"*.png" .
```
Also take a look at the k-mers from the ONT reads also, and the other ploidies.


We also have a set of backups at `/cluster/projects/nn9986k/data/genomescope` which you can look at instead if there were some issues with your job.

(And we have uploaded them here: [linear_plot.png](linear_plot.png), [log_plot.png](log_plot.png), [transformed_linear_plot.png](transformed_linear_plot.png) and [transformed_log_plot.png](transformed_log_plot.png).)

What is the estimated genome size of *Amylomyces rouxii*? 

## Software versions used
```
eval "$(/cluster/projects/nn9986k/miniforge3/bin/conda shell.bash hook)" 
conda activate genomescope
conda list
```
genomescope2 version 2.0.01



|[Previous](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/01_kmers.md)|[Next](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/03_smudgeplot.md)|
|---|---|
