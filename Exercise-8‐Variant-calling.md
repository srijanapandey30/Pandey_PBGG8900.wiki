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

***Make a nano script***

```
#!/bin/bash

#SBATCH --job-name=
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=_%j.out
#SBATCH --error=_%j.err


#Load module SRA-Toolkit

```
module load SRA-Toolkit/3.2.0-gompi-2024a
```

#Download the accession from NCBI using the prefetch command

```
prefetch SRR7774168
```


#Split the output into two files

```
fasterq-dump --split-files SRR7774168.sra
```

#Load FastQC module

```
module load FastQC/0.12.1-Java-11

```

#Make directory named resultsvc

```
mkdir -p resultsvc
```
#Run FastQC

```
fastqc –o resultsvc SRR7774156_1.fastq
fastqc –o resultsvc SRR7774156_2.fastq

```

