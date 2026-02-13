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
module avail blast

module load BLAST+/2.16.0-gompi-2024a

curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download

gunzip zebrafish.1.protein.faa.gz

makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebraprotein_database

cp /work/pbgg8900/instructor_data/mgProteome.fasta .

blastp -query mgProteome.fasta -db zebraprotein_database -out zebrafishblast_result.txt -outfmt 6

```

***Run BLAST for comparing the  "mgProteome.fasta" peptide sequences to the given Zebrafish database***

```
blast zebrafishscript.sh
```

***Use the following code***

```
ls -l
```
-  mgProteome.fasta
-  zebrafish.1.protein.faa
-  zebrafishscript.sh
-  zebrafishblast_result.txt
-  zebraprotein_database.pdb
-  zebraprotein_database.phr
-  zebraprotein_database.pin
-  zebraprotein_database.pjs
-  zebraprotein_database.pot
-  zebraprotein_database.psq
-  zebraprotein_database.ptf
-  zebraprotein_database.pto


***Run the commands in DIAMOND***

-   To make DIAMOND database 
-   To run DIAMOND 

```
module load  DIAMOND/2.1.15-GCC-13.3.0
diamond makedb --in zebrafish.1.protein.faa -d zebrafishdiamond_database
diamond blastp -q mgProteome.fasta -d zebrafishdiamond_database -o zebrafishdiamond_result.txt -f 6
```


***Discuss the results***









