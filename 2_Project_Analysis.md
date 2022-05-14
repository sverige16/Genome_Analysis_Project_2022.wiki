# Trimmomatic
### -  How many reads have been discarded after trimming? 
<img width="1425" alt="Screen Shot 2022-05-12 at 8 45 44 PM" src="https://user-images.githubusercontent.com/83953136/168147060-e7703363-af75-4e38-9415-cb144148e544.png">
From the slurm file, we can see that the Trimmomatic software very rarely dropped an entire paired end read (Less than 0.5% of the time). However, some reads fared better than others. The sequencing reads in ERR2036632_1 much fewer reads that were both forward and reverse reads were not removed.

### -  How can this affect your future analyses and results? 
The purpose of trimming reads is to remove adapter sequences and base pairs where the quality is so low that it cannot be relied upon as a reliable base pair. How trimming effects downstream analyses and results is not entirely clear. However, in general trimming reduces the number of reads, which can in turn effect the quantification of reads counts during mapping for example. This could change what genes appear to be expressed more or less often in a given environment. Research shows that trimming does result in more mappable reads, which makes sense given that low quality bases that could affect mapping are removed.

https://www.basepairtech.com/blog/trimming-for-rna-seq-data/

### -  How is the quality of your data after trimming? 
We can see the several improvements in the data quality after trimming, as seen in the improvements of the pre-trimmed and post-trimmed FASTQC files. Two examples are the following
1. Adapter content
Below are two plots which show the cumulative fraction of reads where where the sequence library adapter sequence is identified at the indicated base position (for sample ERR2036629_1). 
Before trimming we can see an increase in this the fraction of adapter sequence in reads, which is probably due to the fact that this is RNA-seq data and the sequence reads through to the adapter at the 3’ end of the read. 
![C8E9218A-4028-4A88-84E1-EA214D7E3C00](https://user-images.githubusercontent.com/83953136/168154284-ea4919b2-c8fd-4c10-9525-cb98aff23b71.jpeg)
After trimming, we see that no adapter sequences can be found in our reads.
![9B79FA25-6744-4D7E-9BD1-E3B54F577617](https://user-images.githubusercontent.com/83953136/168154381-8609d989-ea81-46f7-a3a1-a4e299a9c533.jpeg)

2. Per base sequence quality
This metric is a box-and-whisker plot. Each box and whisker is a quality scoring statistic in which an average quality score is given for each position along all the reads in the file. The yellow box represents the inner-quartile range for 25th to 75th percentile, the upper and lower whiskers represent the 10th and 90th percentile scores while the blue line represents the mean score.
 

Before trimming, we can see that per base quality is quite low for the later positions in the sequences. These are positions in reads that are candidates for being trimmed.
![250F19C5-96E3-4736-9FAD-66A249FC2574](https://user-images.githubusercontent.com/83953136/168157032-2cd935c6-739b-4c74-b352-5d3140848903.jpeg)

After trimming, we can see that both the average base quality, 25th to 75th percentile and 10th and 90th percentiles are almost all above the quality score threshold of 20.

![9DA9CEDC-2AFC-41AF-90EB-4983B42FA0C1](https://user-images.githubusercontent.com/83953136/168157310-9cc777be-ffab-4468-bb32-327ead905ad3.jpeg)


Source: https://rtsf.natsci.msu.edu/genomics/tech-notes/fastqc-tutorial-and-faq/
### -  What do the LEADING, TRAILING and SLIDINGWINDOW options do?
When we use trimmomatic, there are certain paramaeters that we can define that is supposed to help improve the quality of the trimmed reads.

ILLUMINACLIP:TruSeq3-PE.fa:2:30:10: A fasta file (TrueSeq3-PE.fa) is given with the sequence of adapters to be removed.
LEADING: Removes all bases with low quality (specified by number following LEADING) or N bases at the beginning of the sequence. 
TRAILING: Similar to sequence, except removing all low quality or N bases at the end of a read.
SLIDINGWINDOW: For the example SLIDINGWINDOW:4:15, a sliding window is used to scan a 4 base window. If the quality of the score is below a certain threshold (say 15), base is removed.  
http://www.usadellab.org/cms/?page=trimmomatic
# FastQC
To think about: 
###   -  What is the structure of a FASTQ file? 
 Generally has a uniform structure with four lines per sequence
*  Line 1: begins with '@' symbol, followed by sequence ID and perhaps a description
*  Line 2: actual sequencing letters
*  Line 3: begins with '+' symbol, may have sequence ID and description again
*  Line 4: Provides the quality score values from the sequence in line 2. 

https://en.wikipedia.org/wiki/FASTQ_format
###   -  How is the quality of the data stored in the FASTQ files? How are paired reads identified? 
Quality score values are represented by ASCII characters. A higher score means a higher quality base pair. The following string are all of the ASCII characters ordered from left to right in increasing quality:
  !"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~ 

Paired reads are identified by the fact that we have two FASTQ files with the same sequence ID number, but with two different endings in the file names. An example would be ERR2036629_1.fastq.gz and ERR2036629_2.fastq.gz. Therefore, two separate files will be assessed when running FastQC.

###   -  How is the quality of your data? 
In general, the quality of the raw reads is quite good. Quality becomes at the ends of the reads, which is standard for Illumina sequencing, but this quality decrease below our acceptable quality threshold of Q = 20 happens at lower rate of sequence. 
We can also use the number of reads completely dropped after trimming as a measurement of how bad the raw RNA-seq data was from the beginning. For all samples, the percentage of both reads being dropped was less than 0.5%, which is quite good.

https://support.illumina.com/bulletins/2016/04/fastq-files-explained.html

###   -  What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses? 
Achieving high sequence reads from RNA-seq data is challenging for several reasons. RNA degrades rapidly compared to DNA, which lowers the sequence quality and can result in less reads for RNA count quantification. It can also affect what biological conclusions we can draw about expression levels, especially if degradation is not uniform across all transcripts. There are also technical reasons that could generate the issues we observe in the data. The phenomenon of phasing in Illumina sequencing, when the blocker is not correctly removed after signal detection, is the reason why we see decreasing sequence quality over time. Since a new nucleotide cannot bind to this DNA fragment, the old nucleotide is detected one more time. The fluorescence signal will therefor not be as strong. The downstream effect will be that the fluorescence signal will differ from the synchronous signal of the other nucleotides for the sequencing. Several of these events simultaneously can result in a poor fluorescence signal, thus resulting in worse sequence quality at the later positions within the sequence.
Poor reads without trimming could affect how well the reads map onto our assembled genome, since the nucleotides at the end of the sequence have a higher probability of being wrong. Trimming reads also have an impact on subsequent analyses, as previously discussed.

https://www.ecseq.com/support/ngs/why-does-the-sequence-quality-decrease-over-the-read-in-illumina


# Canu: DNA assembly
### -  What information can you get from the plots and reports given by the assembler (if you get any)? 
From the report generated by Canu, we get some basic statistics about genome assembly output. We can assess certain characteristics of the genome assembly like how low coverage is from correction, if the k-mer distribution appears to be strange, the distribution of the length of trimmed reads, N50 etc.. Strange distributions would alert us to the fact that the assembly did not perform successfully.

For my data, I get for example coverage of 30.98 times coverage for my trimmed reads, with a relatively good normal distribution of trimmed read length.

![04E32B78-540E-4876-BC5B-CFAAE9180445](https://user-images.githubusercontent.com/83953136/168253959-d1dc5d82-a795-4716-aa8c-4fb24fc35103.jpeg)


### -  What intermediate steps generate informative output about the assembly? 
1. Correction: output is processed reads after specialized algorithms have attempted to fix incorrect bases stemming from the high error rates inherent in PacBio reads.
2. Trimming: output is reads that have been edited or reads that have not been removed because the base quality has been above a certain quality threshold.
3. Unitigging/Assembly: output is the assembled genome given the trimmed reads.

### -  How many contigs do you expect? How many do you obtain? 
In an ideal world, I would expect no contigs because the genome of focus in this project is a bacteria with a circular genome, meaning no chromosomes. Therefore, since there are are no gaps, it in theory should be one continuous contig.

My genome assembly has a total of 3 contigs.
![E36A14C7-13FA-4C91-9147-F579BA3DE2A7_4_5005_c](https://user-images.githubusercontent.com/83953136/168253365-1559340a-9052-4ebe-8165-1d6dd0e29e80.jpeg)


### -  What is the difference between a ‘contig’ and a ‘unitig’? 
Let us first define the two terms:
A contig consists of a set of reads, a layout that includes all the reads and leaves no gaps. In other words, it covers a contiguous interval, and is generally includes a multiple sequence alignment of the reads, and a consensus sequence. contigs consist of one or more unitigs. Note the consensus may contain (small) gaps spanned by reads even though the layout includes no (0X) gaps.
A unitig is a special kind of contig where all the data coming from reads, overlaps and mate constraints are consistent. Unitigs are assembled sequences where groups of fragments do not have any sequence conflicts

Therefore, we can say that a contig consists of one or more unitigs in a continuous sequence. 

From  Pacific Biosciences Hybrid Assembly Practical


### -  What is the difference between a ‘contig’ and a ‘scaffold’? 
Let us first define scaffold.
Scaffold: consists of sequences separated by gaps of known length. Each sequence that is separated by this gap is a contig. That means that several contigs make up a scaffold. The goal of a scaffold is to order and orient contigs. The following picture explains the relationship between a contig and scaffold:

![179ED281-FC00-4145-85B8-8B7A48090D83_4_5005_c](https://user-images.githubusercontent.com/83953136/168075934-a2def578-aaea-4246-8525-2c8402ea1957.jpeg)

https://en.wikipedia.org/wiki/Scaffolding_(bioinformatics)

### -  What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer? 
K-mers are substrings of the DNA sequence. In DNA Assembly, sequencing technology such as Illumina reads the sequence of interest in small framgent. The goal is to then reconstruct the whole sequence from these fragments, while also taking into account read errors and read misses. K-mers are used for the construction of De Bruijn graphs, which is the tool used for this reconstruction. 

Deciding what k-mer to use is therefor important to optimize the De Bruijn graph generator. The following table shows some of the benefits and problems of using larger versus smaller k-mers.


 | K-Mer Length| Drawbacks | Benefits
| ------------- | ------------- |-----------|
|Short K-Mers |1. Have a more difficult time resolving repetitive sequences, since the k -mer will entirely within the repeat regio 2. K-mer sequences of shorter length of less information compared to k-mer sequences of larger length. |1. It will decrease the number of edges stored in the graph, which in turn lowers the memory demands on the computational system. 2. Increased probability that k-mers will overlap, which is mandatory for De Bruijn based assembler to work.  |
|Long K -Mers |1. Increases the number of edges in the De Bruijn graph, which increases requirement on memory storage. 2. Larger k-mer increases the risk that overlapping with another k-mer will not be by k -1.|1. Alleviates problem with small repeat region, since k-mers will include both repeat and non-repeat regions. 2. Number of vertices in De Bruijn graph decreases, which helps with the genome assembly since there are less possible paths to traverse.


https://en.wikipedia.org/wiki/K-mer


### -  Some assemblers can include a read-correction step before doing the assembly. What is this step doing?
Long-read sequence technologies like PacBio tend to have higher error rates and read lengths than short read sequencing technologies like Illumina. As a result, specialized algorithms have been developed in order to take into to correct for these significantly higher rates. This is turn can can increase alignment identities of overlapping reads, which makes overlap detection significantly easier and hopefully improves assembly. Canu has incorporated this into its genome assembly process.
https://bmcgenomics.biomedcentral.com/articles/10.1186/s12864-020-07227-0
 

# QUAST Assembly Evaluation
### -  What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...)
N50, N75, N90 can be considered weighted mean statistics so that a certain length of the entire assembly is contained in contigs of a certain length or longer. For N50, this coverage is 50%, for N90, this is 90% and so on. To compare N50 values, the two genomes have to be approximately the same length. N50 is used to discuss the distribution of contig lengths. The larger the N50 value, the higher the contig weighted mean of the contig length. In this case, we have a reference genome that we can compare with our assembled genome, since they are of approximately the same size. If the N50 score is significantly higher in one compared to another, then we can conclude that one assembly probably is slightly better than another. 

Like with many of the methods that we use within this field, what measure we use to best summarize the quality of the assembly largely depends on our biological question. It is generally accepted that it is difficult for an assembler to excel in all aspects of quality. If the focus of the research project is finding whole genes, having long contigs may not be the most important metric to use to assess genome quality. Instead, the number of hits when using an annotation tools such as Prokka might be of more relevance. On the other hand, if we wanted to create a reference genome that we want to annotate extensively both coding and non-coding regions, metrics such as completeness, total size, and longest contig have higher importance.



http://quast.sourceforge.net/docs/manual.html 

### -  How does your assembly compare with the reference assembly? What can have caused the differences? 
Below is the output of some of the basic statistics created by Quast. My total assembly length is longer than the total length of the reference genome assembly (2406157). In addition, one of my contigs is longer (2564281 bp) than the total reference genome, but I have three contigs (with lengths 2564281 bp, 59026 bp, 19526 bp. The GC content of both genome assemblies are quite similar

My Genome Assembly            |  Reference Genome Assembly
:-------------------------:|:-------------------------:
![6BED8C2C-3D83-4B84-8351-942E9BE4D08B_4_5005_c](https://user-images.githubusercontent.com/83953136/168417947-1f976e13-b314-457e-b52e-9aba4ac038ce.jpeg) | ![2DC46422-7846-415C-8815-F2CB73E6919D](https://user-images.githubusercontent.com/83953136/168417954-4487d487-bc45-4a7d-8da3-5248d8c92f69.jpeg)

There are a couple of explanations why these differences exist. Christel et. al performed a manual curation of the assembled genome, including the removal of a second contig due to low coverage depth and absence of typical plasmid genes. In addition, different assemblers have different algorithms for performing this assembly. It is highly likely that they used another genome assembler (not Canu), which could explain the difference in results.

### -  Why do you think your assembly is better/worse than the public one? Is this expected? 

It is difficult to comment the choice of assemblers, this is an area of ongoing research. However, removing superfluous information using biological knowledge through manual curation will improve the quality of the genome in downstream analysis. This is especially true if the manual curation is done by experts within genome assembly and microbiolgy. Downstream analysis that could be most affected by this is the mapping step. If for example RNA-seq reads map onto a contig that is not part of the genome, this will affect the conclusions we can draw from our expression analysis.

It is difficult to use metrics such N50 in this context since both assemblies have a very large contig.

### -  Does that mean your assembly is bad? Why? 
No, not necessarily. Some common characteristics of a bad genome assembly would be several, short contigs or a total genome size that is much shorter or much longer than the reference genome. My assembly had one large contig, with two additional shorter ones within a reasonable genomic size range. In my opinion, the assembly can't be considered bad.

# Annotation (Prokka)
To think about: 
### -  What types of features are detected by the software? Which ones are more reliable a priori? 
Prokka uses several different feature prediction tools in tandem to identify genomic features within the contigs. Prokka uses the following annotation tools Prodigal, RNAmmer, Aragorn, SignalP and Infernal to predict Coding Sequences, Ribosomal RNA Genes, transfer RNA genes, Signal Leader Peptides, and non coding RNA regions respectively.

Genome annotation using Prokka works in a two step process. First, the above feature prediction tools identify the coordinates where putatives genes are found. Second, the gene is blasted against databases with known sequences and function. The sequence + annotation with the most significant match is then transferred back to the genome. Prokka does the second step by starting with databases that have been manually curated and therefor have the highest quality before step by step using larger and less curated databases.


Reference: https://academic.oup.com/bioinformatics/article/30/14/2068/2390517

### -  How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ? 

Below is a table of the output from the feature detection.

My Genome Assembly            |  Reference Genome Assembly
:-------------------------:|:-------------------------:
![93EC2E78-D3C7-4CBE-A24F-D975042A2BBC_4_5005_c](https://user-images.githubusercontent.com/83953136/168427743-44140e9c-c7b5-4dbb-8226-84c23a118350.jpeg) | ![A10F17BA-46E1-497A-B552-D5D841B377F2_4_5005_c](https://user-images.githubusercontent.com/83953136/168427738-3a5bd9ca-e3df-4cc4-991a-905003d9188d.jpeg)

In general, the number of features of each kind are quite similar. The only difference is the number of CDS detected, with my assembly finding over 300 more coding regions compared to the reference. Some of this probably has to with the authors of the reference genome removing extra contigs, thus removing genomic locations where CDS could be detected.

### -  Why is it more difficult to do the functional annotation in eukaryotic genomes? 
As opposed to prokaryotes where gene prediction means protein prediction, eukaryotic genomes have the added complication of alternative splicing. Below is a figure found in Shafee T, Lowe R (2017). "Eukaryotic and prokaryotic gene structure". WikiJournalof Medicine4(1). DOI:10.15347/wjm/2017.002 which shows transcription in eukaryotes.

![ADB3D075-4117-41A2-8F97-83961D7275C1](https://user-images.githubusercontent.com/83953136/168420494-88ed8681-998c-490a-9928-b865fc9e00d7.jpeg)

From this figure, it becomes obvious the difficulties that arise from alternative splicing. Finding exons does not mean we have found a putative protein, and different combinations of splicing exons together results in different proteins, if these exons are even included at all. In addition, splicing signal from acceptor and donor sites are variable. Eukaryotes are also harder to predict based on predictions because exons in eukaryotes tend to be shorter than those found in prokaryotes. Thus predicting functional annotation for eukaryotes is significantly in comparison to prokaryotes.

Annotation Lecture by Lisa Klaason

### -  How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem? 
During the second step of genome annotation using Prokka, gene sequences from the genome assembly are blasted against databases with various degrees of curation. Genes annotated as 'hypothetical proteins' are those proteins in which no matches could be found given a certain threshold.By usinag the following command, the number of genes labels as 'hypothetical protein' was found be 1407.
  
       awk '/hypothetical/{++c}END{print c}' Prokka_file

Generally, the expected percentage of 'hypothetical proteins' would be lower. However, we are assembling a genome that hasn't been well described before compared to other model organism like _E.coli_. Therefor, many of these hypothetical genes may not have been characterized and thus won't be found in curated databases that I blasted against. A possible solution that could improve this would be create my own database of genomes of related species and blast it also against these sequences. This would at increase the certainty that some of these 'hypothetical proteins' are CDS and not mistakes by Prokka.

Reference: https://academic.oup.com/bioinformatics/article/30/14/2068/2390517

### -  How can you evaluate the quality of the obtained functional annotation? 
We can compare it to a reference genome, like the Christel. et.al or other completed genomes, to see if my results and the results of others are similar. For example, the number of hypothetical proteins that Christel. et. al was 1159, which is similar in number to the amount of 'hypothetical proteins' I had. I could also manually curate the annotations by going through all of the hits and checking to see if the match is reasonable. For example, if a sequence matched to a protein in the database that was uniquely eukaryotic in function, than this would be removed from list of annotated genes.

# Blastn and Visualization of the genomes using Artemis Comparison Tool (ACT)
Below is the alignment visualization of my assembled genome (at the top) with an already complete genome (with RefSeq accession number NZ_CP007243.1) (at the bottom). The red lines/regions represent matches, blue lines/regions represent inversions. White patches represent areas in the genome where no matches can be found.
![Blast_visualization](https://user-images.githubusercontent.com/83953136/168444442-3fde6ab4-831b-4c69-9243-9ca7ea2dc9d9.png)

In general, large portions of the genomes match well, with preserved synteny. There does exist some small inversions. There exists one part of the sequence that is part of my assembled genome, but not a part of the reference genome (1750000 - 1950000). This would be an area to explore more in depth. As seen in the results from the functional annotation, my assembly has 300+ CDS compared to the reference. This might be an area where many of these extra CDS are located.  Further investigation could be done to understand what characteristics of this sequence makes it included in my assembly, but not the reference.
### -  How is the alignment score calculated? 
 The alignment score is calculated by using a substitution matrix like blosum62. For each base pair or amino acid, there exists for a match between the two sequences or a mismatch. If a mismatch occurs, this would be considered a substitution. Substitution happen more or less frequently depending on the base pair or amino acid that these can mismatch to. Likely substitutions have positive values, unlikely ones negative values. The more matches, the higher the score. Unlikely substitutions negatively affect the score. The more positive the score, the better the alignment.


https://www.ncbi.nlm.nih.gov/books/NBK1734/



# Mapping 
To think about: 
### -  What percentage of your reads map back to your contigs? Why do you think that is? 
If I average the percentage of reads mapped onto my assembled genome, it is around 90%. 
![B45C810B-B794-4BC7-9774-8CFD7D0A7AF6_4_5005_c](https://user-images.githubusercontent.com/83953136/168435437-7f0803e4-2cf4-49e5-bb00-3b5510dc0c5a.jpeg)

### -  What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects? 

![032DB493-9BB7-4D6D-9E05-21CC17C53B69_4_5005_c](https://user-images.githubusercontent.com/83953136/168441991-ea8cc641-c267-443e-8d48-e28fd32a2b86.jpeg)


### -  Do you see big differences between replicates? 
The table below show the results of bamtools stats for the three replicates for the bacteria in the continuous culture.
ERR2036629      | ERR2036630   | ERR2036631   
:-------------------------:|:-------------------------:|:---------------------:
|![400E7827-B115-4035-9A42-F0E94AF70094_4_5005_c](https://user-images.githubusercontent.com/83953136/168431841-5547ede6-6d63-40cc-b5d8-8e0a6c695cb7.jpeg)|![5B3EDCA8-15ED-4E1A-A599-B894E861F9F4_4_5005_c](https://user-images.githubusercontent.com/83953136/168431831-9b8e5bc5-6418-44ca-aba3-e341f2ee4481.jpeg)|![79184D27-4EFC-483C-A11C-F6B073E78A42_4_5005_c](https://user-images.githubusercontent.com/83953136/168431813-e1cdc81d-4d86-4775-81cb-77065efab51b.jpeg)
The first two replicates have very similar statistics in regards to mapped reads, with a percentage of mapped reads above 99%. However, the third replicate has much lower mapped reads around 70%. Variation does therefore exist.

# HTSeq
### How many counts would indicate that a gene is expressed?
As long as a single count is present, the gene has expressed. There is no threshold on counts where a gene is considered to be expression. Essential genes can produce low transcript and still be considered essential. Count quantity does not necessarily determine the transcripts importance to survival. 

# Expression Analyses 
To think about: 
### -  If your expression results differ from those in the published article, why could it be? 
Below is my plotMA graph of my HTSeq output, which provides an overview of the expression data. 
My Genome Assembly         |
:-------------------------:|
![DB77F48D-A9F9-496E-B516-7AAEEBE632E4](https://user-images.githubusercontent.com/83953136/168430656-47c16149-e369-4db3-8da0-3736d0762347.jpeg)|

Each gene is represented by a dot. The x-axis represents the average expression of the samples, while y-axis shows the log2 fold change the two different environments, continuous and mineral. Since the continuous samples were run first, the postive log2 fold are genes where genes in the mineral sample were more highly expressed compared to continuous examples, and a negative log2 fold value are genes where the opposite is true.

Compared to published article, I get no significant results. These significant results would be colored dots in the plot above, however all of them are grey. Although I have troubleshooted as to why this is, no clear explanation as to what the difference is. The graph is quite to those that my classmates produced.

### -  What effect and implications has the p-value selection in the expression results? 
The p-value will determines the number of genes that will have significant changes in differential expression. Thus, if we increase the p-value from 0.05 to 0.10, more genes will be considered to have significant differential expression, since we are lowering the threshold of acceptable certainty.

### -  Do you need a normalization step? What would you normalize against? Does DESeq do it? 
No normalization step is needed before using DESeq. DESeq as part of its workflow a normalization step . In general, there are three factors why it is standard practice to normalize reads. The first is read gene length. The longer a read is, the more reads will be mapped onto a gene, even if the expression levels are the same. The second is sequencing depth. Higher sequencing depth can make it a appear that one sample has double the amount of expression compared to another, but this is because we have double the sequencing depth. The third is RNA composition. Some genes such rRNA genes can be very highly expressed. When dividing by the total read count, this can cause other genes to be less expressed, even though these genes have a similar expression pattern to sample without the production of RNA genes.

DESeq takes in non-normalized HTSeq count data and creates factors that can normalize the data if need be. If somebody uses a function to perform an analysis that requires normalization, DESeq applies these factors automatically.

https://hbctraining.github.io/DGE_workshop/lessons/02_DGE_count_normalization.html

In order to investigate whether the proteins that showed changes in expression made sense based in the annotations hits I got via Prokka, I extracted the three genes that showed the biggest positive and negative Log2Fold changes after running DESeq2. The results of this can be seen in the table below.
| Putative Gene Name      | Log2Fold Change    |Annotation        |
|-------------------------|--------------------|------------------|
|JKPEAFBB_01772|5.01|Cation efflux system protein CusA|
|JKPEAFBB_01774|3.89|hypothetical protein|
|JKPEAFBB_01768|3.83|hypothetical protein|
|JKPEAFBB_01870|-2.61|hypothetical protein|
|JKPEAFBB_00009|-2.12|hypothetical protein|
|JKPEAFBB_01975|-1.66|hypothetical protein|

Although five out of the six proteins were hypothetical proteins, the gene with the most positive log2 Fold change was an annotated protein sequence CusA. CusA is a sequence found in _E.coli_ which according to Uniprot is "part of a cation efflux system that mediates resistance to copper and silver." A efflux system is a form of active transport that pumps unwanted substances, including heavy metals, antibiotics or ions, from cell. CusA is part of a larger system that plays in important role in building up copper tolerance during both anaerobic and aerobic growth.

https://en.wikipedia.org/wiki/Efflux_(microbiology)
https://www.uniprot.org/uniprot/P38054


### Discussion and Conclusion