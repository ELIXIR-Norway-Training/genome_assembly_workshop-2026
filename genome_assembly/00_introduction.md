# Genome assembly, curation and validation workshop.

Today you'll learn how to assemble a whole genome.

After attending the workshop you will:
- know about the most-used approaches for genome assembly
- be able to assess information contained in sequencing reads
- be able to understand and run a genome assembly
- be able to validate genome assemblies
- know about manual curation of assemblies

## How to use this material
The material for this workshop is written in a way that you can work through it independently of any other resource. The explanations should suffice to understand the material, but contains links to other resources (e.g. scientific papers and/or websites) where you can learn more if you are interested. These links are not necessary to complete the workshop, but are included as reference material that you can use to learn more about the software and concepts used during the workshop. 
Please read both the text and the scripts carefully. If you want to see what a certain program does, you can generally try running it without any arguments. This will in general show you information about the program, and its parameters. Please don't hesitate to ask questions if you want to know more, or if anything is unclear.

## Our dataset
The fungi *Amylomyces rouxii*, a filamentous fungus, is found across the world, but maybe most known for breaking down starches and usage in traditional Asian fermentation. One disclaimer here is that we don't actually understand exactly how and why the genome of this species is as it is. Most [Mucoromycota](https://en.wikipedia.org/wiki/Mucoromycotina) live as haploid, with one copy of their genome. In certain conditions they can have sex, and exchange genetic material. This particular species, *Amylomyces rouxii*, has two copies of its genome. This is likely due to a whole genome duplication, but we are not completely sure. In this workshop we will treat it as diploid, because that serve our purposes, but that might not be correct biologically.  

The [EBP-Nor project](https://www.ebpnor.org/) has sequenced this species, and provide the data on [ENA](https://www.ebi.ac.uk/ena/browser/view/PRJEB131489). This data has been downsampled to enable quicker assembly, so that the different stages can be run through in one day. 

The (haploid) genome itself is around 40 Mb. The ONT data is 7.9 Gb which is around 190x coverage, the PacBio data is 2.8 Gb, which is aroud 70x coverage and the Hi-C data is 22.45 Gb, which is 560x coverage. This has been downsampled to 50x ONT, 40x PacBio and 50x Hi-C using [seqkit](https://bioinf.shenwei.me/seqkit/) for example like this:

```
seqkit sample -p 0.256 ggAmyRoux1.sup.ont.fastq.gz -o ggAmyRoux1.50x.ont.fastq.gz
seqkit sample -p 0.571 ggAmyRoux1_m84108_231103_162623_s3.hifi_reads.fastq.gz -o ggAmyRoux1.40x.pb.fastq.gz
seqkit sample -p 0.0893 R1.fastq.gz -o ggAmyRoux1.50x.hic.R1.fastq.gz
seqkit sample -p 0.0893 R2.fastq.gz -o ggAmyRoux1.50x.hic.R2.fastq.gz
```

We have also uploaded [subsampled reads at Zenodo](https://doi.org/10.5281/zenodo.24835881) so that you can play around with this on your own.

## Package management

Administrating and installing the different programs that are needed in a project can be a hassle. We like conda/mamba to deal with software installation and dependencay manageing, especially [miniforge](https://github.com/conda-forge/miniforge), and have set up different environments we will use for the different analyses. [Bioconda](https://bioconda.github.io) contain a lot of different packages that are relevant for us, and genomics and bioinformatics in general.

To load the conda installation that we have provided for the workshop, run the following line:

```
eval "$(/cluster/projects/nn9986k/miniforge3/bin/conda shell.bash hook)" 
```

Some of the programs we will be using are not available through conda. For most of these we use [Singularity containers](https://docs.sylabs.io/guides/3.5/user-guide/introduction.html). 

For the live workshop, we have set up most scripts and arranged data so it is ready to run, but we ask you to modify them in some cases. We have backups of everything, but please be careful so you don't delete something you shouldn't.

## Infrastructure

For the different analyses we are doing, we will use [Saga](https://documentation.sigma2.no/hpc_machines/saga.html). Everything should be set up properly by now. The project we have at Saga is called 9986k, and the working folder is `/cluster/projects/nn9986k`. You should set up and do stuff in `/cluster/projects/nn9986k/work/$USERNAME`, but we'll come back to that in the next section.

On Saga we will submit jobs/analyses as job scripts. This is for a system called SLURM. Basically, this is instructions to the system for what kind of analysis we are running, or more concretely, how much memory and computing power we need. SLURM manages all the submitted jobs from all users and assigns them to the computing nodes for execution.

A generic job script might look like this (copied from [Saga](https://documentation.sigma2.no/hpc_machines/saga.html)):
```
#SBATCH --account=MyProject
#SBATCH --job-name=MyJob
#SBATCH --time=1-0:0:0
#SBATCH --mem-per-cpu=3G
#SBATCH --ntasks=16

First command
Second command
Another command
...
```
## Other resources about assembly

We are not the first to create a workshop or tutorials about genome assembly. Here are a couple of good sources for more information.

Vertebrate Genomes Project has a workflow they have implemented in Galaxy, but with enough detail that you can run it yourself outside of Galaxy. They also link to a bit of background material. You can reach it here: 
[https://training.galaxyproject.org/training-material//topics/assembly/tutorials/vgp_genome_assembly/tutorial.html](https://training.galaxyproject.org/training-material//topics/assembly/tutorials/vgp_genome_assembly/tutorial.html)

UC Davis Bioinformatics Core has a genome assembly workshop they held in 2020, which also contains a lot of useful information if you want to deep-dive into this subject. Read it here: [https://ucdavis-bioinformatics-training.github.io/2020-Genome_Assembly_Workshop/](https://ucdavis-bioinformatics-training.github.io/2020-Genome_Assembly_Workshop/)

We also try to give links to relevant GitHub repositories and publications/preprints, at least the most essential, across these GitHub pages. This is meant for your own enjoyment and interest. 

## Logging into Saga

You should be able to log into Saga by typing this on the command line:
`ssh <username>@saga.sigma2.no`

Then you can navigate to the working area: 
`cd /cluster/projects/nn9986k/work/`


|[Next](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/01_kmers.md)|
|---|
