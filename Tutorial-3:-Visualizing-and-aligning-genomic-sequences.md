## Learning goals
* [What do genomic sequences look like on my computer?](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-3:-Visualizing-and-aligning-genomic-sequences#1-what-do-genomic-sequences-look-like-on-my-computer)
* [Downloading genomic sequences](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-3:-Visualizing-and-aligning-genomic-sequences#2-downloading-genomic-sequences)
* [Building multispecies alignments](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-3:-Visualizing-and-aligning-genomic-sequences#3-building-multi-species-alignments)
* [Using MAFFT online](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-3:-Visualizing-and-aligning-genomic-sequences#-using-mafft-online)
* [Using MAFFT on command line](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-3:-Visualizing-and-aligning-genomic-sequences#-using-mafft-on-command-line)
* [Using PRANK on command line](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-3:-Visualizing-and-aligning-genomic-sequences#-using-prank-on-command-line)
* [Visualizing alignments](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-3:-Visualizing-and-aligning-genomic-sequences#4-visualizing-alignments)

## 1. What do genomic sequences look like on my computer?

A genomic sequence is any sequence that has been extracted from a genome. <br>
🐞 It could be a gene, a protein or a non-coding element (like a regulatory region)

These DNA sequences are often saved as a text file that can have multiple formats - the most common format for evolutionary analyses is **FASTA** <br>

> [!IMPORTANT] 
> A FASTA file is made up of two elements:
> * header: a line at the beginning of the sequence that tells you information about it. The header is formed by the symbol `>` followed by a > line of text.
> * sequence: the actual sequence of nucleotides or amino acids that make up that gene, protein, or non-coding element. The sequence starts on > the line immediately below, and usually there's a line break every 60-80 characters. 
> ```
> >XM_019925131.2:314-2584 PREDICTED: Tursiops truncatus forkhead box P2 (FOXP2), mRNA`
> ATGATGCAGGAATCTGCGACAGAGACAATAAGCAACAGTTCAATGAATCAAAATGGAATGAGCACTCTAA`
> GCAGCCAATTAGATGCTGGCAGCAGAGATGGAAGATCAAGTGGTGACACCAGCTCTGAAGTAAGCACAGT`
> ```

## 2. Downloading genomic sequences
Throughout our tutorials, we will analyze the coding sequences of the **FOXP2 gene**, and investigate how this gene evolved between mammals that are capable of vocal learning (like us!). <br>
We will download the coding sequences of FOXP2 from the most widely used database of genomic sequences: **[NCBI](https://www.ncbi.nlm.nih.gov/)**. <br>

🐞 To download our FOXP2 sequences, we need to know the names of the species and the accession numbers of each sequence. 
* Human (_Homo sapiens_) | NM_014491.4
* Chimpanzee (_Pan troglodytes_) | XM_063813769.1
* Cow (_Bos taurus_) | NM_001205569.3
* Bottlenose dolphin (_Tursiops truncatus_) | XM_019925131.2
* Killer whale (_Orcinus orca_) | XM_049715204.1
* Harbor Seal (_Phoca vitulina_) | XM_032401732.1
* Dog (_Canis lupus familiaris_) | XM_038439870.1
* Little brown bat (_Myotis lucifugus_) | XM_023760067.1
* African elephant (_Loxodonta africana_) | XM_023544567.1
* Manatee (_Trichechus manatus latirostris_) | XM_004382567.2

🐞 There are two main ways of downloading gene sequences from NCBI: 
* using a graphic interface on their website or 
* the command-line prompt on your terminal. <br>

We will start nice and easy, with the graphic interface. <br>
To learn about the command-line version (which is important if you are interested in working with coding sequences), follow tutorial 3.1.

### 🍄 Downloading sequences from NCBI Nucleotide
1. Go to the NCBI Nucleotide website: https://www.ncbi.nlm.nih.gov/nucleotide
2. Search for FOXP2 on the search bar
3. Access the new Orthologs visualizing tool (it's way easier to search!)

![Screenshot 2024-05-22 at 12 43 47 AM](https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/91b11fcc-f0e5-454f-961b-c78467fcb74b)
 
4. Use the search bar or the sliding menu to locate the group you are interested in (in this case, Placental mammals should work). <br>
Then, select the species you want to download by clicking on the empty box beside their names. <br>
Finally, click on `Download > RefSeq Transcripts (FASTA) > One sequence per gene` to get a FASTA file containing all your sequences of interest.

![Screenshot 2024-05-22 at 12 50 07 AM](https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/2e40e2e8-dc9f-487e-85fa-eeebedd158c6)

5. Save the sequence file in the `tutorial_3` folder on your computer.

6. Rename the file to something specific that makes sense to you, such as: `FOXP2_mammals.fasta`

### Pause for a deep breath

Brace yourself: take a deep breath, because things will get a little more complicated - but it's nothing you can't master with practice! <br>
<img src="https://pin.it/4GwI8Oz31" width="100">


### 🍄 Downloading sequences using command-line

We will now learn how to download genomic sequences using command-line. This is currently the best way to download a set of 

https://www.ncbi.nlm.nih.gov/datasets/docs/v2/tutorials/ortholog-get-one-isoform/

1. Access the lab server (for a reminder, please check this tutorial)

2. Activate the environment where `ncbi_datasets` is installed by running:
```bash
source activate ncbi_datasets
```
3. Navigate to your `tutorial_3` folder using `cd` followed the pathway to the folder, like this:
```bash
(ncbi_datasets) leticiamagpali@awarnach:~/bioinfo4everyone$ cd tutorials_2025/tutorial_3/
(ncbi_datasets) leticiamagpali@awarnach:~/bioinfo4everyone/tutorials_2025/tutorial_3$
```

4. 
```bash
datasets summary gene accession NM_014491.4 XM_063813769.1 NM_001205569.3 XM_019925131.2 XM_049715204.1 XM_032401732.1 XM_038439870.1 XM_023760067.1 XM_023544567.1 XM_004382567.2 --report product --as-json-lines > foxp2_orthologs.jsonl
```

5. 
```bash
dataformat tsv gene-product \
--inputfile foxp2_orthologs.jsonl \
--fields gene-id,tax-name,symbol,transcript-accession,transcript-length,transcript-protein-accession,transcript-protein-length > transcript_protein.tsv
```

6. 
```bash
tail -n +2 transcript_protein.tsv | \
cut -f1 | \
sort -u | \
while read GENE_IDS; do
	LONGEST=$(grep -w "^$GENE_IDS" transcript_protein.tsv | \
	sort -t$'\t' -nr -k7 | \
	head -n1 | \
	cut -f4,6 | \
	tr '\t' '\n'); 
	printf "$LONGEST\n" >> longest.list; 
done
````
7. 
```bash
datasets download gene accession \
--inputfile longest.list \
--fasta-filter-file longest.list \
--filename longest.zip
```
