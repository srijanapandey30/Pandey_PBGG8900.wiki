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


```


```