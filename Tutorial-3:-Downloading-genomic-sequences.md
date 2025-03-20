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

In our **Molecular evolution starter pack** tutorials, we will analyze the coding sequences of the **FOXP2 gene**. 
* Our goal is to investigate how FOXP2 evolved between mammals that are capable of vocal learning (like us!). 
* For that, first we need to obtain **our data set**: a collection of FOXP2 sequences for different mammal species. 
* We will download these sequences from **[NCBI](https://www.ncbi.nlm.nih.gov/)**, one of the most widely used genomic databases.

🐞 To download our FOXP2 sequences, we need to know the **names of the species** and the **accession numbers** of each sequence. <br>
_(Accession numbers are how NCBI keeps track of each sequence in their database, each individual sequence has one)_ <br>
Our data set will include the following species:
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

> [!IMPORTANT] 
> Ok, so how do we download these sequences from NCBI into our computer, so we can work with them? <br> 
> There are two main ways: 
> * using a graphic interface on their website or 
> * the command-line prompt on your terminal. 

We will start nice and easy, with the graphic interface. <br>
Then, we will learn about the command-line version, which is **essential** if you are interested in working with coding sequences.

### 🍄 Downloading sequences from NCBI Nucleotide
1. Go to the NCBI Nucleotide website: https://www.ncbi.nlm.nih.gov/nucleotide
2. Search for FOXP2 on the top search bar
3. Access the new **Orthologs** visualizing tool (it's way easier to search!)
<img src="https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/91b11fcc-f0e5-454f-961b-c78467fcb74b" width="800">
 
4. Use the option **Search the Taxonomy Tree** to filter for the group you are interested in (in this case, Placental mammals should work). <br>
Then, select the species you want to download by clicking on the empty white box beside their names. <br>
Finally, click on `Download > RefSeq Transcripts (FASTA) > One sequence per gene` to get a FASTA file containing all your sequences of interest.

<img src="https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/2e40e2e8-dc9f-487e-85fa-eeebedd158c6" width="800">

5. Your downloaded sequence file should have a name like: `FOXP2_refseq_transcript.fasta`. Save it in the `tutorial_3` folder on your computer. 

---
### 🍄 Pause for a deep breath

Brace yourself: take a deep breath, because things will get a little more complicated - but it's nothing you can't master with practice!

<img src="https://github.com/user-attachments/assets/7f2c1553-314d-478b-9b30-3ff36d9df453" width="300">

---

### 🍄 Downloading sequences using command-line

We will now learn how to download genomic sequences using command-line. <br>
This is currently the best way to download a set of **coding sequences**, which you can analyze in codon models such as **codeml**.

This part of the tutorial was adapted from NCBI's own tutorial: [Get one protein per gene from a set of orthologs](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/tutorials/ortholog-get-one-isoform/). Feel free to check it out for more details!

⒈ Access our lab server, Awarnach (for a reminder, please check Tutorial 2)

⒉ Activate the environment where `ncbi_datasets` is installed by running:
```bash
source activate ncbi_datasets
```
⒊ Navigate to your `tutorial_3` folder using `cd` followed the pathway to the folder, like this:
```bash
(ncbi_datasets) leticiamagpali@awarnach:~/bioinfo4everyone$ cd tutorials_2025/tutorial_3/
(ncbi_datasets) leticiamagpali@awarnach:~/bioinfo4everyone/tutorials_2025/tutorial_3$
```
> [!NOTE]
> **Pause to explain the next steps** <br>
> * Because many genes undergo alternative splicing, they have multiple transcript variants (mRNA isoforms). 
> * They all come from the same gene, but their coding sequences and sizes can be different.
> * In most comparative genomic studies, we only need one sequence per gene - so it's our job to "choose" the most representative transcript to include in our data set.
> * The overall convention is to select the longest transcript, which will most likely contain the entire coding sequence of that gene.

🐞 We will now learn **how to download only the longest transcript** of FOXP2 for each species! <br>
For each step below, just copy and paste the commands on your terminal (_but make sure to read and understand what they are doing_) <br>

This part can be challenging for beginners, so every step you complete you will unlock a celebratory cat GIF. **YOU GOT THIS!!**

<img src="https://github.com/user-attachments/assets/a5450877-37d5-4e5c-ace8-7ca774857788" width="300">

⒋ We will recover metadata information (such as sequence size!) about the FOXP2 sequences we are interested in. <br>
For that, we take the accession numbers of our sequences and use them as input in the `ncbi_datasets` command below. <br> 
The output of this command is a `json` file, `foxp2_orthologs.jsonl`, that we will use as input in the next command.

```bash
datasets summary gene accession \
NM_014491.4 XM_063813769.1 NM_001205569.3 XM_019925131.2 XM_049715204.1 XM_032401732.1 XM_038439870.1 XM_023760067.1 XM_023544567.1 XM_004382567.2 \
--report product --as-json-lines > foxp2_orthologs.jsonl
```

<details>

<summary>🐱 Well done! Click to unlock celebratory cat #1</summary>

<img src="https://i.pinimg.com/originals/61/79/3d/61793d8588130c2ea05abb955326c5d3.gif" width="200">

</details>

⒌ With this command, we will make a table that will show all the relevant information about our sequences, including gene name (`symbol`), the species (`tax-name`) and size of the sequence (`transcript-length`). <br>
The output of this command is a `tsv` file, `transcript_protein.tsv`, that we will use as input in the next command.
```bash
dataformat tsv gene-product \
--inputfile foxp2_orthologs.jsonl \
--fields gene-id,tax-name,symbol,transcript-accession,transcript-length,transcript-protein-accession,transcript-protein-length > transcript_protein.tsv
```

<details>

<summary>🐱 Great work! Click to unlock celebratory cat #2</summary>

<img src="https://i.pinimg.com/originals/e1/c6/82/e1c6829221cf788ca7384af54b9b94ee.gif" width="300">

</details>

⒍ Now we will use a `bash` script to locate the longest FOXP2 transcripts of each species and save their accession numbers into a list. <br> 
_(don't get scared! In front of each line, you will find a comment - starting with `#` explaining what it does)_

```bash
tail -n +2 transcript_protein.tsv | \    # removes the first line (header) from the file `transcript_protein.tsv` and passes the rest to the next command.
cut -f1 | \                              # extracts the first column from the file, that contains gene IDs
sort -u | \                              # sorts the gene IDs alphabetically and removes duplicates, so each gene ID appears only once.

while read GENE_IDS; do                  # starts a loop that reads each unique gene ID one by one into the variable GENE_IDS                                         

        LONGEST=$(grep -w "^$GENE_IDS" transcript_protein.tsv | \ 
                                         # searches for lines where the first column matches the gene ID. 
                                         # -w ensures an exact word match, 
                                         # ^$GENE_IDS ensures it matches at the beginning of the line.

	sort -t$'\t' -nr -k7 | \         # Sorts the filtered lines numerically (-n), 
                                         # in descending order (-r), based on column 7 (which shows the protein length!) 
                                         # -t$'\t' specifies that the separator is a tab (\t)   
                                      
	head -n1 | \                     # selects the top row (the transcript with the longest protein sequence)
	cut -f4,6 | \                    # Extracts column 4 (transcript ID) and column 6 (protein ID)
	tr '\t' '\n');                   # Converts the tab-separated values into newline-separated values, making them easier to store.

	printf "$LONGEST\n" >> longest.list; 
                                         # Adds (>>) the transcript ID and protein ID of the longest transcript 
                                         # for the current gene to a file called longest.list
done
````

<details>

<summary>🐱 Almost there! Click to unlock celebratory cat #3</summary>

<img src="https://i.pinimg.com/originals/40/45/1e/40451ec95d906f7c739cf21038dca0b6.gif" width="300">

</details>

⒎ Finally, it's time to download the longest transcripts (AKA your data set)! <br>
The code below will take the list of longest transcripts (longest.list) and search the NCBI database for them! <br>
The results will come out as a `zip` file called `longest.zip`.

```bash
datasets download gene accession \
--inputfile longest.list \
--fasta-filter-file longest.list \
--filename longest.zip
```
 Now it's time to look at our downloaded sequences! For that, let's unzip 