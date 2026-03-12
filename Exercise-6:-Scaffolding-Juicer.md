
**Classwork**

***Login to GACRC teaching cluster***

```
ssh sp36431@teach.gacrc.uga.edu
```

***Go to scratch directory***

```
cd /scratch/sp36431
```

***Change into directory named: Rose_genome_assembly***

```
cd Rose_genome_assembly
ls -l
```

***Change into Analysis directory***

```
cd Analysis
```

***Make a directory inside Analysis, named: 03_Juicer***

```
mkdir 03_Juicer
ls -l
```

***Change into 03_Juicer directory***

```
cd 03_Juicer
```
***Make a directory inside 03_Juicer named: Primary***

```
mkdir Primary
``` 

***Change into Primary directory***
```
cd Primary
```
***Make three folder inside Primary directory named:fastq, references, restriction_sites***

```
mkdir fastq
mkdir restriction_sites
mkdir references
ls -l
```
-    fastq
-    references
-    restriction_sites

***Go to results folder on the Rose_genome_assembly directory***

```
cd ..
cd ..
cd ..
cd Results/
ls -l
```
-    01_Hifiasm_Results
-    02_Hifiasm_Results


***Change into 01_Hifiasm_Results directory****

```
cd 01_Hifiasm_Results
ls -l
pwd
```
-    Hifiasm_output.bp.p_ctg.fasta
-    Hifiasm_output.bp.p_ctg.stats.txt
-    /scratch/sp36431/Rose_genome_assembly/Results/01_Hifiasm_Results

***Now, go to references folder under Primary directory***

```
cd ..
cd ..
cd Analysis
ls -l
cd 03_Juicer
ls -l
cd Primary
ls -l
cd references

```
***Copy the fasta file from 01_Hifiasm_Results in this references directory***

```
cp /scratch/sp36431/Rose_genome_assembly/Results/01_Hifiasm_Results/Hifiasm_output.bp.p_ctg.fasta .

ls -l
```

-    Hifiasm_output.bp.p_ctg.fasta

***Look into bwa module, and load the module and indexing***

```
module spider bwa
ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output.bp.p_ctg.fasta
```

***Go to restriction_sites folder under Primary directory***

```
cd ..
ls -l
cd restriction_sites/
ls -l
```

***See the python module, load it and run the following commands***

```
which python (Note: this shows if Python is already loaded or not)

ml Python/3.12.3-GCCcore-13.3.0

python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output.bp.p_ctg ../references/Hifiasm_output.bp.p_ctg.fasta

ls -l


awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output.bp.p_ctg_DpnII.txt > Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes
cd ..


```
-   Hifiasm_output.bp.p_ctg_DpnII.txt
-   Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes


***Go to fastq folder of Primary, and here, copy fastq Hi-C files***

```
cd fastq
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Hi-C_Data/subset*.fastq .
ls -l
cd ..
```
-   subset_SRR29288224_1.fastq
-   subset_SRR29288224_2.fastq

***Go to primary directory create a nano script***

```
nano juicer.sh

```
***Write the following command inside this script***

```
#!/bin/bash
#SBATCH --job-name=Juicer_output
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Juicer_output_%j.out
#SBATCH --error=Juicer_output_%j.err


#load the juicer module and run the command

ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9

juicer.sh \
        -g Hifiasm_output.bp.p_ctg \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output.bp.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output.bp.p_ctg_DpnII.txt


```

***Submit the batch job***

```
sbatch juicer.sh
```

***Look into Primary directory***

```
ls -l
```

-   Juicer_output_11659.err
-   Juicer_output_11659.out
-   fastq
-   juicer.sh
-   references
-   restriction_sites


***Open .out file***

```
less  Juicer_output_11659.out
```

-   It said couldnot find fastq file

***Rename the two fastq Hi-C files of the fastq folder of Primary directory***

```
cd fastq/
ls -l
mv subset_SRR29288224_1.fastq subset_SRR29288224_R1.fastq
mv subset_SRR29288224_2.fastq subset_SRR29288224_R2.fastq
ls -l
cd ..
ls -l
rm Juicer_output_11659.err
rm Juicer_output_11659.out
ls -l
```
-   fastq
-   juicer.sh
-   references
-   restriction_sites

***Again submit the batch job (you need to be in Primary directory)***

```
sbatch juicer.sh
```

***Now, again look into Primary directory***

```
ls -l
```

-   Juicer_output_11659.err
-   Juicer_output_11659.out
-   aligned
-   fastq
-   juicer.sh
-   references
-   restriction_sites
-   splits
 
***Change into aligned directory***

