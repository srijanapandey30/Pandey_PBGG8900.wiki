**Run Genomescope on Illumina data of Cherokee Rose**

***Login to GACRC***

```
ssh sp36431@teach.gacrc.uga.edu

```

***Go to scratch directory***

```
cd /scratch/sp36431
```

***Create a directory named: cherokeerose***

```
mkdir cherokeerose

```

***Change into this directory***

```
cd cherokeerose

```

***Copy the files (sra and fastq) of Illumina data into the above directory***

```
cp -r /work/pbgg8900/instructor_data/Genome_Assembly_Data/Illumina_Data .

```
***Check whether the files are successfully copied or not***

```
ls -l

```
-   Illumina_Data

***Change into Illumina_Data, and list out the files into it***

```
cd Illumina_Data
ls -l
```

-   SRR29286067.sra
-   SRR29286067_1.fastq
-   SRR29286067_2.fastq


***Create a nano script named: cherokeerose_illumina.script.sh***

```
nano cherokeerose_illumina.script.sh

````

***Inside the script, write the following code***

```
#!/bin/bash
#SBATCH --job-name=jellyfish_SRR
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=jellyfishrose_%j.out
#SBATCH --error=jellyfishrose_%j.err

#See available Load the Jellyfish module 
ml Jellyfish/2.3.1-GCC-13.3.0

#Run the jellyfish command
jellyfish count -C -m 21 -s 1000000000 *.fastq -o reads2.jf
jellyfish histo reads2.jf > reads2.histo

```

***Submit the batch job in the terminal***

```
sbatch cherokeerose_illumina.script.sh

```
-   It took around 4 hrs to run this batch job

***Now, look into the Illumina_Data directory, and see the path of histo file***

```
ls -l
pwd
```

-   SRR29286067.sra
-   SRR29286067_1.fastq
-   SRR29286067_2.fastq
-   cherokeerose_illumina.script.sh
-   jellyfishrose_10984.err
-   jellyfishrose_10984.out
-   reads2.histo
-   reads2.jf


-   /scratch/sp36431/cherokeerose/Illumina_Data


***Now, open a new terminal, go into your PBGG 8900 folder, and transfer reads2.histo file into your folder***


```
 cd Desktop/PBGG\ 8900/
 scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/cherokeerose/Illumina_Data/reads2.histo .

```
***Load the reads2.histo file into the genomescope***

```
http://genomescope.org/

```

[Srijana_Cherokee_Rose_GenomeScope.pdf](https://github.com/user-attachments/files/25769854/Srijana_Cherokee_Rose_GenomeScope.pdf)







