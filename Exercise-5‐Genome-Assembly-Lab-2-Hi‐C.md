**Classwork**


***Login to GACRC teaching cluster***

```
ssh sp36431@teach.gacrc.uga.edu
```

***Go to scratch directory***

```
cd /scratch/sp36431
```

***Make a directory named: Rose_genome_assembly***

```
mkdir Rose_genome_assembly
```

***Change into this directory***

```
cd Rose_genome_assembly

```

***Make a three different directory inside Rose_genome_assembly: Analysis, Raw_Data, Results***

```
mkdir Analysis
mkdir Raw_Data
mkdir Results

```
***Change into Analysis directory***

```
cd Analysis
```

***Make a directory inside Analysis named: 01_Hifiasm***

```
mkdir 01_Hifiasm
```

***Go back into your Results directory inside Rose_genome_assembly,and make a directory inside Results named: 01_Hifiasm_Results***

```
cd ..
cd Results/
mkdir 01_Hifiasm_Results
ls -l
```

***Go back into your Raw_Data directory inside Rose_genome_assembly,and make a directory inside Raw_Data named: Hi-C Data and Pacbio_Hifi_Data*** 

```
cd ..
cd Raw_Data/
mkdir Hi-C_Data
mkdir Pacbio_Hifi_Data
ls -l
```
***Change into Pacbio_Hifi_Data directory***

```
cd Pacbio_Hifi_Data
```

***Copy the subset dataset into Pacbio_Hifi_Data***

```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Pacbio_Data/subset_SRR29286022.fastq .
ls -l
```

-   subset_SRR29286022.fastq

***Go to Hi-C data and copy the subset dataset into Hi-C_Data***

```
cd ..
cd Hi-C_Data
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Hi-C_Data/subset*.fastq .
ls-l

```
-   subset_SRR29288224_1.fastq
-   subset_SRR29288224_2.fastq

***Go to Analysis directory inside Rose_genome_assembly and change into 01_Hifiasm directory of analysis directory***

```
cd ..
cd Analysis
cd 01_Hifiasm

```
***Soft link the dataset into your working directory***

```
ln -s /scratch/sp36431/Rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq .
ls -l
```
-   subset_SRR29286022.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq

***Create a nano script named: Cherokeerose_without_Hi-C.script.sh***


```
nano Cherokeerose_without_Hi-C.script.sh
```

***Write code for running batch job and run hifiasm without Hi-C data***

```
#!/bin/bash
#SBATCH --job-name=Hifiasm_output_Hi-C
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Hifiasm_output_Hi-C_%j.out
#SBATCH --error=Hifiasm_output_Hi-C_%j.err


#Load Hifiasm module and run the command
ml hifiasm/0.25.0
hifiasm -o Hifiasm_output --hg-size 50m subset_SRR29286022.fastq

```

***Submit the batch job***

```
sbatch Cherokeerose_without_Hi-C.script.sh

```
-   It took around 8-10 mins to run this batch job

***List out the files in 01_Hifiasm of Analysis directory***

```
ls -l
```
-   cherokeerose_without_Hi-C.script.sh
-   Hifiasm_output.bp.hap1.p_ctg.gfa
-   Hifiasm_output.bp.hap1.p_ctg.lowQ.bed
-   Hifiasm_output.bp.hap1.p_ctg.noseq.gfa
-   Hifiasm_output.bp.hap2.p_ctg.gfa
-   Hifiasm_output.bp.hap2.p_ctg.lowQ.bed
-   Hifiasm_output.bp.hap2.p_ctg.noseq.gfa
-   Hifiasm_output.bp.p_ctg.gfa
-   Hifiasm_output.bp.p_ctg.lowQ.bed
-   Hifiasm_output.bp.p_ctg.noseq.gfa
-   Hifiasm_output.bp.p_utg.gfa
-   Hifiasm_output.bp.p_utg.lowQ.bed
-   Hifiasm_output.bp.p_utg.noseq.gfa
-   Hifiasm_output.bp.r_utg.gfa
-   Hifiasm_output.bp.r_utg.lowQ.bed
-   Hifiasm_output.bp.r_utg.noseq.gfa
-   Hifiasm_output.ec.bin
-   Hifiasm_output.ovlp.reverse.bin
-   Hifiasm_output.ovlp.source.bin
-   Hifiasm_output_Hi-C_10840.err
-   Hifiasm_output_Hi-C_10840.out
-   subset_SRR29286022.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq



***Convert the .gfa file to a FASTA file***

