**BLAST AND DIAMOND**

***Introduction to BLAST***

***Login to GACRC***

```
ssh sp36431@teach.gacrc.uga.edu
```

***Go to scratch directory***

```
cd /scratch/sp36431
```

***Create a directory***

```
mkdir Commandline_Lab2
```

***Change to this directory***

```
cd Commandline_Lab2
```

***Create a text file using nano named:zebrafishscript.sh***

```
nano zebrafishscript.sh
```

***Inside the nano, write the following code***

-  To load the BLAST module
-  To download the Zebrafish protein sequences
-  To unzip Zebrafish protein sequences
-  To make a database for  blast
-  To copy the mgProteome.fasta" peptide sequence
-  To run BLAST

```
module load BLAST+/2.16.0-gompi-2024a

curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download

gunzip zebrafish.1.protein.faa.gz

makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebraprotein_database

cp /work/pbgg8900/instructor_data/mgProteome.fasta .

blastp -query mgProteome.fasta -db zebraprotein_database -out zebrafishblast_result.txt -outfmt 6

```




