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

-  sp36431@teach-sub1 ~$ pwd
-     /home/sp36431
-  cd /scratch/sp36431

***Create a directory in your folder named: Exercise_1***

-   sp36431@teach-sub1 ~$ mkdir Exercise_1
-   sp36431@teach-sub1 ~$ ls
-      Exercise_1

***Change into this directory and locating where you are using pwd command***

-   sp36431@teach-sub1 ~$ cd Exercise_1
-   sp36431@teach-sub1 Exercise_1$ pwd
-      /home/sp36431/Exercise_1

***Transfer the two Fasta files from Local to this Directory***

-   Open a new terminal 
-   I already have folder (with two fasta files and one Text_1.txt file) and  folder was named PBGG 8900 in the documents section 
-   Code
-        cd Documents
-        cd PBGG\ 8900/
-        ls
-             Fasta_1.txt.txt	Fasta_2.txt.txt	Text_1.txt
-        scp ./Fasta_1.txt.txt sp36431@txfer.gacrc.uga.edu:/home/sp36431/Exercise_1
-             Ask Password, and Duo Push
-             Fasta_1.txt.txt 
-        scp ./Fasta_2.txt.txt sp36431@txfer.gacrc.uga.edu:/home/sp36431/Exercise_1
-             Ask Password, and Duo Push
-             Fasta_2.txt.txt

***Create a nano script to count the number of fasta sequences in the files: script.sh​***

-   sp36431@teach-sub1 Exercise_1$ nano script.sh
-       grep "seq" Fasta_1.txt.txt | wc -l
-       grep "species" Fasta_2.txt.txt | wc -l

-   sp36431@teach-sub1 Exercise_1$ ls
-     Fasta_1.txt.txt  Fasta_2.txt.txt  script.sh

***Run the script: bash script.sh***

-  sp36431@teach-sub1 Exercise_1$ bash script.sh
-     11
-     4