```
awk '/^S/{print ">"$2;print $3}' Hifiasm_output.bp.p_ctg.gfa > Hifiasm_output.bp.p_ctg.fasta

ls -l

```
-   Cherokeerose_without_Hi-C.script.sh
-   Hifiasm_output.bp.hap1.p_ctg.gfa
-   Hifiasm_output.bp.hap1.p_ctg.lowQ.bed
-   Hifiasm_output.bp.hap1.p_ctg.noseq.gfa
-   Hifiasm_output.bp.hap2.p_ctg.gfa
-   Hifiasm_output.bp.hap2.p_ctg.lowQ.bed
-   Hifiasm_output.bp.hap2.p_ctg.noseq.gfa
-   `Hifiasm_output.bp.p_ctg.fasta`
-   Hifiasm_output.bp.p_ctg.gfa
-   Hifiasm_output.bp.p_ctg.lowQ.bed
-   Hifiasm_output.bp.p_ctg.noseq.gfa
-   Hifiasm_output.bp.p_ctg.stats.txt
-   Hifiasm_output.bp.p_utg.gfa
-   Hifiasm_output.bp.p_utg.lowQ.bed
-   Hifiasm_output.bp.p_utg.noseq.gfa
-   Hifiasm_output.bp.r_utg.gfa
-   Hifiasm_output.bp.r_utg.lowQ.bed
-   Hifiasm_output.bp.r_utg.noseq.gfa
-   Hifiasm_output.ec.bin
-   Hifiasm_output.ovlp.reverse.bin
-   Hifiasm_output.ovlp.source.bin
-   Hifiasm_output_Hi-C_10840.err
-   Hifiasm_output_Hi-C_10840.out
-   subset_SRR29286022.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq


***Create a BBmap nano script named: BBmap.script.sh***

```
#!/bin/bash
#SBATCH --job-name=BBmap
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=BBmap_%j.out
#SBATCH --error=BBmap_%j.err



#Load BBMap and Access the assembly statistics

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output.bp.p_ctg.fasta > Hifiasm_output.bp.p_ctg.stats.txt

```

***Submit the batch job***

```
sbatch BBmap.script.sh

```

***List out the files in 01_Hifiasm of Analysis directory***

```
ls -l
```
-   BBmap.script.sh 
-   BBmap_10874.err
-   BBmap_10874.out
-   Cherokeerose_without_Hi-C.script.sh
-   Hifiasm_output.bp.hap1.p_ctg.gfa
-   Hifiasm_output.bp.hap1.p_ctg.lowQ.bed
-   Hifiasm_output.bp.hap1.p_ctg.noseq.gfa
-   Hifiasm_output.bp.hap2.p_ctg.gfa
-   Hifiasm_output.bp.hap2.p_ctg.lowQ.bed
-   Hifiasm_output.bp.hap2.p_ctg.noseq.gfa
-   `Hifiasm_output.bp.p_ctg.fasta`
-   Hifiasm_output.bp.p_ctg.gfa
-   Hifiasm_output.bp.p_ctg.lowQ.bed
-   Hifiasm_output.bp.p_ctg.noseq.gfa
-   `Hifiasm_output.bp.p_ctg.stats.txt`
-   Hifiasm_output.bp.p_utg.gfa
-   Hifiasm_output.bp.p_utg.lowQ.bed
-   Hifiasm_output.bp.p_utg.noseq.gfa
-   Hifiasm_output.bp.r_utg.gfa
-   Hifiasm_output.bp.r_utg.lowQ.bed
-   Hifiasm_output.bp.r_utg.noseq.gfa
-   Hifiasm_output.ec.bin
-   Hifiasm_output.ovlp.reverse.bin
-   Hifiasm_output.ovlp.source.bin
-   Hifiasm_output_Hi-C_10840.err
-   Hifiasm_output_Hi-C_10840.out
-   subset_SRR29286022.fastq 

***Look into this file: Hifiasm_output.bp.p_ctg.stats.txt***

```
less Hifiasm_output.bp.p_ctg.stats.txt
```

<img width="712" height="494" alt="Screenshot 2026-03-05 at 10 10 50 AM" src="https://github.com/user-attachments/assets/f89b528b-eb63-4d4a-b331-b2d051ebd0de" />



**Homework**
***Repeat the above steps with Hi-C files being used in for Hifiasm assembly***

***Login to GACRC teaching cluster***

```
ssh sp36431@teach.gacrc.uga.edu
```

***Go to scratch directory***

