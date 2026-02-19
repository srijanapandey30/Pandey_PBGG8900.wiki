
***Login to GACRC teaching cluster***

```
ssh sp36431@teach.gacrc.uga.edu
```

***Go to scratch directory***

```
cd /scratch/sp36431
```

***Change to your directory***

```
cd Commandline_Lab1
```

***List the files***

```
ls -l
```

***See which module is available for SRA-Toolkit and FastQC***

```
module avail SRA-Toolkit
module avail FastQC
```

***Create a nano script and write the following code***

```
nano fastqc2.script.sh

```

***Write the following codes in nano script***

`Load SRA-Toolkit module`

```
module load SRA-Toolkit/3.2.0-gompi-2024a
```

`Download the accession from NCBI using the prefetch command`

```
prefetch SRR7774156

```

`Split the output into two files`

```
fasterq-dump --split-files SRR7774156.sra

```

`Load FastQC module`

```
module load FastQC/0.12.1-Java-11

```

`Make directory named results`

```
mkdir -p results
```

`Run FastQC`

```
fastqc –o results SRR7774156_1.fastq
fastqc –o results SRR7774156_2.fastq

```

***Run the bash***

```
bash fastqc2.script.sh

```

***Open new terminal and fetch the  SRR7774156_1_fastqc.html and SRR7774156_2_fastqc.html file to our local directory***

```
cd Desktop
scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/Commandline_Lab1/SRR7774156/SRR7774156_1_fastqc.html .
scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/Commandline_Lab1/SRR7774156/SRR7774156_2_fastqc.html .

```

[SRR7774156_1_fastqc.html](https://github.com/user-attachments/files/25404692/SRR7774156_1_fastqc.html)


[SRR7774156_2_fastqc.html](https://github.com/user-attachments/files/25404090/SRR7774156_2_fastqc.html)


***TO run MULTIQC***

```
module spider MultiQC
module load MultiQC/1.28-foss-2024a
multiqc . -o results SRR7774156_1.fastq
ls -l
pwd
```
```
module spider MultiQC
module load MultiQC/1.28-foss-2024a
multiqc . -o results SRR7774156_2.fastq
ls -l
pwd
```

***Open new terminal and fetch the multiqc_report.html file to our local directory***

```
cd Desktop
scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/Commandline_Lab1/SRR7774156/multiqc_report.html .

```


[multiqc_report.html](https://github.com/user-attachments/files/25404538/multiqc_report.html)



