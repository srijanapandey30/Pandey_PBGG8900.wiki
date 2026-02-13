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
-  To make a database for zebrafish.1.protein.faa
-  To copy the mgProteome.fasta" peptide sequence
-  To run BLAST for comparing the  "mgProteome.fasta" peptide sequences to the given Zebrafish database

```
module avail blast

module load BLAST+/2.16.0-gompi-2024a

curl -o zebrafish.1.protein.faa.gz -L https://osf.io/68mgf/download

gunzip zebrafish.1.protein.faa.gz

makeblastdb -in zebrafish.1.protein.faa -dbtype prot -out zebraprotein_database

cp /work/pbgg8900/instructor_data/mgProteome.fasta .

blastp -query mgProteome.fasta -db zebraprotein_database -out zebrafishblast_result.txt -outfmt 6

```

***Run the above script in terminal***

```
bash zebrafishscript.sh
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

***To look over the result file of BLAST***

```
less zebrafishblast_result.txt
```

***Create a text file using nano named:zebrafishscript.sh***

```
nano zebrafishdiamondscript.sh
```

***Inside the nano, write the following code***
-   To search for available module of DIAMOND
-   To load the DIAMOND module
-   To make DIAMOND database 
-   To run DIAMOND 

```
module avail diamond

module load  DIAMOND/2.1.15-GCC-13.3.0

diamond makedb --in zebrafish.1.protein.faa -d zebrafishdiamond_database

diamond blastp -q mgProteome.fasta -d zebrafishdiamond_database -o zebrafishdiamond_result.txt -f 6

```

***Run the above script in terminal***

```
bash zebrafishdiamondscript.sh

```
***Use the following code***

```
ls -l
```
-  mgProteome.fasta
-  zebrafish.1.protein.faa
-  zebrafishdiamond_database.dmnd
-  zebrafishdiamond_result.txt
-  zebrafishdiamondscript.sh (for DIAMOND)
-  zebrafishscript.sh. (for BLAST)
-  zebrafishblast_result.txt
-  zebraprotein_database.pdb
-  zebraprotein_database.phr
-  zebraprotein_database.pin
-  zebraprotein_database.pjs
-  zebraprotein_database.pot
-  zebraprotein_database.psq
-  zebraprotein_database.ptf
-  zebraprotein_database.pto 


***To look over the result file of DIAMOND***

```
less zebrafishdiamond_result.txt
```


***Discuss the results***

I got the zebrafishblast_result.txt and zebrafishdiamond_result.txt, respectively, as the result files by running BLAST and DIAMOND. The file for BLAST was larger in size, suggesting more data in it as compared to DIAMOND result file. The results were in tabular form in both files, where each column caption provides similar information about queryID, subject ID, identity percentage, alignment length, E-value, and others. 
If we look at the first subject `lcl|MG_002` of the BLAST file, this query matched `NP_997830.1`, and the percentage of identical matches is 49.153% over an alignment length of 59. In comparison, we can see the number of sequences identified was **85 in BLAST and 8 in DIAMOND**. This shows BLAST is more sensitive in sequence detection. However, the E-value for this sample in BLAST ranges from 9.9 to 10^-9, while for DIAMOND from 10^-4 to 10^-10, which shows DIAMOND is more accurate in sequence detection than BLAST. 




 






