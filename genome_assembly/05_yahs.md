# YaHS tutorial

If hifiasm has completetd, than congratulations: you have created your fungal assembly! However, this is not the end of it. While the goal here in this workshop is telomere-to-telomere genome assemblies, we might not always achieve that. Therefore it is good to know about scaffolding, how to combine the generated contigs into larger scaffolds. For this we will use **YaHS**. YaHS stands for “yet another Hi-C scaffolding tool”, and as the name implies, there is a lot of Hi-C scaffolders out there. However, YaHS because it is fast, creates more contiguous scaffolds, with better genome statistics compared to other widely used scaffolders. To learn more about this, click [*here*](https://github.com/c-zhou/yahs), otherwise scroll down to start scaffolding your haplotype-resolved assemblies.

## Scaffolding with YaHS

```
#!/bin/bash
#SBATCH --job-name=scaffolding
#SBATCH --account=nn9986k
#SBATCH --time=1:0:0
#SBATCH --mem-per-cpu=10G
#SBATCH --ntasks-per-node=10

eval "$(/cluster/projects/nn9986k/miniforge3/bin/conda shell.bash hook)" 

conda activate yahs

#basename=${1##*/}
prefix=${4}

minibwa index $1
samtools faidx $1
minibwa map --hic \
	-t 10 \
	$1 \
        $2 \
	$3 \
         |samtools view -b -o ${prefix}_mapping.bam 
samtools sort \
            -@10 \
            -n \
            -T ${prefix}_tmp_n \
            -O bam \
            -o ${prefix}_mapping.sorted.bam \
            ${prefix}_mapping.bam
        samtools fixmate -mr \
            ${prefix}_mapping.sorted.bam \
            ${prefix}_mapping.fixmate.bam
        samtools sort \
            -@10 \
            -T hap1_hic_tmp \
            -O bam \
            -o ${prefix}_mapping.fixmate.sorted.bam \
            ${prefix}_mapping.fixmate.bam
        samtools markdup -rs \
            -@10\
            ${prefix}_mapping.fixmate.sorted.bam \
            ${prefix}_mapping.markdup.bam \
            2> hap1_hic_markdup.stats
        samtools sort \
            -@10 \
            -n \
            -T ${prefix}_temp_n \
            -O bam \
            -o ${prefix}_hic_markdup.sort_n.bam \
            ${prefix}_mapping.markdup.bam

        yahs $1 ${prefix}_mapping.markdup.bam \
            -o ${prefix} \
            1> yahs_${prefix}.out \
            2> yahs_${prefix}.err

```

Again, we have set up this script for you. Create a run.sh in your working folder (`/cluster/projects/nn9986k/work/<username>/scaffolding`) with this content (with `nano` for instance):

```
sbatch /cluster/projects/nn9986k/scripts/scaffolding.sh \
../assembly/assembly.hic.hap1.p_ctg.fa \
/cluster/projects/nn9986k/data/ggAmyRoux1.50x.hic.R1.fastq.gz \
/cluster/projects/nn9986k/data/ggAmyRoux1.50x.hic.R2.fastq.gz \
hap1

sbatch /cluster/projects/nn9986k/scripts/scaffolding.sh \
../assembly/assembly.hic.hap2.p_ctg.fa \
/cluster/projects/nn9986k/data/ggAmyRoux1.50x.hic.R1.fastq.gz \
/cluster/projects/nn9986k/data/ggAmyRoux1.50x.hic.R2.fastq.gz \
hap2

```

When you have done this, you can submit to the cluster by typing `sh run.sh`.

When testing, this ran for 8 minutes. You can monitor the progress with `squeue -u <username>`.

The script above does quite a lot. It maps Hi-C data to the assembly, and then mark and removes duplicates, before the assembly is scaffolded.

## Software versions used
```
eval "$(/cluster/projects/nn9986k/miniconda3/bin/conda shell.bash hook)" 
conda activate yahs
conda list
```
minibwa version 0.7

samtools version 1.25

yahs version 1.2.2

|[Previous](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/04_hifiasm.md)|[Next](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/06_gfastats.md)|
|---|---|
