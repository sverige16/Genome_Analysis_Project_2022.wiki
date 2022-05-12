# Trimmomatic
### -  How many reads have been discarded after trimming? 
### -  How can this affect your future analyses and results? 
### -  How is the quality of your data after trimming? 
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
 Line 1: begins with '@' symbol, followed by sequence ID and perhaps a description
 Line 2: actual sequencing letters
 Line 3: begins with '+' symbol, may have sequence ID and description again
 Line 4: Provides the quality score values from the sequence in line 2. 

# INSERT EXAMPLE FROM MINE
https://en.wikipedia.org/wiki/FASTQ_format
###   -  How is the quality of the data stored in the FASTQ files? How are paired reads identified? 
Quality score values are represented by ASCII characters. A higher score means a higher quality base pair. The following string are all of the ASCII characters ordered from left to right in increasing quality:
  !"#$%&'()*+,-./0123456789:;<=>?@ABCDEFGHIJKLMNOPQRSTUVWXYZ[\]^_`abcdefghijklmnopqrstuvwxyz{|}~ 

###   -  How is the quality of your data? 
###   -  What can generate the issues you observe in your data? Can these cause any problems during subsequent analyses? 

# Canu: DNA assembly
### -  What information can you get from the plots and reports given by the assembler (if you get any)? 
### -  What intermediate steps generate informative output about the assembly? 
### -  How many contigs do you expect? How many do you obtain? 
We expect no contigs because we are looking at bacteria. Bacteria tend to have a circular genome or plasmid and no chromosomes. Therefore, since theare are no gaps, we expect there to be one continuous contig.
### -  What is the difference between a ‘contig’ and a ‘unitig’? 
Let us first define the two terms:
A contig consists of a set of reads, a layout that includes all the reads and leaves no gaps, a multiple sequence alignment of the reads, and a consensus sequence. contigs consist of one or more unitigs. Note the consensus may contain (small) gaps spanned by reads even though the layout includes no (0X) gaps.
A unitig is a special kind of contig. Ideally, it is fully consistent with all the data including reads, overlaps, and mate constraints. Unitigs can only be consistent with most of the data.
A unitig is a high-confidence contig. Maximal unitigs should contain either unique sequence up to repeat boundaries, with less than a read-length of repeat on each end, or nearly the full extent of a genomic repeat.

PACBIO Manual
Contig: A maximal set of reads in a layout which in aggregate cover a contiguous interval.

A maximal set of contigs in a layout that are connected together by mate-links.

Quora: A scaffold implies a single sequence that possibly includes gaps. A scaffold is an ordered and oriented set of one or more contigs with distances assigned to the gaps between contigs. Each gap distance is computed from mate pairs that are anchored in neighbor contigs and span the gap.

A contig consists of a set of reads, a layout that includes all the reads and leaves no gaps, a multiple sequence alignment of the reads, and a consensus sequence. contigs consist of one or more unitigs. Note the consensus may contain (small) gaps spanned by reads even though the layout includes no (0X) gaps.

When the assembler searches for groups of overlapping fragments that together make a standard sequence, and do not overlap fragments with conflicting sequences. Such nondisputed and assembled groups of fragments are called unitigs.

A contiguous sequence of ordered unitigs is called contigs.
### -  What is the difference between a ‘contig’ and a ‘scaffold’? 
Let us first define scaffold.
Scaffold
### -  What are the k-mers? What k-mer(s) should you use? What are the problems and benefits of choosing a small kmer? And a big k-mer? 
### -  Some assemblers can include a read-correction step before doing the assembly. What is this step doing? 
### -  How different do different assemblers perform for the same data? 

# QUAST Assembly Evaluation
### -  What do measures like N50, N90, etc. mean? How can they help you evaluate the quality of your assembly? Which measure is the best to summarize the quality of the assembly (N50, number of ORFs, completeness, total size, longest contig ...) 
### -  How does your assembly compare with the reference assembly? What can have caused the differences? 
### -  Why do you think your assembly is better/worse than the public one? 
### -  When running metaQuast for a metagenome, it may happen that very few contigs 
### map back to the reference genomes. 
### -  Is this expected? 
### -  Does that mean your assembly is bad? Why? 

# Annotation (Prokka)
To think about: 
### -  What types of features are detected by the software? Which ones are more reliable a priori? 
### -  How many features of each kind are detected in your contigs? Do you detect the same number of features as the authors? How do they differ? 
### -  Why is it more difficult to do the functional annotation in eukaryotic genomes? 
### -  How many genes are annotated as ‘hypothetical protein’? Why is that so? How would you tackle that problem? 
### -  How can you evaluate the quality of the obtained functional annotation? 
### -  How comparable are the results obtained from two different structural annotation softwares? 

# Blastn and Visualization of the genomes Artemis Comparison Tool (ACT)
To think about: 
### -  How relevant is the output format that you choose? -  How do the resulting hits vary when you change the minimum e-value? 
### -  How is the alignment score calculated? 
### -  How important is the number of threads when you blast against a database, or against a particular sequence? 

# Mapping 
To think about: 
### -  What percentage of your reads map back to your contigs? Why do you think that is? 
### -  What potential issues can cause mRNA reads not to map properly to genes in the chromosome? Do you expect this to differ between prokaryotic and eukaryotic projects? 
### -  What percentage of reads map to genes? 
### -  How many reads do not map to genes? What does that mean? How does that 
### relate to the type of sequencing data you are mapping? 
### -  What do you interpret from your read coverage differences across the genome? 
### -  Do you see big differences between replicates? 


# Expression Analyses 
To think about: 
### -  If your expression results differ from those in the published article, why could it be? 
### -  How do the different samples and replicates cluster together? 
### -  What effect and implications has the p-value selection in the expression results? 
### -  What is the q-value and how does it differ from the p-value? Which one should you use to determine if the result is statistically significant? 
### -  Do you need a normalization step? What would you normalize against? Does DESeq do it? 
### -  What would you do to increase the statistical power of your expression analysis? 
### -  In the metagenomics project, the data doesn’t offer enough statistical power for a differential expression analysis. Why not? What can you still tell from the data? 

