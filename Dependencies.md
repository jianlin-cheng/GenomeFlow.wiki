Please note that GenomeFlow  requires Java: [download Java here](https://java.com/en/download/)

#  Installing Java 1.8 JDK
For Windows/Mac/Linux, the Java 1.8 JDK can be installed from here:

http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

(Alternative) For Ubuntu/Linux

http://tecadmin.net/install-oracle-java-8-jdk-8-ubuntu-via-ppa/

# 1D Functions Dependencies
* The UNIX environment is required in this protocol.
* It is strongly recommended to work under a UNIX-based operating system, such as Ubuntu, Centos/Red Hat, Solaris, or 
Mac OS X. 
* If you are using a Windows operating system, install [Cygwin](http://www.cygwin.com/) first. Cygwin is a free software that provides a UNIX-like environment on Windows. The Cygwin install package can be found [here](http://www.cygwin.com/). Once Cygwin is installed, Place your work in the Cygwin directory
* Install [Bowtie2](http://bowtie-bio.sourceforge.net/index.shtml) or Install [BWA](http://bio-bwa.sourceforge.net/)
* Install [Samtools](http://samtools.sourceforge.net/)
* Pick the specific tool for your OS, and follow the installation instructions for each one of them.
* We tested on the following versions for each one of the tools: bowtie2-2.3.4-*, bwa-0.7.17, and samtools-1.6
* You can also download the installation files these tools from this [link](http://sysbio.rnet.missouri.edu/bdm_download/GenomeFlow/External_Tools/)
* **Bowtie2 and Cygwin/MinGW**: To use Bowtie2 in Cygwin/MinGW, the absolute path to the input file generated from GenomeFlow might produce a Warning: Could not open read file for some users. Use a relative path to the input file to locate the file by editing the generated GenomeFlow script.