```
cd aligned
ls -l
pwd
```
-   abnormal.sam
-   collisions.txt
-   collisions_nodups.txt
-   dups.txt
-   header
-   inter.hic
-   inter.txt
-   inter_30.hic
-   inter_30.txt
-   inter_30_contact_domains
-   inter_30_hists.m
-   inter_30_loops
-   inter_hists.m
-   merged_nodups.txt
-   merged_sort.txt
-   opt_dups.txt
-   unmapped.sam
 
- /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Primary/aligned

***Open the new terminal, and transfer the inter.hic and merged_nodups.txt files into your local computer***

```
cd Desktop
cd PBGG\ 8900/

scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Primary/aligned/inter.hic .

scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Primary/aligned/merged_nodups.txt .

```

[merged_nodups.txt](https://github.com/user-attachments/files/25921267/merged_nodups.txt)



***Open the [Juicebox](https://aidenlab.org/juicebox/), and upload your local  .hic hap1 file***

[Juicebox_classwork.pdf](https://github.com/user-attachments/files/25921333/Juicebox_classwork.pdf)


***Homework***

***Login to GACRC teaching cluster***

```
ssh sp36431@teach.gacrc.uga.edu
```

***Go to scratch directory***

```
cd /scratch/sp36431
```

***Change into directory named: Rose_genome_assembly***

```
cd Rose_genome_assembly
ls -l
```

***Change into Analysis directory***

```
cd Analysis
```

***Change into 03_Juicer directory***

```
cd 03_Juicer
```
***Make a directory inside 03_Juicer named: Secondary***

```
mkdir Secondary
``` 

***Change into Secondary directory***
```
cd Secondary
```
***Make three folders inside the Secondary directory named: fastq, references, restriction_sites***

```
mkdir fastq
mkdir restriction_sites
mkdir references
ls -l
```
-    fastq
-    references
-    restriction_sites

***Go to 02_Hifiasm folder on the Analysis section of Rose_genome_assembly directory***

```
cd ..
cd ..
ls -l
cd 02_Hifiasm/
ls -l
```
-    We can see .gfa file, that needs to be converted into .fasta file

***Convert .gfa file into .fasta file***

```
awk '/^S/{print ">"$2;print $3}' Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.gfa > Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.fasta

awk '/^S/{print ">"$2;print $3}' Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.gfa > Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.fasta


pwd
```

-   /scratch/sp36431/Rose_genome_assembly/Analysis/02_Hifiasm

***Go to results directory, and create a new folder named: 03_Hifiasm_Results, change into 03_Hifiasm_Results directory, and copy the hap1 and hap2 fasta files***

```
mkdir 03_Hifiasm_Results
cd 03_Hifiasm_Results
cp /scratch/sp36431/Rose_genome_assembly/Analysis/02_Hifiasm/Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.fasta .

cp /scratch/sp36431/Rose_genome_assembly/Analysis/02_Hifiasm/Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.fasta .

```

***Go to the references directory of Secondary and copy both hap1 and hap2 files from 03_Hifiasm_Results directory***


```
cd ..
cd ..
ls -l
cd Analysis
ls -l
cd 03_Juicer
ls -l
cd Secondary 
ls -l
cd references

cp /scratch/sp36431/Rose_genome_assembly/Results/03_Hifiasm_Results/Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.fasta .

cp /scratch/sp36431/Rose_genome_assembly/Results/03_Hifiasm_Results/Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.fasta .

```

***In the reference directory of Secondary, load the module BWA and index***

```
ml BWA/0.7.18-GCCcore-13.3.0
bwa index Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.fasta
bwa index Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.fasta
```

***Change into restriction_sites of Secondary directory, load Python module, and run the remaining command***
```
cd ..
cd restriction_sites
ml Python/3.12.3-GCCcore-13.3.0
python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output_with_Hi-C.hic.hap1.p_ctg ../references/Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.fasta


python /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/misc/generate_site_positions.py DpnII Hifiasm_output_with_Hi-C.hic.hap2.p_ctg ../references/Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.fasta


awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output_with_Hi-C.hic.hap1.p_ctg_DpnII.txt > Hifiasm_output_with_Hi-C.hic.hap1.p_ctg_DpnII.chrom.sizes


awk 'BEGIN{OFS="\t"}{print $1, $NF}' Hifiasm_output_with_Hi-C.hic.hap2.p_ctg_DpnII.txt > Hifiasm_output_with_Hi-C.hic.hap2.p_ctg_DpnII.chrom.sizes

```

***Go to fastq of Secondary directory, copy the two with Hi-C files***

```
cd ..
cd fastq

cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Hi-C_Data/subset*.fastq .

ls -l

```
- `Note: these two fastq files were already renamed to subset_SRR29288224_R1.fastq and subset_SRR29288224_R2.fastq.`


***Create a nano script in the Secondary directory***

```
cd ..
nano juicer_hap1.sh

```
***Inside the nano script, write the following codes***

```
#!/bin/bash
#SBATCH --job-name=juicer_hap1
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=juicer_hap1_%j.out
#SBATCH --error=juicer_hap1_%j.err

#Load juicer module and run the command

ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9



juicer.sh \
        -g hap1 \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./referenceshap1/Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.fasta \
        -p ./restriction_siteshap1/Hifiasm_output_with_Hi-C.hic.hap1.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_siteshap1/Hifiasm_output_with_Hi-C.hic.hap1.p_ctg_DpnII.txt


```

***Submit the batch job***

```
sbatch juicer_hap1.sh
```

***Look into secondary directory***

```
ls -l

```
-   aligned
-   juicer_hap1_11675.err
-   juicer_hap1_11675.out
-   fastq
-   juicer_hap1.sh
-   references
-   restriction_sites
-   splits

***Change into aligned directory***

```
cd aligned
ls -l
pwd
```
-   abnormal.sam
-   collisions.txt
-   collisions_nodups.txt
-   dups.txt
-   header
-   inter.hic
-   inter.txt
-   inter_30.hic
-   inter_30.txt
-   inter_30_contact_domains
-   inter_30_hists.m
-   inter_30_loops
-   inter_hists.m
-   merged_nodups.txt
-   merged_sort.txt
-   opt_dups.txt
-   unmapped.sam
 
- /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Secondary/aligned

***Open the new terminal, and transfer the inter.hic and merged_nodups.txt files into your local computer***

```
cd Desktop
cd PBGG\ 8900/

scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Secondary/aligned/inter.hic .

scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Secondary/aligned/merged_nodups.txt .

```
[merged_nodups.txt(hap1).txt](https://github.com/user-attachments/files/25923373/merged_nodups.txt.hap1.txt)


***Open the [Juicebox](https://aidenlab.org/juicebox/), and upload your local  .hic file***

[Juicebox_hap1.pdf](https://github.com/user-attachments/files/25923371/Juicebox_hap1.pdf)


***Go to main terminal, create a folder named hap2 in the secondary directory, copy all the files of fastq, references, restriction_sites directories from secondary into hap2, create a nano script named: juicer_hap2.sh***

```
cd ..
mkdir hap2
pwd
cp -r /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Secondary/fastq .
cp -r /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Secondary/references .
cp -r /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Secondary/restriction_sites .
nano juicer_hap2.sh
```

***Inside the nano script, write the following code***

```
#!/bin/bash
#SBATCH --job-name=juicer_hap2
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=juicer_hap2_%j.out
#SBATCH --error=juicer_hap2_%j.err

#Load juicer module and run the command

ml Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9

juicer.sh \
        -g hap2 \
        -D /apps/eb/Juicer/1.6-foss-2022a-CUDA-11.7.0-juicebox-1.9.9/CPU/ \
        -z ./references/Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.fasta \
        -p ./restriction_sites/Hifiasm_output_with_Hi-C.hic.hap2.p_ctg_DpnII.chrom.sizes \
        -y ./restriction_sites/Hifiasm_output_with_Hi-C.hic.hap2.p_ctg_DpnII.txt

```

***Submit the batch job***

```
sbatch juicer_hap2.sh

ls -l
```

-   aligned
-   fastq
-   juicer_hap2.sh
-   juicer_hap2_11676.err
-   juicer_hap2_11676.out
-   references
-   restriction_sites
-   splits

***Change into aligned directory***

```
cd aligned
ls -l
pwd
```
-   abnormal.sam
-   collisions.txt
-   collisions_nodups.txt
-   dups.txt
-   header
-   inter.hic
-   inter.txt
-   inter_30.hic
-   inter_30.txt
-   inter_30_contact_domains
-   inter_30_hists.m
-   inter_30_loops
-   inter_hists.m
-   merged_nodups.txt
-   merged_sort.txt
-   opt_dups.txt
-   unmapped.sam
 
- /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Secondary/hap2/aligned

***Open the new terminal, and transfer the inter.hic and merged_nodups.txt files into your local computer***

```
cd Desktop
cd PBGG\ 8900/

scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Secondary/hap2/aligned/inter.hic .

scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Secondary/hap2/aligned/merged_nodups.txt .

```

[merged_nodups.txt(hap2).txt](https://github.com/user-attachments/files/25923636/merged_nodups.txt.hap2.txt)


***Open the [Juicebox](https://aidenlab.org/juicebox/), and upload your local  .hic hap 2 file***

[Juicebox_hap2.pdf](https://github.com/user-attachments/files/25923638/Juicebox_hap2.pdf)


