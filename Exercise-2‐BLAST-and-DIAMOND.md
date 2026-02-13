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
***nano zebrafishscript.sh***
```

***Inside the nano, write the following code***

```
#To load the BLAST module
module load BLAST+/2.16.0-gompi-2024a

#To download the Zebrafish protein sequences
curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download

#To unzip Zebrafish protein sequences
gunzip zebrafish.1.protein.faa.gz

#To make database for  blast
makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebraprotein_database

#To copy the mgProteome.fasta" peptide sequence
cp /work/pbgg8900/instructor_data/mgProteome.fasta .

#To run BLAST
blastp -query mgProteome.fasta -db zebraprotein_database -out zebrafishblast_result.txt -outfmt 6

```




