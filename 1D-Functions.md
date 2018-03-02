<p align="center">
  <img src="http://sysbio.rnet.missouri.edu/bdm_download/github/Gflow_splash.jpg">
</p>

# 1D Functions Dependencies
* The UNIX environment is required in this protocol.
* It is strongly recommended to work under a UNIX-based operating system, such as Ubuntu, Centos/Red Hat, Solaris, or 
Mac OS X. 
* If you are using a Windows operating system, install Cygwin first. Cygwin is a free software that provides a UNIX-like environment on Windows. The Cygwin install package can be found [here](http://www.cygwin.com/). Once Cygwin is installed, Place your work in the Cygwin directory
* Install [Bowtie2](http://bowtie-bio.sourceforge.net/index.shtml) or Install [BWA](http://bio-bwa.sourceforge.net/)
* Install [Samtools](http://samtools.sourceforge.net/)
* Pick the specific tool for your OS, and follow the installation instructions for each one of them.
* We tested on the following versions for each one of the tools: bowtie2-2.3.4-*, bwa-0.7.17, and samtools-1.6
* You can also download the installation files these tools from this [link](http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/External_Tools/)
* **Bowtie2 and Cygwin/MinGW**: To use Bowtie2 in Cygwin/MinGW, the absolute path to the input file generated from GenomeFlow might produce a Warning: Could not open read file for some users. Use a relative path to the input file to locate the file by editing the generated GenomeFlow script.

***

# Create an index for a reference genome
**A. Purpose**

To build index for the reference genome data. Indexing the reference genome makes querying fast, and can also compress the size of the genome data.

**B. Input**

The reference input [FASTA](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#fasta-file) file (usually having extension fa, mfa,.fna or similar). 

**C. Test Data**

The human hg19 genome data (.fa) can be downloaded from here: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/hg19_genome/hg19_genome_FASTA/


**D. Output**

 It generates a shell script with the name `Indexer_script.sh`.  

**E. Output of script**

A list of index files. This varies depending on the tool selected for indexing. BWA output 5 files (NAME.amb, NAME. ann, NAME. bwt, NAME .pac, and NAME.sa), where NAME is a prefix string, and Bowtie outputs 6 files (NAME.1.bt2, NAME.2.bt2, NAME.3.bt2, NAME.4.bt2, NAME.rev.1.bt2, and NAME.rev.2.bt2) where NAME is <bt2_base>. 

**F. Test Data Output**

Generated index for the hg19 human genome by bowtie2 and bwa tools can be downloaded from here: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/hg19_genome/

**G. Running**

* Access the function from the menu toolbar: 1D-Functions/Build index for reference genome
* Generate a script called `Indexer_script.sh`
* Open a Unix Terminal
* Execute `Indexer_script.sh` in a Unix Terminal

**H. Creating an index for a reference genome GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/Index.png)


| Field	|  Description	| Default |
| --- | --- |--- |
| Input Reference Genome file |	A reference genome file having extension. fa, .mfa, .fna or similar. For example human genome(GRCh37/hg19) | NA |
|Output Directory |	The output directory path to output the script	| NA |
|Choose tool to use | Two options are made available for indexing. Select bwa- Burrows-Wheeler alignment or Bowtie2.|bwa |
|Binary file |	Browse and select the binary file for the chosen tool, `bwa`: Select the bwa binary you compiled from the dependency section. `Bowtie2`: Select the bowtie2-biuild indexer |NA |
|Number of threads |	This Option is Only available for the bowtie2-biuild indexer, Specify the number of threads to use for this task. More threads means less processing time taken.|	8 |
|Generate Scripts |	This button generates a shell script (.sh) that can be used be run on a UNIX terminal by the use. This basic parameters required by each tool for genome indexing.| |	



***
# Mapping the raw single or pair read FASTQ files

**A. Purpose**

To perform alignment of the index and a set of sequencing read files 

**B. Input**

A [FASTQ](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#fastq-file) read files usually with extension .fq or .fastq. 

**C. Test Data**

Test datasets can be found here:
1. MiSeq GM12878 in-situ files: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/MiSeq_GM12878_Data/
2. A karyotypically normal human lymphoblastoid cell line (GM06990) from Aiden et al: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/GM06990_Data/


**D. Output**

It generates a shell script with name `Mapper_script_bowtie2.sh for bowtie2` tool and `Mapper_script_bwa.sh` for bwa tool.

**E. Output of script**

The output will be found in a folder bowtie2_align for bowtie2 and bwa_align for bwa. By default, the output [BAM](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#bam-file) file is named bwa_mapped.bam for bwa and named bowtie2_mapped.bam for bowtie2.


**F. Test data Output**

The generated bowtie2 and bwa alignment BAM file can be downloaded from the link below for each test data:

1. MiSeq GM12878 in-situ files:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bowtie2_align_Miseq/
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bwa_align_Miseq/

2. GM06990 Cell line:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bowtie2_align/
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bwa_align/

**G. Running**

* Access the function from the menu toolbar: 1D-Functions/Map the raw [FASTQ](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#fastq-file) files
* Generate a script called `Mapper_script_bowtie2.sh` or `Mapper_script_bwa.sh `
* Open a Unix Terminal
* Execute `Mapper_script_bowtie2.sh` or `Mapper_script_bwa.sh` in a Unix Terminal

**H. Mapping the raw FASTQ files GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/Mapper.png)


***

# Filter a BAM alignment file

**A. Purpose**

To perform filtering of a [BAM](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#bam-file) file to remove low quality map reads, and unmapped reads among others.

**B. Input**

The BAM file generated from the mapping step above. For example, by default bwa BAM files is named bwa_mapped.bam and bowtie2 BAM files is named bowtie2_mapped.bam

**C. Test Data**

The generated bowtie2 alignment BAM file can be downloaded from the link below for each test data:
1. MiSeq GM12878 in-situ files:

* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bowtie2_align_Miseq/
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bwa_align_Miseq/

2. GM06990 Cell line:
* Bowtie2:http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bowtie2_align/
* Bwa:http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bwa_align/


**D. Output**

It generates a shell script with name `Filter_script_samtools.sh`

**E. Output of the script**

A BAM binary format (. bam) named bowtie2_mapped.filtered.bam for bowtie2 and bwa_mapped.filtered.bam for bwa

**F. Test Data Output**

The generated filtered bowtie2 and bwa alignment BAM file can be downloaded from the link below for the MiSeq GM12878 in-situ test data

1. MiSeq GM12878 in-situ files:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bowtie2_Miseq_mapped.filtered.bam
* Bwa:http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bwa_Miseq_mapped.filtered.bam

2. GM06990 Cell line:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bowtie2_mapped.filtered.bam
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bwa_mapped.filtered.bam

**G. Running**

* Access the function from the menu toolbar: 1D-Functions/Filter a BAM alignment file
* Generate a script called `Filter_script_samtools.sh `
* Open a Unix Terminal
* Run `Filter_script_samtools.sh` in a Unix Terminal

**H. Filter a BAM alignment file GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/Filter.png)


***

# Convert a BAM file to a HiC input file (Medium file format)

**A. Purpose**
To generate a [medium file format](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#medium-format) , a text file describing mapped Hi-C reads that can be used as input to create a [.hic](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#hic-file) file. A hic format file is a binary file containing contact matrices at different resolutions and normalized by different methods. 

**B. Input**
A filtered [BAM](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#bam-file) alignment file. e.g bwa_mapped.filtered.bam

**C. Test Data**

The generated filtered bowtie2 and bwa alignment BAM file for the MiSeq GM12878 in-situ test data can be downloaded from the link below: 

1.MiSeq GM12878 in-situ files:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bowtie2_Miseq_mapped.filtered.bam
* Bwa:http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/bwa_Miseq_mapped.filtered.bam

2. GM06990 Cell line:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bowtie2_mapped.filtered.bam
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/bwa_mapped.filtered.bam

**D. Output**

It generates a shell script with name `Format_script_samtools.sh`

**E. Output of the script**

A medium input file format with 11 columns that can be used to create a .hic file This file format is explained in details [here](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#medium-format).

**F. Test Data Output**
The generated input medium file format file for the input test datasets can be downloaded from the link below:

1. MiSeq GM12878 in-situ files:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/GenomeFlow_Miseq_formatted.bowtie2.input
* Bwa:http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/GenomeFlow_Miseq_formatted.bwa.input

2. GM06990 Cell line:
* Bowtie2:http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/GenomeFlow_formatted.bowtie2.input
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/GenomeFlow_formatted.bwa.input

**G. Running**

* Access the function from the menu toolbar: 1D-Functions/Convert a BAM file to a [HiC input file format](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#medium-format)
* Generate a script called `Format_script_samtools.sh `
* Open a Unix Terminal
* Execute `Format_script_samtools.sh` in a Unix Terminal

**H. Convert to HiC Input File Format GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/Format.png)


***

# HiC-Express

**A. Purpose**

To generate a [medium file format](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#medium-format) , a text file describing mapped Hi-C reads that can be used as input to create a [.hic](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#hic-file) file from a raw [fastq](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#fastq-file) files derived from a Hi-C experiment. 

**B. Input**

A [FASTQ](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#fastq-file) read files usually with extension, .fq or .fastq. 


**C. Test Data**

Test datasets can be found here:
1. MiSeq GM12878 in-situ files: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/MiSeq_GM12878_Data/
2. A karyotypically normal human lymphoblastoid cell line (GM06990) from Aiden et al: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/GM06990_Data/

**D. Output**

It generates a shell script with name `HiC-Express.sh`

**E. Output of the script:**

An input [Medium file format](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#medium-format) with 11 columns that can be used to create a [.hic](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#hic-file) file. 


**F. Test Data Output**

The generated input medium file format file for the input  test datasets can be downloaded from the link below:

1. MiSeq GM12878 in-situ files:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/GenomeFlow_Miseq_formatted.bowtie2.input
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/MiSeq_GM12878/GenomeFlow_Miseq_formatted.bwa.input

2. GM06990 Cell line:
* Bowtie2: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/GenomeFlow_formatted.bowtie2.input
* Bwa: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/GM06990/GenomeFlow_formatted.bwa.input

**G. Running**

* Access the function from the menu toolbar: 1D-Functions/HiC-Express
* Generate a script called `HiC-Express.sh `
* Open a Unix Terminal
* Execute `HiC-Express.sh` in a Unix Terminal.

**H. HiC-Express GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/HicExpress.png)