```
cd /scratch/sp36431
```
```

***Change into this directory named:Rose_genome_assembly ***

```
cd Rose_genome_assembly
ls -l
```

***Change into Analysis directory***

```
cd Analysis
```

***Make a directory inside Analysis named: 02_Hifiasm***

```
mkdir 02_Hifiasm
```

***Go back into your Results directory inside Rose_genome_assembly,and make a directory inside Results named: 02_Hifiasm_Results***

```
cd ..
cd Results/
mkdir 02_Hifiasm_Results
ls -l
```
```

***Go to Analysis directory inside Rose_genome_assembly and change into 02_Hifiasm directory of analysis directory***

```
cd ..
cd Analysis
cd 02_Hifiasm

```
***Soft link the dataset into 02_Hifiasm directory***

```
ln -s /scratch/sp36431/Rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq .
ln -s /scratch/sp36431/Rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_1.fastq .
ln -s /scratch/sp36431/Rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_2.fastq .

ls -l
```

***Create a nano script named: Cherokeerose_Hi-C.script.sh***


```
nano Cherokeerose_Hi-C.script.sh
```

***Write code for running batch job and run hifiasm with Hi-C data***

```
#!/bin/bash
#SBATCH --job-name=Hifiasm_output_with_Hi-C
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=16
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Hifiasm_output_with_Hi-C.%j.out
#SBATCH --error=Hifiasm_output_with_Hi-C.%j.err


#Load Hifiasm module and run the command

ml hifiasm/0.25.0
hifiasm -o Hifiasm_output_with_Hi-C -t 16  --hg-size 50m --h1 subset_SRR29288224_1.fastq --h2 subset_SRR29288224_2.fastq subset_SRR29286022.fastq

```

***Control+X to save the file***

***Submit the batch job***

```
sbatch Cherokeerose_Hi-C.script.sh 

```

***List out the files in 02_Hifiasm of Analysis directory***

```
ls -l
```
-   Cherokeerose_Hi-C.script.sh
-   Hifiasm_output_with_Hi-C.11645.err
-   Hifiasm_output_with_Hi-C.11645.out
-   Hifiasm_output_with_Hi-C.ec.bin
-   Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.gfa
-   Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.gfa
-   Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.lk.bin
-   Hifiasm_output_with_Hi-C.hic.p_ctg.gfa
-   Hifiasm_output_with_Hi-C.hic.p_ctg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.p_ctg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.p_utg.gfa
-   Hifiasm_output_with_Hi-C.hic.p_utg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.p_utg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.r_utg.gfa
-   Hifiasm_output_with_Hi-C.hic.r_utg.lowQ.bed 
-   Hifiasm_output_with_Hi-C.hic.r_utg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.tlb.bin
-   Hifiasm_output_with_Hi-C.ovlp.reverse.bin
-   Hifiasm_output_with_Hi-C.ovlp.source.bin
-   subset_SRR29286022.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq
-   subset_SRR29288224_1.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_1.fastq
-   subset_SRR29288224_2.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_2.fastq


***Convert the .gfa file to a FASTA file***

```
awk '/^S/{print ">"$2;print $3}' Hifiasm_output.bp.p_ctg.gfa > Hifiasm_output.bp.p_ctg.fasta

ls -l

```

-   Cherokeerose_Hi-C.script.sh
-   Hifiasm_output_with_Hi-C.11645.err
-   Hifiasm_output_with_Hi-C.11645.out
-   Hifiasm_output_with_Hi-C.ec.bin
-   Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.gfa
-   Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.gfa
-   Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.lk.bin
-   `Hifiasm_output_with_Hi-C.hic.p_ctg.fasta`
-   Hifiasm_output_with_Hi-C.hic.p_ctg.gfa
-   Hifiasm_output_with_Hi-C.hic.p_ctg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.p_ctg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.p_utg.gfa
-   Hifiasm_output_with_Hi-C.hic.p_utg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.p_utg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.r_utg.gfa
-   Hifiasm_output_with_Hi-C.hic.r_utg.lowQ.bed 
-   Hifiasm_output_with_Hi-C.hic.r_utg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.tlb.bin
-   Hifiasm_output_with_Hi-C.ovlp.reverse.bin
-   Hifiasm_output_with_Hi-C.ovlp.source.bin
-   subset_SRR29286022.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq
-   subset_SRR29288224_1.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_1.fastq
-   subset_SRR29288224_2.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_2.fastq

***Create a BBmap nano script named: BBmapHiC.script.sh***

