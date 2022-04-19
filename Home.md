# Welcome to the Genome_Analysis_Project_2022 wiki!

## Background:

## Goal:
To recreate some of the experimental results done in Christel S, Herold M, Bellenberg S, El Hajjami M, Buetti-Dinh A, Pivkin IV, Sand W, Wilmes P, Poetsch A, Dopson M. 2018. Multi- omics reveals the lifestyle of the acidophilic, mineral-oxidizing model species _Leptospirillum ferriphilum_T. Appl Environ Microbiol 84:e02091-17. https://doi.org/10.1128/AEM.02091-17. This includes:
1. Assembling the genome of _L.ferriphilum_ using PacBio long-read sequencing.
2. Characterizing the expression behaviors in continuous culture and batch bioleaching
3. Assessing synteny between the assembled genome and other related genomes.

## Why It Matters

Chacterizing the metabolic systems by using a fully functionally annotated genome can inform future industrial applications related to using _L. ferriphilum_ in bioleaching.

## Timeline

| Completion Date | Task |
| ------------- | ------------- |
| April 4th  | Compulsory Computer Lab |
| April 19th  | Genome Assembly and Genome Annotated completed  |
| April 27th  | Comparative Genomics completed|
| May 11th  | Finish RNA Mapping and try to finish part of differential analysis |
| May 13th | Compulsory computer Lab |
| May 16th  | Have all lab parts completed, ask any relevant questions to the lab assistants  |
| May 18th | Powerpoint of Presentation completed  |
| May 24th  | Oral Presentation |


## Project Workflow
The following figure shows the suggested workflow for the analysis done in the project. 
Blue represents the software used.
Orange shows the amount of time it takes to run the program.

![](https://github.com/sverige16/Genome_Analysis_Project_2022/blob/main/project_planning/Workflow%20Chart.drawio.png)

### Time Bottlenecks
From the figure, it is clear that certain steps take a long time to process. For example, genome assembly and differential expression analysis take 8+ hours. This means that it is important to schedule running these programs during periods when where I have time to wait for the results. For example, sending it in before I go to bed, and checking the results when I wake up, make some edits if necessary and sending it in again as quickly as possible to try to minimize turnaround time. It is also important to plan to test code when we have first priority to the cores 

It also means I need to plan my time to work on project parts in parallel. For example, while waiting on the results of the genome analysis assembly, I can simultaneously work on RNA trimming. The table below shows some of the tasks that will be done simultaneously as I work on the project.

| First Task | Second Task |
| ------------- | ------------- |
| Genome Assembly | RNA Trimming |
| Structural Genome Annotation | Mapping/Aligning RNA onto Assembled Genome |
| Mapping and Aligning RNA  | Synteny comparison|
| Structural and functional annotation  | Differential Gene expression |

## Data Management
The following list is approximately how I will organize my working directory:
1. Output of data
  * FastQC Pre - Trimmed
>  html file that may be viewed of the RNA reads we sent in
  * FastQC Post - Trimmed
>  html file that may be viewed of the RNA reads we sent in
  * Genome Assembly 
> canu.contigs.fasta
> canu.unassembled.fasta are the reads that could not be assembled.
> canu.correctedReads.fasta.gz are the corrected Pacbio reads that were used in the assembly.
> canu.contigs.gfa 
  * Structural Annotation
  * Synteny Comparison
  * Mapping and Aligning RNA
  * Differential Expression
2. Code: This is where all of the batch scripts running the different jobs will be located as I run the various methods. The name of the script will have the following form: what it does, followed by the software it uses.
  * Visualizing_Raw_Reads_FASTQC
  * Visualizing_Trimmed_Reads_FASTQC
  * Trimming_Trimmomatic
  * Genome_Assembly_Canu
  * Structural_Annotation
  * Synteny Comparison
  * Mapping and Aligning RNA
  * Differential Expression
3. Original Data (This is where the resulting data files of the various inputs will be located). It will not be copied to and from GitHub, since the files are so large)
  * RNA Expression Data
> Metadata  
> Raw Data  
> Trimmed data (will not be used. We are using Trimmomatic to convert untrimmed reads to trimmed reads)
  * Genomic Data
> Metadata  
> PacBio Long Reads  
