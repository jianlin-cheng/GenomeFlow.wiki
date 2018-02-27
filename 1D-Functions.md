<p align="center">
  <img src="http://sysbio.rnet.missouri.edu/bdm_download/github/Gflow_splash.jpg">
</p>

# 1D Functions Dependencies
* The UNIX environment is required in this protocol.
* It is strongly recommended to work under a UNIX-based operating system, such as Ubuntu, Centos/Red Hat, Solaris, or 
Mac OS X. 
* If you are using a Windows operating system, install Cygwin first. Cygwin is a free software that provides a UNIX-like environment on Windows. The Cygwin install package can be found at http://www.cygwin.com/. Once Cygwin is installed, Place your work in the Cygwin directory
* Install Bowtie2 (http://bowtie-bio.sourceforge.net/index.shtml) or Install BWA (http://bio-bwa.sourceforge.net/ )
* Install Samtools (http://samtools.sourceforge.net/)
* Pick the specific tool for your OS, and follow the installation instructions for each one of them.
* We tested on the following versions for each one of the tools: bowtie2-2.3.4-*, bwa-0.7.17, and samtools-1.6

* **Bowtie2 and Cygwin/MinGW**: To use Bowtie2 in Cygwin/MinGW, the absolute path to the input file generated from GenomeFlow might produce a Warning: Could not open read file for some users. Use a relative path to the input file to locate the file by editing the generated GenomeFlow script.

# Create an index for a reference genome
**Purpose**

To build index for the reference genome data. Indexing the reference genome makes querying fast, and can also compress the size of the genome data.

**Input**

The reference input FASTA file (usually having extension fa, mfa,.fna or similar). Read more about FASTA files here: https://en.wikipedia.org/wiki/FASTA.

**Test Data**

The human hg19 genome data (.fa) can be downloaded from here: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/hg19_genome/hg19_genome_FASTA/
``

**Output**

 It generates a shell script with the name `Indexer_script.sh`.  

**Output of script**

A list of index files. This varies depending on the tool selected for indexing. BWA output 5 files (NAME.amb, NAME. ann, NAME. bwt, NAME .pac, and NAME.sa), where NAME is a prefix string, and Bowtie outputs 6 files (NAME.1.bt2, NAME.2.bt2, NAME.3.bt2, NAME.4.bt2, NAME.rev.1.bt2, and NAME.rev.2.bt2) where NAME is <bt2_base>. 

**Test Data Output**

Generated index for the hg19 human genome by bowtie2 and bwa tools can be downloaded from here: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/hg19_genome/


**Running**

* Access the function from the menu toolbar: 1D-Functions/Build index for reference genome
* Generate a script called `Indexer_script.sh`
* Open a Unix Terminal
* Execute `Indexer_script.sh` in a Unix Terminal

**Creating an index for a reference genome GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/Index.png)

# Mapping the raw single or pair read FASTQ files

**Purpose**

To perform alignment of the index and a set of sequencing read files 

**Input**

A FASTQ read files usually with extension .fq or .fastq. Read more about FASTA files here: https://en.wikipedia.org/wiki/FASTQ_format.

**Test Data**

Test datasets can be found here:
1. MiSeq GM12878 in-situ files: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/MiSeq_GM12878_Data/
2. A karyotypically normal human lymphoblastoid cell line (GM06990) from Aiden et al: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/GM06990_Data/


**Output**

It generates a shell script with name Mapper_script_bowtie2.sh for bowtie2 tool an Mapper_script_bwa.sh for bwa tool.

**Output of script**

The output will be found in a folder bowtie2_align for bowtie2 and bwa_align for bwa. By default, the output BAM file is named bwa_mapped.bam for bwa and named bowtie2_mapped.bam for bowtie2.

A BAM binary format (. bam) obtained by converting a SAM file from samtools into a BAM file. Check http://samtools.sourceforge.net  for the SAM format specification and the tools for post-processing the alignment.

**Test data Output**

The generated bowtie2 and bwa alignment BAM file can be downloaded from the link below for each test data:
1. MiSeq GM12878 in-situ files:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bowtie2_align_Miseq/
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bwa_align_Miseq/

2. GM06990 Cell line:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bowtie2_align/
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bwa_align/

**Running**

* Access the function from the menu toolbar: 1D-Functions/Map the raw FASTQ files
* Generate a script called Mapper_script_bowtie2.sh or Mapper_script_bwa.sh 
* Open a Unix Terminal
* Execute Mapper_script_bowtie2.sh in a Unix Terminal

**Mapping the raw FASTQ files GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/Mapper.png)


# Filter a BAM alignment file

**Purpose**

To perform filtering of a BAM file to remove low quality map reads, and unmapped reads among others.

**Input**

The BAM file generated from the mapping step above. For example, by default bwa BAM files is named bwa_mapped.bam and bowtie2 BAM files is named bowtie2_mapped.bam

**Test Data**

The generated bowtie2 alignment BAM file can be downloaded from the link below for each test data:
1. MiSeq GM12878 in-situ files:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bowtie2_align_Miseq/
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bwa_align_Miseq/

2. GM06990 Cell line:
* Bowtie2:http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bowtie2_align/
* Bwa:http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bwa_align/


**Output**

It generates a shell script with name `Filter_script_samtools.sh`

**Output of the script**

A BAM binary format (. bam) named bowtie2_mapped.filtered.bam for bowtie2 and bwa_mapped.filtered.bam for bwa

**Test Data**

The generated filtered bowtie2 and bwa alignment BAM file can be downloaded from the link below for the MiSeq GM12878 in-situ test data
1. MiSeq GM12878 in-situ files:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bowtie2_Miseq_mapped.filtered.bam
* Bwa:http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bwa_Miseq_mapped.filtered.bam

2. GM06990 Cell line:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bowtie2_mapped.filtered.bam
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bwa_mapped.filtered.bam

**Running**

* Access the function from the menu toolbar: 1D-Functions/Filter a BAM alignment file
* Generate a script called `Filter_script_samtools.sh `
* Open a Unix Terminal
* Run `Filter_script_samtools.sh` in a Unix Terminal

**Filter a BAM alignment file GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/Filter.png)