<p align="center">
  <img src="http://sysbio.rnet.missouri.edu/bdm_download/github/Gflow_splash.jpg">
</p>

# 3D model reconstruction by LorDG

**A. Purpose**\
To build 3D chromosomes and genome models

**B. Input**\
A contact matrix in[ sparse matrix format](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#sparse-contact-matrix)

**C. Output**\
3D models in [.gss](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#genome-scale-system-gss-file-format) format file and [.pdb](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#protein-data-bank-pdb-file-format) format file

**D. Running**
Access the function from the menu toolbar: `3D-Functions/LorDG-3D Modeller`

**E. LorDG GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/Lordg.png)

# 3D model reconstruction by 3DMax
**A. Purpose**\
To build 3D chromosomes and genome models

**B. Input**\
A contact matrix in[ sparse matrix format](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#sparse-contact-matrix)

**C. Output**\
3D models in [.gss](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#genome-scale-system-gss-file-format) format file and [.pdb](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#protein-data-bank-pdb-file-format) format file

**D Running**\
Access the function from the menu toolbar: `3D-Functions/3DMax-3D Modeller`

**E. 3DMax GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/3DMax.png)

# Chromatin loop identification
**A. Purpose**\
To identify chromatin loop in 3D models

**B. Input**\
A 3D model to visualize

**C. Output**\
A list of chromatin loops in a bed format file (optional) and highlighted in the 3D model

**D. Running**\
Access the function from the menu toolbar: 3D-Functions/Loop Detection

**E. Loop identification GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/Loop.png)

# Model annotation
**A. Purpose**\
To annotate 3D models with genomic elements

**B. Input**\
A 3D model (e.g. in `executable/sample_data/models`) and genomic elements in bed format files (e.g. in executable/track_files)

**C. Output**\
3D model is annotated with data from bed format files

**D. Running**\
Access the function from the menu toolbar: `3D-Functions/Model Annotation`

**E. Model annotation GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/Annotate.png)

# Gene expression data visualization (a special case of model annotation)
**A. Purpose**\
To display gene expression level along a 3D model

**B. Input**
* A 3D model in [GSS format](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#genome-scale-system-gss-file-format)t to visualize. An sample file can be found here `executable/sample_data/models/chr11_10kb_gm12878_list_60mb_70mb_1514493462531.gss`)
* A gene expression data file in GCT format ( http://software.broadinstitute.org/cancer/software/genepattern/file-formats-guide#GCT ), an example file is `executable/sample_data/gene_expression/allaml.dataset.gct` .
* And a text file to specify genomic coordinates of probes/genes in the GCT format file (each line consists of 4 elements separated by space or tab, e.g.: probe_or_gene_name    chr_number    start     end). A sample is `executable/sample_data/gene_expression/probe_coordinates.txt `.\
These following 3 files are prepared for demo:\
* `executable/sample_data/models/ chr11_10kb_gm12878_list_60mb_70mb_1514493462531.gss  `
* `executable/sample_data/gene_expression/allaml.dataset.gct `
* `executable/sample_data/gene_expression/ probe_coordinates.txt.`

**C. Output**\
Expression levels of genes/probes are annotated in the 3D model. Usually, the GCT file contains several samples and therefore, the median value (across all samples) together with minimum and maximum values (in brackets) are displayed next to probe/gene names. If the 3D model and the gene expression data file have no overlap, no annotation will be added to the 3D model.

**D. Running**\
Access the function from the menu toolbar: `3D-Functions/Model Annotation`. A GCT file must be filled in the “Track File” field.

**E. Model annotation GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/GeneExpression.png)


# Comparing 2 models
**A. Purpose**\
To superimpose and compare two 3D-models in [GSS format](https://github.com/jianlin-cheng/GenomeFlow/wiki/Data-Format#genome-scale-system-gss-file-format).

**B. Input**\
Two chromosome models in GSS format. 

**C. Output**\
The two models are scaled, superimposed and visualized. Spearman’s correlation and RMSE between pairwise distances of the two models are calculated.

**D. Running**\
Access the function from the menu toolbar: `3D-Functions/Compare Models`

**E. Model Comparison GUI**

![](http://sysbio.rnet.missouri.edu/bdm_download/github/ModelCompare.png)