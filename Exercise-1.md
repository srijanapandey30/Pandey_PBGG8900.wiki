-  Login to GACRC

     % ssh sp36431@teach.gacrc.uga.edu 

-  sp36431@teach-sub1 ~$ pwd
-     /home/sp36431

-   sp36431@teach-sub1 ~$ mkdir Exercise_1

-   sp36431@teach-sub1 ~$ ls
-      Exercise_1

-   sp36431@teach-sub1 ~$ cd Exercise_1
-   sp36431@teach-sub1 Exercise_1$ pwd
-      /home/sp36431/Exercise_1

-   sp36431@teach-sub1 Exercise_1$ nano script.sh
-       grep "seq" Fasta_1.txt.txt | wc -l
-       grep "species" Fasta_2.txt.txt | wc -l

-   sp36431@teach-sub1 Exercise_1$ ls
-     Fasta_1.txt.txt  Fasta_2.txt.txt  script.sh
-  sp36431@teach-sub1 Exercise_1$ bash script.sh
-     11
-     4
