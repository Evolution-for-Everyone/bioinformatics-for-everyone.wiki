# Visualizing and aligning genomic sequences

## 1. What do genomic sequences look like on my computer?

A genomic sequence could be a gene, a protein or a non-coding element (like a regulatory region) - any sequence that has been extracted from a genome!

These DNA sequences are often saved as a text file that can have multiple formats - the most common format for evolutionary analyses is: <br>

### FASTA

The FASTA format is made up of two elements:
* header: a line at the beginning of the sequence that tells you information about it. The header is formed by the symbol `>` followed by a line of text.
* sequence: the actual sequence of nucleotides or amino acids that make up that gene, protein, or non-coding element. The sequence starts on the line immediately below, and usually there's a line break every 60-80 characters. 

```
>XM_019925131.2:314-2584 PREDICTED: Tursiops truncatus forkhead box P2 (FOXP2), mRNA
ATGATGCAGGAATCTGCGACAGAGACAATAAGCAACAGTTCAATGAATCAAAATGGAATGAGCACTCTAA
GCAGCCAATTAGATGCTGGCAGCAGAGATGGAAGATCAAGTGGTGACACCAGCTCTGAAGTAAGCACAGT
```

## 2. Visualizing genomic sequences

## 3. Building multi-species alignments

### PHYLIP  

In the PHYLIP format, the first line is always made up of two numbers: the first number tells you how many sequences are in that file, and the second number says how many characters your alignment has (i.e., how long it is)

```
3 141
Ttru_FOXP2
ATGATGCAGGAATCTGCGACAGAGACAATAAGCAACAGTTCAATGAATCAAAATGGAATGAGCACTCTAA
GCAGCCAATTAGATGCTGGCAGCAGAGATGGAAGATCAAGTGGTGACACCAGCTCTGAAGTAAGCACAGT
Dleu_FOXP2
ATGATGCAGGAATCTGCGACAGAGACAATAAGCAACAGTTCAATGAATCAAAATGGAATGAGCACTCTAA
GCAGCCAATTAGATGCTGGCAGCAGAGATGGAAGATCAAGTGGTGACACCAGCTCTGAAGTAAGCACAGT
Mmon_FOXP2
ATGATGCAGGAATCTGCGACAGAGACAATAAGCAACAGTTCAATGAATCAAAATGGAATGAGCACTCTAA
GCAGCCAATTAGATGCTGGCAGCAGAGATGGAAGATCAAGTGGTGACACCAGCTCTGAAGTAAGCACAGT
```