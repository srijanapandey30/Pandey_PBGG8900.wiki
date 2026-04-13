# Classwork

***Login to GACRC teaching cluster***

```
ssh sp36431@teach.gacrc.uga.edu
```

***Go to scratch directory***

```
cd /scratch/sp36431
```

***Create a directory named: Variant_calling***

```

mkdir Variant_calling
```
***Change to this directory***

```
cd Variant_calling
```

***Make new directory under Variant_calling directory: 5_GATK_HW***

```
mkdir 5_GATK_HW
```
***Make a nano script: fastqc.sh***
```
#!/bin/bash

#SBATCH --job-name=fastqc
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=fastqc_%j.out
#SBATCH --error=fastqc_%j.err


#Load module SRA-Toolkit

module load SRA-Toolkit/3.2.0-gompi-2024a


#Download the accession from NCBI using the prefetch command

prefetch SRR7774168

#Split the output into two files

fasterq-dump --split-files SRR7774168.sra

#Load FastQC module

module load FastQC/0.12.1-Java-11

#Make a directory named resultsvc

mkdir -p resultsvc

#Run FastQC

fastqc –o resultsvc SRR7774168_1.fastq
fastqc –o resultsvc SRR7774168_2.fastq
```

[trimmed_R2_fastqc.html](https://github.com/user-attachments/files/26691904/trimmed_R2_fastqc.html)


[trimmed_R1_fastqc.html](https://github.com/user-attachments/files/26691912/trimmed_R1_fastqc.html)


***Look over the per-base sequence content and per-base sequence quality, and the graph looks like a straight line, except for the first 5 read positions. However, I want to trim first 10 and last 10 read positions using CUTADAPT create a nano script for this***


```
nano cutadaptclass.sh
```
```
#!/bin/bash

#SBATCH --job-name=cutadaptclass
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=cutadaptclass_%j.out
#SBATCH --error=cutadaptclass_%j.err

#Load the module cutadapt

ml cutadapt/4.9-GCCcore-13.3.0


#Run the following command

cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 10,10 -m 30 -o trimmed_R1.fastq -p trimmed_R2.fastq SRR7774168_1.fastq SRR7774168_2.fastq

```
- 
<img width="670" height="226" alt="Screenshot 2026-04-01 at 6 03 42 PM" src="https://github.com/user-attachments/assets/21118483-cfa5-4502-891e-e66f3a5dd486" />

***Create a nano script***

