```
#!/bin/bash
#SBATCH --job-name=BBmapHiC
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=BBmapHiC_%j.out
#SBATCH --error=BBmapHiC_%j.err


#Load BBMap and Access the assembly statistics

ml BBMap/39.19-GCC-13.3.0
stats.sh Hifiasm_output_with_Hi-C.hic.p_ctg.fasta > Hifiasm_output_with_Hi-C.hic.p_ctg.stats.txt

```

***Submit the batch job***

```
sbatch BBmapHiC.script.sh

```

***List out the files in 02_Hifiasm of Analysis directory***

```
ls -l
```
-   BBmapHiC.script.sh
-   BBmapHiC_11649.err
-   BBmapHiC_11649.out
-   Cherokeerose_Hi-C.script.sh
-   Hifiasm_output_with_Hi-C.11645.err
-   Hifiasm_output_with_Hi-C.11645.out
-   Hifiasm_output_with_Hi-C.ec.bin
-   Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.gfa
-   Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.hap1.p_ctg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.gfa
-   Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.hap2.p_ctg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.lk.bin
-   `Hifiasm_output_with_Hi-C.hic.p_ctg.fasta`
-   Hifiasm_output_with_Hi-C.hic.p_ctg.gfa
-   Hifiasm_output_with_Hi-C.hic.p_ctg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.p_ctg.noseq.gfa
-   `Hifiasm_output_with_Hi-C.hic.p_ctg.stats.txt`
-   Hifiasm_output_with_Hi-C.hic.p_utg.gfa
-   Hifiasm_output_with_Hi-C.hic.p_utg.lowQ.bed
-   Hifiasm_output_with_Hi-C.hic.p_utg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.r_utg.gfa
-   Hifiasm_output_with_Hi-C.hic.r_utg.lowQ.bed 
-   Hifiasm_output_with_Hi-C.hic.r_utg.noseq.gfa
-   Hifiasm_output_with_Hi-C.hic.tlb.bin
-   Hifiasm_output_with_Hi-C.ovlp.reverse.bin
-   Hifiasm_output_with_Hi-C.ovlp.source.bin
-   subset_SRR29286022.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Pacbio_Hifi_Data/subset_SRR29286022.fastq
-   subset_SRR29288224_1.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_1.fastq
-   subset_SRR29288224_2.fastq -> /scratch/sp36431/Rose_genome_assembly/Raw_Data/Hi-C_Data/subset_SRR29288224_2.fastq

***Look into this file: Hifiasm_output_with_Hi-C.hic.p_ctg.stats.txt***

```
less Hifiasm_output_with_Hi-C.hic.p_ctg.stats.txt
```

<img width="1159" height="588" alt="Screenshot 2026-03-11 at 3 06 11 PM" src="https://github.com/user-attachments/assets/dd18c337-44ab-45c3-adf2-832f5d04a722" />


***Comparison the results of only PacBio Data vs including Hi-C data along with PacBio Data***

| Parameters                 |  PacBio data   only          | PacBio + Hi-C                 |
|----------------------------|------------------------------|-------------------------------|
| Main genome scaffold total | 36                           | 19                            |
| Main genome scaffold N50  | 49.088 Kbp                   | 63.808 Kbp                    |
| % main genome in Scaffolds >50 KB     | 49.78%       | 61.73% |
| Main genome scaffold sequence total | 1.935 Mb                           | 1.192 Mb                            |


In the classwork, we use only PacBio fastq file for Hifiasm assembly. Here, when we look into the **`Hifiasm_output_with_Hi-C.hic.p_ctg.stats.txt file`**:

-    The results showed that **`36 separate sequences with an N50 of 49.088 Kbp from the PacBio data, and  19 scaffolds with an N50 of 63.808 Kbp from the PacBio with Hi-C data`**
-    This means with Hi-C files, 36 fragmented generated sequences (contigs) of PacBio data (having unknown orientation of contigs on a chromosome) is converted into the 19 longer chain of sequences, by increasing the N50 from **`49.088 Kbp to 63.808 Kbp`**, providing approx. 30% more continuous sequences (less fragmented Hifiasm assembly)compared to PacBio data only
-    Looking into main genome scaffold sequence total, adding Hi-C data, the total sequence length decreased from  **`1.935 Mb to 1.192 Mb`**, indicating that Hi-C allowed the assembler to recognize and remove the duplicate datas (overlaps) and turn it into a cleaner sequences
-   By integrating the Hi-C data into the PacBio , this increased the percentage of main genome contained in scaffolds larger than 50 KB from **`49.78% to 61.73%`**, which confirms that the HI-c data effectively scaffolded the small and fragmented contigs into the m ore larger contigs (the more larger the contigs, the more easier to annotate and the more likely to contain entire genes and its regulatory elements)

