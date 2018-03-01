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