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

I got the zebrafishblast_result.txt and zebrafishdiamond_result.txt, respectively, as the result files by running BLAST and DIAMOND. The file for BLAST was a larger size, suggesting more data in it as compared to that of DIAMOND. The results were in tabular form in both files, where each column caption provides similar information about queryID, subject ID, identity percentage, alignment length, E-value, and others. 
If we look at the first subject **lcl|MG_002**, this query matched NP_997830.1, and the percentage of identical matches is 49.153% over an alignment length of 59. In comparison, we can see the number of sequences identified was **85 in BLAST and 8 in DIAMOND**. This shows BLAST is more sensitive in sequence detection. However, the E-value for this sample in blast ranges from 9.9 to 10^-9, while for diamond from 10^-4 to 10^-10, which shows diamond is more accurate in sequence detection than in blast. 




 

From the results between blast and diamond, the result file for the blast was of high size suggesting more data in it. The format where blast and diamond gives results is in the tabular form where the each column heads are similar providing information about the Subject, Query, % identity, E-value including others. 





