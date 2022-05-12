# Welcome to the Genome_Analysis_Project_2022 wiki!

## Background:

 The _Leptospirillum_ genus is composed of bacterial species that are chemolithotrophic, acidophilic and Gram-negative. To handle these harsh environments in which they have evolved to live in, these species have developed several metabolic mechanisms, such as proton pumps. Knowledge about the genomic architecture that characterized this genus and how species within this genus obtained energy or fixated nitrogens lagged behind that of other acidophiles.

 _Leptospirillum_ _ferriphilum_ is a species that is found sulfide mineral-containing environments. It can oxidize ferrous ions (Fe 2+) to ferric ion (Fe 3+), which makes it an organism of interest for biomining, in which microorganisms are used to extract metals from waste by generating soluble compounds. Currently, _L.ferriphilum_ is used to recover gold and copper. However, difficulties with cell attachment and biofilm creation have led to slow bioleaching rates.

  In order to improve _L.ferriphilum_ in industrial contexts, a better understanding of the genes responsible for bacterial processes was needed. Christel S. _et.al_ used metagenome-assembled genomes to not only create a complete, closed genome for _L.ferriphilum_, but also characterized many its most important metabolic functions, including the genes important for the biomining of chalcopyrite, a copper iron mineral.*

* All information taken from 
Christel S, Herold M, Bellenberg S, El Hajjami M, Buetti-Dinh A, Pivkin IV, Sand W, Wilmes P, Poetsch A, Dopson M. 2018. Multi- omics reveals the lifestyle of the acidophilic, mineral-oxidizing model species _Leptospirillum ferriphilum_T. Appl Environ Microbiol 84:e02091-17. https://doi.org/10.1128/AEM.02091-17.

## Goal:
The goal of this project is to recreate some of the experimental results done in Christel S, Herold M, Bellenberg S, El Hajjami M, Buetti-Dinh A, Pivkin IV, Sand W, Wilmes P, Poetsch A, Dopson M. 2018. Multi- omics reveals the lifestyle of the acidophilic, mineral-oxidizing model species _Leptospirillum ferriphilum_T. Appl Environ Microbiol 84:e02091-17. https://doi.org/10.1128/AEM.02091-17. This includes:
1. Assembling the genome of _L.ferriphilum_ using PacBio long-read sequencing.
2. Characterizing the expression behaviors in continuous culture and batch bioleaching
3. Assessing synteny between the assembled genome and other related genomes.

## Why It Matters

1. Characterizing the metabolic systems by using a fully functionally annotated genome can inform future industrial applications related to using _L. ferriphilum_ in bioleaching. Underlying expression levels could lead to optimizations of the biomining process, making it more lucrative and efficient.
2. Completely annotating a bacterial genome in order to regulate its behavior is an important proof of concept for other bacteria that scientists would be interested in regulating for the betterment of society, such as antibiotic resistance mechanisms.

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

![](https://github.com/sverige16/Genome_Analysis_Project_2022/blob/main/project_planning/Updated_May4_Workflow_Chart.jpg)

### Time Bottlenecks
From the figure, it is clear that certain steps take a long time to process. For example, genome assembly and differential expression analysis take 8+ hours. This means that it is important to schedule running these programs during periods when where I have time to wait for the results. For example, sending it in before I go to bed, and checking the results when I wake up, make some edits if necessary and sending it in again as quickly as possible to try to minimize turnaround time. It is also important to plan to test code when we have first priority to the cores.

I need to plan my time to work on project parts in parallel. For example, while waiting on the results of the genome analysis assembly, I can simultaneously work on RNA trimming. The table below shows some of the tasks that will be done simultaneously as I work on the project.

| First Task | Second Task |
| ------------- | ------------- |
| Genome Assembly | RNA Trimming |
| Synteny | Mapping/Aligning RNA onto Assembled Genome |


## Data Management
The following list is approximately how I will organize my working directory:
1. Analysis (Output of the data): The files generated by the batch scripts will be placed in this folder. Each file will contain the unique slurm processing number. In the event that I reached the upper threshold of my RAM allowance, soft links were created so that previous scripts would remain functional. These files will not be sent to GitHub, remaining exclusively on the Uppmax server.
The following are examples of how folders that contain the results from my specific runs will be labeled.
  * BWA_123456
> Will contain 5 BAM file, one for each paired sequence reads that we had from the beginning  
  * PostFastQC_123456  
> Will have an html file and zip file for each read that has been trimmed by Trimmomatic the step before.
2. Code: This is where all of the batch scripts that I ran for the different jobs will be located. The name of the script will have the following form: WhatTheScriptDoes_TheSoftwareItUses. Below are examples of how some of these were named.
  * RNA_PostProcessing_FastQC
  * RNA_Preprocessing_FastQC
  * Synteny_Comparison_blastn 
3. Data: This is where all of the original data files from the experiment whose experiment we are replicating + external reference genome for synteny will be located. This folder will not be copied to and from GitHub, since the files are too big. 
  * RNA Expression Data
> Raw Data  
> Trimmed data (will not be used. We are using Trimmomatic to convert untrimmed reads to trimmed reads)
  * PacBio Long Reads  
