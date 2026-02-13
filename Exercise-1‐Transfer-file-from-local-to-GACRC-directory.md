**Questions**

-  Download the Fasta files using the link:​
-     https://drive.google.com/file/d/1hdKcsY2FPshxs19mMpvNB6BSuM-LtNco/view?usp=sharing​
-     https://drive.google.com/file/d/1aABeXUPSyqpw91kQuxXIsaFwD0-n9eOe/view?usp=sharing​
-  Log on to the GACRC.​
-  Create a directory in your folder named: Exercise_1​
-  Change into this directory.​
-  Transfer the two Fasta files from Local to this Directory.​
-  Create a nano script to count the number of fasta sequences in the files: script.sh​
-  Run the script: bash script.sh

**Answers**

***Login to GACRC***

```
ssh sp36431@teach.gacrc.uga.edu 
```
***Change into scratch directory***
``` 
cd /scratch/sp36431
``` 

***Create a directory in your folder named: Exercise_1*** 

```
mkdir Exercise_1
``` 

***Change into this directory and locating where you are using pwd command***

```
 cd Exercise_1
 pwd
```


***Transfer the two Fasta files from Local to this Directory***

-   Open a new terminal 
-   I already have folder named PBGG 8900 (with two dowmloaded fasta files)in the documents section    
-   Code
```
cd Documents
cd PBGG\ 8900/
ls
scp Fasta_1.txt.txt sp36431@txfer.gacrc.uga.edu:/scratch/sp36431/Exercise_1
scp Fasta_2.txt.txt sp36431@txfer.gacrc.uga.edu:/scratch/sp36431/Exercise_1
```

***Create a nano script to count the number of fasta sequences in the files: script.sh​***
```
nano script.sh
```

-   Inside the nano script.sh, I wrote the following code and save (using Ctrl + X)
```
grep "seq" Fasta_1.txt.txt | wc -l
grep "species" Fasta_2.txt.txt | wc -l
```

- Now, in the terminal, list out the file
```
ls
```
 
***Run the script: bash script.sh***

```
bash script.sh
```
-   Results

```
11
4
```


