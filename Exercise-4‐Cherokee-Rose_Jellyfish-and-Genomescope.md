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


***Create a nano script named: cherokeerosescript.sh***

```
nano cherokeerosescript.sh

````

***Inside the script, write the following code***

```

#Submitting the batch job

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
jellyfish count -C -m 19 -s 1000000000 *.fastq -o reads2.jf
jellyfish histo reads2.jf > reads2.histo

```

***Run the nano script in the terminal***

```
bash cherokeerosescript.sh

```

***Now, look into the Illumina_Data directory***

```
ls -l
```

-   SRR29286067.sra
-   SRR29286067_1.fastq
-   cherokeerosescript.sh
-   reads2.histo
-   reads2.jf


***Submit the batch job***

```
sbatch cherokeerosescript.sh

```

***Load the reads2.histo file into the genomescope***

```
http://genomescope.org/

```
[Cherokee Rose GenomeScope.pdf](https://github.com/user-attachments/files/25618328/Cherokee.Rose.GenomeScope.pdf)








