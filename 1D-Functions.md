<p align="center">
  <img src="http://sysbio.rnet.missouri.edu/bdm_download/github/Gflow_splash.jpg">
</p>

# 1D-Functions Dependencies
* The UNIX environment is required in this protocol.
* It is strongly recommended to work under a UNIX-based operating system, such as Ubuntu, Centos/Red Hat, Solaris, or 
Mac OS X. 
* If you are using a Windows operating system, install Cygwin first. Cygwin is a free software that provides a UNIX-like environment on Windows. The Cygwin install package can be found at http://www.cygwin.com/. Once Cygwin is installed, Place your work in the Cygwin directory
* Install Bowtie2 (http://bowtie-bio.sourceforge.net/index.shtml) or Install BWA (http://bio-bwa.sourceforge.net/ )
* Install Samtools (http://samtools.sourceforge.net/)
* Pick the specific tool for your OS, and follow the installation instructions for each one of them.
* We tested on the following versions for each one of the tools: bowtie2-2.3.4-*, bwa-0.7.17, and samtools-1.6

* Bowtie2 and Cygwin/MinGW: To use Bowtie2 in Cygwin/MinGW, the absolute path to the input file generated from GenomeFlow might produce a Warning: Could not open read file for some users. Use a relative path to the input file to locate the file by editing the generated GenomeFlow script.

# Create an index for a reference genome
**Purpose**
To build index for the reference genome data. Indexing the reference genome makes querying fast, and can also compress the size of the genome data.

**Input**
The reference input FASTA file (usually having extension fa, mfa,.fna or similar). Read more about FASTA files here: https://en.wikipedia.org/wiki/FASTA.
_Example:_
	The human hg19 genome data (.fa) can be downloaded from here: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/hg19_genome/hg19_genome_FASTA/

**Output**
 It generates a shell script with the name Indexer_script.sh.  

**Output of script**
A list of index files. This varies depending on the tool selected for indexing. BWA output 5 files (NAME.amb, NAME. ann, NAME. bwt, NAME .pac, and NAME.sa), where NAME is a prefix string, and Bowtie outputs 6 files (NAME.1.bt2, NAME.2.bt2, NAME.3.bt2, NAME.4.bt2, NAME.rev.1.bt2, and NAME.rev.2.bt2) where NAME is <bt2_base>.

_Example:_
Generated index for the hg19 human genome by bowtie2 and bwa tools can be downloaded from here: http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/hg19_genome/

**Running**
* Access the function from the menu toolbar: 1D-Functions/Build index for reference genome
* Generate a script called Indexer_script.sh
* Open a Unix Terminal
* Execute Indexer_script.sh in a Unix Terminal

