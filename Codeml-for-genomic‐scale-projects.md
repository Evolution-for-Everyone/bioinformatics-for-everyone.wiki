Now that you know the basics on how to run codeml, you are prepared to work with genomic-scale data!

> [!TIP] 
>
> **_What does genomic-scale mean?_** \
> We use this term to refer to large datasets, with hundreds of even thousands of genes (or non-coding sequences) \
> These kinds of datasets are too large to study one gene at a time, so bioinformaticians design script-based workflows that can perform the same task over an over for as many files as necessary.


To begin your codeml analysis, it will help to have a very organized folder structure. 


1) Copy the .fasta alignments from your alignment output (MAFFT, MACSE, PRANK etc) inside the `cml_align` folder. Since these alignments will change format in the future, you might wanna make a 
2) Copy .treefile trees from iqtree output inside the `cml_trees/gene_trees/unlabeled` folder

## Labeling tress

1. Install ete3 using conda:

```
conda create -n ete3 python=3
conda activate ete3
conda install -c etetoolkit ete3 ete_toolchain
ete3 build check
```

If you come up with this error: 

```
PackagesNotFoundError: The following packages are not available from current channels:

  - ete_toolchain

Current channels:

  - https://conda.anaconda.org/etetoolkit
  - defaults

```


It probably means you are in a Macbook with a M1 or higher processing chip. 
You can try to install it using an alternate channel: `conda install -c conda-forge ete3`

