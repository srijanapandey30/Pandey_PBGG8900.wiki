# Homework with own accession- SRR7774168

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

***Load SRA-Toolkit***

```
module load SRA-Toolkit/3.2.0-gompi-2024a
```

***Download the accession from NCBI using the prefetch command***

```
prefetch SRR7774168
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

#Split the output into two files

fasterq-dump --split-files SRR7774168.sra

#Load FastQC module

module load FastQC/0.12.1-Java-11

#Run FastQC

fastqc –o results1 SRR7774168_1.fastq
fastqc –o results2 SRR7774168_2.fastq

```


-    [SRR7774168_1_fastqc.html](https://github.com/user-attachments/files/26692756/SRR7774168_1_fastqc.html)

-    [SRR7774168_2_fastqc.html](https://github.com/user-attachments/files/26692757/SRR7774168_2_fastqc.html)

<img width="644" height="188" alt="Screenshot 2026-04-13 at 8 48 22 PM" src="https://github.com/user-attachments/assets/72c3ef37-077b-4a75-bfe8-82e71f09cf04" />

***Look over the per-base sequence content and per-base sequence quality, and the graph looks like a straight line, except for the first 5 read positions. However, I want to trim the first 10 and last 10 read positions using CUTADAPT, create a nano script for this***


***Make a nano script: cutadapt.sh to trim your reads, and run fastqc of trimmed data***

```
nano cutadapt.sh
```

***Run and submit batch job: cutadapt.sh***

```
#!/bin/bash

#SBATCH --job-name=cutadapt
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=cutadapt_%j.out
#SBATCH --error=cutadapt_%j.err

#Load the module cutadapt

ml cutadapt/4.9-GCCcore-13.3.0

#Run the following command

cutadapt -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA -A AGATCGGAAGAGCGTCGTGTAGGGAAAGAGTGT -q 10,10 -m 30 -o trimmed_R1.fastq -p trimmed_R2.fastq SRR7774168_1.fastq  SRR7774168_2.fastq

#Load FastQC module

module purge
module load FastQC/0.12.1-Java-11

#Run fastqc for the trimmed fastq file

fastqc -o results_trimmed trimmed_R1.fastq trimmed_R2.fastq

```

```
sbatch cutadapt.sh
```
[trimmed_R2_fastqc.html](https://github.com/user-attachments/files/26691904/trimmed_R2_fastqc.html)

[trimmed_R1_fastqc.html](https://github.com/user-attachments/files/26691912/trimmed_R1_fastqc.html)

<img width="660" height="355" alt="Screenshot 2026-04-13 at 10 30 57 PM" src="https://github.com/user-attachments/assets/e0fc36e5-e597-4e8b-869c-7933d385dbbe" />


***Copy the reference genome***

```
cp /work/pbgg8900/instructor_data/Chocolate_Genome/Tcacao_523_v2.Chrom.0.fa .

```

***Run the script: Index the reference genome***

```
nano mapping.sh
```

```
#!/bin/bash
#SBATCH --job-name=mapping
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=4
#SBATCH --ntasks=1
#SBATCH --mem=16gb
#SBATCH --time=24:00:00
#SBATCH --output=mapping_%j.out
#SBATCH --error=mapping_%j.err

# Load modules
module load BWA
module load SAMtools/1.21-GCC-13.3.0

# Step 1: Index the reference genome
bwa index Tcacao_523_v2.Chrom.0.fa

# Step 2: Align trimmed reads to the reference genome and convert SAM to BAM
bwa mem -t 4 Tcacao_523_v2.Chrom.0.fa trimmed_R1.fastq trimmed_R2.fastq | \
samtools view -bS -o SRR7774168.bam

# Step 3: Sort BAM file
samtools sort -@ 4 SRR7774168.bam -o SRR7774168.sorted.bam

# Step 4: Index sorted BAM file
samtools index SRR7774168.sorted.bam

# Homework 1: Convert BAM to SAM
samtools view -h SRR7774168.sorted.bam > SRR7774168.sorted.sam

# Homework 2: Find the percentage of reads mapped
samtools flagstat SRR7774168.sorted.bam > mapping_stats.txt

#Percentage of mapped reads

samtools flagstat SRR7774168.sorted.bam > SRR7774168.sorted.stats

```
<img width="662" height="242" alt="Screenshot 2026-04-13 at 9 14 33 PM" src="https://github.com/user-attachments/assets/c04ceaf9-213c-4e68-bc10-5f3138f6b0a3" />

```
sbatch mapping.sh
```

***Adding read groups***

```
head -n1 /scratch/sp36431/Variant_Calling/2_Chocolategenome/trimmed_R1.fastq | cut -f 1 -d ' '

```


***Run batch job: picardhw.sh***

```
#!/bin/bash

#SBATCH --job-name=picardhw
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=picardhw_%j.out
#SBATCH --error=picardhw_%j.err


#Run picard

module spider picard

module load picard/3.3.0-Java-17

java -jar $EBROOTPICARD/picard.jar \
AddOrReplaceReadGroups \
I=SRR7774168.sorted.bam \
O=Final_SRR7774168_sorted_read_groups.bam \
RGSM=SRR7774168 \
RGLB=SRR7774168 \
RGPL=illumina \
RGPU=@SRR7774168.1

```
```
sbatch picardhw.sh
```

<img width="743" height="300" alt="Screenshot 2026-04-13 at 9 33 25 PM" src="https://github.com/user-attachments/assets/a38690b8-6c21-4d94-b4e6-64137592aeb6" />


***Run batch job for indexing the Picard output:picardindex.sh***

```
#!/bin/bash

#SBATCH --job-name=picardhw_index
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=picardhw_index_%j.out
#SBATCH --error=picardhw_index_%j.err


#Run picard

ml SAMtools/1.21-GCC-13.3.0

module spider picard

module load picard/3.3.0-Java-17

samtools index Final_SRR7774168_sorted_read_groups.bam

```
```
sbatch picardindex.sh
```

<img width="791" height="339" alt="Screenshot 2026-04-13 at 10 15 01 PM" src="https://github.com/user-attachments/assets/3eddb839-3ffe-4d41-b3fc-231d01b382e0" />


***Run batch job for indexing the Picard output: rmsorts_duplicates.sh***

```
nano rmsorts_duplicates.sh
```

```
#!/bin/bash

#SBATCH --job-name=rm_sorts_duplicates
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=rm_sorts_duplicates_%j.out
#SBATCH --error=rm_sorts_duplicates_%j.err

#Run command

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk MarkDuplicatesSpark \
 -I Final_SRR7774168_sorted_read_groups.bam \
 -M Final_SRR7774168_metrics_dup.txt \
 -O Final_SRR7774168_sorted_dup_reads.bam

# Index your bam file
samtools index Final_SRR7774168_sorted_dup_reads.bam

```

```
sbatch rmsorts_duplicates.sh
```

<img width="770" height="439" alt="Screenshot 2026-04-13 at 10 15 55 PM" src="https://github.com/user-attachments/assets/e3f4d9ad-9d1d-47e9-b8b7-c2f2f6d8a1bd" /> 


***Run batch job: alignment matrices using Picard: nano alignmat.sh***

```
#!/bin/bash

#SBATCH --job-name=alignmat
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=alignmat_%j.out
#SBATCH --error=alignmat_%j.err


#Run command-Alignment matrices using Picard

module load picard/3.3.0-Java-17

module load SAMtools/1.21-GCC-13.3.0


java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics \
  R=Tcacao_523_v2.Chrom.0.fa \
  INPUT=Final_SRR7774168_sorted_dup_reads.bam \
  OUTPUT=Final_SRR7774168_Alignment_metrics.txt

```
```
sbatch alignmat.sh
```

Final_SRR7774168_Alignment_metrics.txt

<img width="1699" height="1178" alt="Screenshot 2026-04-13 at 9 42 26 PM" src="https://github.com/user-attachments/assets/fc0d381e-62e4-4474-be94-d40cc8ff8a00" />


<img width="780" height="449" alt="Screenshot 2026-04-13 at 10 18 51 PM" src="https://github.com/user-attachments/assets/9fd305fd-ab7a-4544-aebf-ae5fa927916f" />


Step 13: ***Run batch job: calling variant: calling_variant.sh***

```
#!/bin/bash

#SBATCH --job-name=calling_variant
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=calling_variant_%j.out
#SBATCH --error=calling_variant_%j.err


#Run command for calling variant

module load SAMtools/1.21-GCC-13.3.0

module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Prepare Reference for GATK

gatk CreateSequenceDictionary -R Tcacao_523_v2.Chrom.0.fa

samtools faidx Tcacao_523_v2.Chrom.0.fa

# Call variant for base callibaration

gatk HaplotypeCaller \
 -R Tcacao_523_v2.Chrom.0.fa \
 -I Final_SRR7774168_sorted_dup_reads.bam \
 -O Final_SRR7774168_Variant_raw.vcf

```
```
sbatch calling_variant.sh

```

<img width="893" height="587" alt="Screenshot 2026-04-13 at 10 20 19 PM" src="https://github.com/user-attachments/assets/7b4ec046-c896-4fca-9924-88e48ecefd08" />


Step 14: ***Run batch job: Extracting SNPs and Indels: extSNP_Indels.sh***

```

#!/bin/bash

#SBATCH --job-name=ext_SNP_indels
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=ext_SNP_indels_%j.out
#SBATCH --error=ext_SNP_indels_%j.err


#Run command for separate out indels, and SNPs for further processing

module load picard/3.3.0-Java-17
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Select SNPs
gatk SelectVariants \
  -R Tcacao_523_v2.Chrom.0.fa \
  -V Final_SRR7774168_Variant_raw.vcf \
  --select-type SNP \
  -O Final_SRR7774168_SNP_raw.vcf

# Select INDELs
gatk SelectVariants \
  -R Tcacao_523_v2.Chrom.0.fa \
  -V Final_SRR7774168_Variant_raw.vcf \
  --select-type INDEL \
  -O Final_SRR7774168_INDEL_raw.vcf

```

```
sbatch extSNP_Indels.sh
```

<img width="812" height="662" alt="Screenshot 2026-04-13 at 10 21 24 PM" src="https://github.com/user-attachments/assets/c29aff05-6b2b-48ff-b3a8-3be6427b2145" />


Step 15: ***Run batch job: Filter SNPs and Indels: filterSNP_Indels.sh***

```
#!/bin/bash

#SBATCH --job-name=filter_SNP_indels
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=filter_SNP_indels_%j.out
#SBATCH --error=filter_SNP_indels_%j.err


#Run command to filter SNPs and Indels
module load picard/3.3.0-Java-17
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Run VariantFiltration for SNPs
gatk VariantFiltration \
  -R Tcacao_523_v2.Chrom.0.fa \
  -V Final_SRR7774168_SNP_raw.vcf \
  --filter-name "QD_filter" --filter "QD < 2.0" \
  --filter-name "FS_filter" --filter "FS > 60.0" \
  --filter-name "MQ_filter" --filter "MQ < 40.0" \
  --filter-name "SOR_filter" --filter "SOR > 4.0" \
  -O Final_SRR7774168_SNP_filtered.vcf

# Run VariantFiltration for INDELs
gatk VariantFiltration \
  -R Tcacao_523_v2.Chrom.0.fa \
  -V Final_SRR7774168_INDEL_raw.vcf \
  --filter-name "QD_filter" --filter "QD < 2.0" \
  --filter-name "FS_filter" --filter "FS > 200.0" \
  --filter-name "MQ_filter" --filter "MQ < 40.0" \
  --filter-name "SOR_filter" --filter "SOR > 10.0" \
  -O Final_SRR7774168_INDEL_filtered.vcf

```
```
sbatch filterSNP_Indels.sh
```

<img width="847" height="740" alt="Screenshot 2026-04-13 at 10 22 13 PM" src="https://github.com/user-attachments/assets/afda63f2-121e-43c4-802b-f2c29f0cf37d" />


Step 16: ***Run batch job: Remove Filtered Variants: rmfiltered_variants.sh***

```
#!/bin/bash

#SBATCH --job-name=remove_filter_SNP_indels
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=remove_filter_SNP_indels_%j.out
#SBATCH --error=remove_filter_SNP_indels_%j.err


#Load modules
module load picard/3.3.0-Java-17
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

# Run command to only keep variants that pass out filter
gatk SelectVariants \
  --exclude-filtered \
  -V Final_SRR7774168_SNP_filtered.vcf \
  -O Final_SRR7774168_BR_SNP_filtered.vcf

# Remove filtered INDELs
gatk SelectVariants \
  --exclude-filtered \
  -V Final_SRR7774168_INDEL_filtered.vcf \
  -O Final_SRR7774168_BR_INDEL_filtered.vcf


```

```
sbatch rmfiltered_variants.sh

```


<img width="888" height="843" alt="Screenshot 2026-04-13 at 10 23 16 PM" src="https://github.com/user-attachments/assets/ce92eb4e-c2b0-4a4a-b756-4e3e9ed8206f" />


Step 17: ***Run batch job: Base recalibration: baserecalibration.sh***

```
#!/bin/bash

#SBATCH --job-name=base_recalibration
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=base_recalibration_%j.out
#SBATCH --error=base_recalibration_%j.err


#Load modules
module load picard/3.3.0-Java-17
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17


#Base recalibration

gatk BaseRecalibrator \
 -R Tcacao_523_v2.Chrom.0.fa \
 -I Final_SRR7774168_sorted_dup_reads.bam \
 --known-sites Final_SRR7774168_BR_SNP_filtered.vcf \
 --known-sites Final_SRR7774168_BR_INDEL_filtered.vcf \
 -O Final_SRR7774168_Recalibration_data.table

```
```
sbatch baserecalibration.sh
```


<img width="883" height="897" alt="Screenshot 2026-04-13 at 10 23 48 PM" src="https://github.com/user-attachments/assets/b282c7a4-48f9-43d5-8ad6-d42cf034aa34" />


```
less Final_SRR7774168_Recalibration_data.table

```

Step 18: ***Run batch job: Apply Base recalibration: recalibrateBAM.sh***

```
#!/bin/bash

#SBATCH --job-name=recalibrate_BAM
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=recalibrate_BAM_%j.out
#SBATCH --error=recalibrate_BAM_%j.err


#Load modules
module load picard/3.3.0-Java-17
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17


#Apply base recalibration

gatk ApplyBQSR \
 -R Tcacao_523_v2.Chrom.0.fa \
 -I Final_SRR7774168_sorted_dup_reads.bam \
 -bqsr Final_SRR7774168_Recalibration_data.table \
 -O Final_SRR7774168_BR_reads.bam

```
```
sbatch recalibrateBAM.sh
```

<img width="916" height="983" alt="Screenshot 2026-04-13 at 10 25 10 PM" src="https://github.com/user-attachments/assets/0e875074-92d9-4718-b990-fc6cca16f4bc" />


Step 19: ***Run batch job: Variant calling: variant_Calling_final.sh***

```
#!/bin/bash

#SBATCH --job-name=variant_calling_final
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=8
#SBATCH --ntasks=1
#SBATCH --mem=32gb
#SBATCH --time=12:00:00
#SBATCH --output=variant_calling_final_%j.out
#SBATCH --error=variant_calling_final_%j.err

# Load modules
module purge
module load picard/3.3.0-Java-17
module load SAMtools/1.21-GCC-13.3.0
module load GATK/4.6.0.0-GCCcore-13.2.0-Java-17

gatk HaplotypeCaller \
  -R Tcacao_523_v2.Chrom.0.fa \
  -I Final_SRR7774168_BR_reads.bam \
  -O Final_SRR7774168_BR_variant_raw.g.vcf \
  -ERC GVCF \
  --native-pair-hmm-threads 8

```
```
sbatch variant_Calling_final.sh
```

<img width="856" height="899" alt="Screenshot 2026-04-15 at 1 47 50 PM" src="https://github.com/user-attachments/assets/e12a3976-ae15-42d8-a125-754d0aa9582c" />

<img width="707" height="203" alt="Screenshot 2026-04-15 at 1 48 10 PM" src="https://github.com/user-attachments/assets/dcda61a6-8e45-4760-a47d-b8f3f76acaf4" />


