# Classwork

***Login to GACRC teaching cluster***

```
ssh sp36431@teach.gacrc.uga.edu
```

***Go to scratch directory***

```
cd /scratch/sp36431
```

***Change into the directory named: Rose_genome_assembly***

```
cd Rose_genome_assembly
ls -l
```

***Change into Analysis directory***

```
cd Analysis
```
***Create a 3D_DNA directory, and change to it***

```
mkdir 3D_DNA
cd 3D_DNA
```
***Link the fasta and Juicer output***

```
ln -s /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Primary/aligned/merged_nodups.txt .
ln -s /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Primary/references/Hifiasm_output.bp.p_ctg.fasta .
```

***Create a nano script named: 3D_DNA.sh***

```
#!/bin/bash

#SBATCH --job-name=juicer_3D_DNA
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=juicer_3D_DNA_%j.out
#SBATCH --error=juicer_3D_DNA_%j.err


#Run 3D-DNA

ml 3D-DNA/201008-foss-2023a-Python-2.7.18

run-asm-pipeline.sh Hifiasm_output.bp.p_ctg.fasta merged_nodups.txt

```

***Download Final .hic and .assembly files for Juicebox***

<img width="623" height="635" alt="Screenshot 2026-03-25 at 3 36 34 PM" src="https://github.com/user-attachments/assets/e50a630c-9157-44ea-a95a-77f2609ac838" />


***Run 3D-DNA again for updated assemblies by creating new nano script and change your fasta file by new fasta, run 3D-DNA again for updated assemblies.
***

```
nano 3D_DNAupdated.sh
```

```
#!/bin/bash

#SBATCH --job-name=juicer_3D_DNA_updated
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=juicer_3D_DNA_updated_%j.out
#SBATCH --error=juicer_3D_DNA_updated_%j.err


#Run 3D-DNA

ml 3D-DNA/201008-foss-2023a-Python-2.7.18

run-asm-pipeline.sh Hifiasm_output.bp.p_ctg.final.fasta merged_nodups.txt

```

***Accessing Completeness BUSCO***

****Make a directory under Analysis named Busco****

```
mkdir Busco
cd Busco
```

****Copy fasta file here****

```
cp /scratch/sp36431/Rose_genome_assembly/Analysis/03_Juicer/Primary/references/Hifiasm_output.bp.p_ctg.fasta .
```

****Create a nano script named: Busco.sh, and write the following command****

```
nano Busco.sh
```

```
#!/bin/bash

#SBATCH --job-name=juicer_Busco
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --cpus-per-task=16
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=juicer_Busco_%j.out
#SBATCH --error=juicer_Busco_%j.err


#Run BUSCO

ml BUSCO/5.8.3-foss-2023a

busco -i Hifiasm_output.bp.p_ctg.fasta -m genome -l embryophyta -c 5 -o busco_results

```

****Submit the job****

```
sbatch Busco.sh
```

****Go to BUSCO_RESULTS****

```
cd busco_results
less short_summary.specific.embryophyta_odb12.busco_results.txt
```

<img width="1106" height="545" alt="Screenshot 2026-03-25 at 4 55 37 PM" src="https://github.com/user-attachments/assets/ef159df6-e122-43ed-b31d-d1209d29ef24" />


***SyRi: Visualizing the genome***

****Make directory in Analysis folder and change to this directory****

```
mkdir Syri
cd Syri

```
*****Copy the path****
```
cp /work/pbgg8900/instructor_data/Genome_Assembly_Data/Syri/*.fa .

```

****Create .txt file named as genome.txt using nano****

```
nano genome.txt
```
****"Genome.txt" file format****
```
hap1_subset_9.fa        Hap1_Chr09
hap2_subset_9.fa        Hap2_Chr09
```
****Create a nano script named: genome.sh, and run the following command****
```
nano genome.sh
```
```
#!/bin/bash

#SBATCH --job-name=Syri
#SBATCH --partition=batch
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=sp36431@uga.edu
#SBATCH --ntasks=1
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=Syri_%j.out
#SBATCH --error=Syri_%j.err


#Run command

ml purge
ml minimap2/2.29-GCCcore-13.3.0
ml SAMtools/1.21-GCC-13.3.0
minimap2 --eqx -ax asm5 hap1_subset_9.fa hap2_subset_9.fa > hap1-vs-hap2.sam
samtools view -b -@ 1 hap1-vs-hap2.sam > Dogwood_hap1-vs-hap2_Chr9.bam
rm hap1-vs-hap2.sam
ml purge
ml SyRI/1.7.1-foss-2023a
syri -c Dogwood_hap1-vs-hap2_Chr9.bam -r hap1_subset_9.fa -q hap2_subset_9.fa -F B --cigar --nc 3
ml purge
ml plotsr/1.1.0
plotsr --sr syri.out --genomes genome.txt -o ChBrave_chr9-vs-K2_chr9.png -H 8 -W 10 -d 300

```
****Submit the job****
```
sbatch genome.sh
```
***Download.png file by opening a new terminal***

```
cd Desktop/PBGG\ 8900/
scp sp36431@teach.gacrc.uga.edu:/scratch/sp36431/Rose_genome_assembly/Analysis/Syri/ChBrave_chr9-vs-K2_chr9.png .

```
<img width="957" height="786" alt="Screenshot 2026-03-25 at 5 07 15 PM" src="https://github.com/user-attachments/assets/203e6187-3302-4932-9a08-25a29227a8d4" />



