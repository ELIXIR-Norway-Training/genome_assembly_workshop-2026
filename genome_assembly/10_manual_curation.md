# Manual curation tutorial

Although hifiasm is a pretty good assembler and YaHS an equally good scaffolder, assembly errors do occur. Whether there are contigs that are misassembled, or scaffolds that are harder for the software to place, sometimes we need to manually curate the assemblies in order to reach the [desired standards](https://www.earthbiogenome.org/report-on-assembly-standards). 

Here we will do a simplified version of the curation step, basically setting up some tracks that can be viewed in [**PretextView**](https://github.com/sanger-tol/PretextView). 

There are larger pipelines available to create the correct input, mainly from Sanger, [https://pipelines.tol.sanger.ac.uk/treeval](https://pipelines.tol.sanger.ac.uk/treeval) and [https://pipelines.tol.sanger.ac.uk/curationpretext](https://pipelines.tol.sanger.ac.uk/curationpretext). We have not able to test these yet, but they certainly are worth a second look.

To read more about manual curation in general, you can take a look at [this publication](https://academic.oup.com/gigascience/article/10/1/giaa153/6072294).

As the title of this workshop is, telomere-to-telomere genome assembly, you'd ideally have exactly that, an assembly without gaps. However, it is at least worthwhile to take a look at the Hi-C contact map to ensure that the assembly looks correct. 

## Running the curation suite

### Run the suite

As with the other programs in the assembly pipeline, we have set up a script for you (see the code chunk below):

```
#!/bin/bash
#SBATCH --job-name=curation
#SBATCH --account=nn9986k
#SBATCH --time=1:0:0
#SBATCH --mem-per-cpu=10G
#SBATCH --ntasks-per-node=10

eval "$(/cluster/projects/nn9986k/miniforge3/bin/conda shell.bash hook)" 

conda activate curation

cat $1 |sed "s/>/>H1_/g" > ref.fa 
cat $2 |sed "s/>/>H2_/g" >> ref.fa 


#basename=${1##*/}
#prefix=${4}

minibwa index ref.fa
samtools faidx ref.fa
minibwa map --hic \
	-t 10 \
	ref.fa \
        $3 \
	$4 \
|samtools view -buS - | samtools sort -@2 -n -T tmp_n -O bam - \
|samtools fixmate -mr - -|samtools sort -@2 -T hic_tmp -O bam - | samtools markdup -rsS - -  2> hic_markdup.stats |samtools sort -@2  -T temp_n -O bam > hic_markdup.sort.bam

samtools view -h hic_markdup.sort.bam | PretextMap -o minibwa_map.pretext --sortby length --sortorder descend --mapq 0

minimap2 -ax map-hifi \
         -t 5 ref.fa \
	$5 \
| samtools sort -@2 -O BAM -o pb_coverage.bam

samtools view -b -F 256 pb_coverage.bam > pb_coverage_pri.bam

samtools index pb_coverage_pri.bam

bamCoverage -b pb_coverage_pri.bam -o pb_coverage.bw

minimap2 -ax lr:hq \
         -t 5 ref.fa \
        $6 \
| samtools sort -@2 -O BAM -o ont_coverage.bam

samtools view -b -F 256 ont_coverage.bam > ont_coverage_pri.bam

samtools index ont_coverage_pri.bam

bamCoverage -b ont_coverage_pri.bam -o ont_coverage.bw

seqtk cutN -g ref.fa | awk 'BEGIN { OFS = "\t" } {    print $0, sqrt(($3-$2)*($3-$2))}' > ref.fa.gaps.bed

tidk search --string TTAGGG -d . --output ref ref.fa -e bedgraph

cp minibwa_map.pretext final.pretext

bigWigToBedGraph pb_coverage.bw  /dev/stdout |PretextGraph -i final.pretext -n "PB coverage"
bigWigToBedGraph ont_coverage.bw  /dev/stdout |PretextGraph -i final.pretext -n "ONT coverage"


cat ref.fa.gaps.bed  | PretextGraph -i final.pretext -n "gaps"

cat ref_telomeric_repeat_windows.bedgraph | PretextGraph -i final.pretext -n "telomeres"

```

This script creates both the Hi-C contact map that we'll use in PretextView, and the overlays we'll use to inform our edits during curation. 

### Starting the script

To run the script above, create a `run.sh` file in a new `curation` directory, and run the code using `sh run.sh`. 

```
sbatch /cluster/projects/nn9986k/scripts/curation.sh \
../decontamination/hap1_scaffolds_final.fa  ../decontamination/hap2_scaffolds_final.fa \
/cluster/projects/nn9986k/data/ggAmyRoux1.50x.hic.R1.fastq.gz \
/cluster/projects/nn9986k/data/ggAmyRoux1.50x.hic.R2.fastq.gz \
/cluster/projects/nn9986k/data/ggAmyRoux1.40x.pb.fastq.gz  \
/cluster/projects/nn9986k/data/ggAmyRoux1.50x.ont.fastq.gz
```

After this is finished, you should have an final.pretext file which can be used for manual curation. 

If you don´t want to wait for your scripts to finish, and you want to start curating right away, we have provided the file you need to do so. To download the PRETEXT file to your local computer, open a new terminal window, navigate to where you want to place the file, and use the code below:

```
scp -r <username>@saga.sigma2.no:/cluster/projects/nn9986k/data/final.pretext .

```

## Software versions used
```
eval "$(/cluster/projects/nn9986k/miniforge3/bin/conda shell.bash hook)" 
conda activate curation
conda list
```

deeptools version 4.1.0 

pretextgraph version 0.1.0

pretextsnapshot version 0.2.0

pretextmap version 0.2.4 

ucsc-bigwigtobedgraph version 502

minibwa version 0.7 

minimap2 version 2.31 

samtools version 1.25

seqtk version 1.5

tidk version 0.5

In addition, agp-to-fasta is installed via pip:
pip install --no-cache-dir "tola-agp-tpf-utils@git+https://github.com/sanger-tol/agp-tpf-utils"

|[Previous](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/day1_genome_assembly/09_decontamination.md)|[Next](https://github.com/ELIXIR-Norway-Training/genome_assembly_workshop-2026/blob/main/genome_assembly/11_pretextview.md)|
|---|---|
