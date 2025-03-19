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

We will practice both ways!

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

Simply put, there's a difference between getting _any data set_ and getting **a good data set you can actually work on**. <br>
To get a simple data set just for practice and learning, you can absolutely use the steps I described above. <br>
But to do real life analysis like what you'll learn in tutorial 5, you need a set of coding sequences. And unfortunately, getting it is not that simple because NCBI hasn't built an option for that yet in their platform. <br>

### 🍄 Downloading sequences using command-line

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

## 3. Building multi-species alignments
Once we have extracted the gene sequences from NCBI, we need to align them. <br>

> [!IMPORTANT] 
> But what does aligning mean? <br>
> Basically, we will line up the similar parts of a sequence across the different species, and this will allow us to compare them. <br>
> In an alignment, each position (each letter) is considered as descended from a common ancestral sequence.

🍄 There are many different software to build multi-species alignments. Here we are going to learn about two very popular ones: [MAFFT](https://mafft.cbrc.jp/alignment/server/) and [PRANK](http://wasabiapp.org/software/prank/#Translated_alignment_and_codon_alignment)

MAFFT is available online and in command-line version, and we will learn how to use both of them! <br>
Then, we will also learn how to use PRANK on command line.

### 🍄 Using MAFFT online 

1. Access the MAFFT online server website: https://mafft.cbrc.jp/alignment/server/
2. Copy and paste your entire sequence file into the white box or upload it from your computer folder using the `Chose file` button.
3. Select your output formatting options:

![Screenshot 2024-05-22 at 10 47 52 PM](https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/52a2f08b-faf7-437c-886a-34fb99d7f541)

4. Select the aligning strategy + other advanced options:
* Since we are going to work with relatively small datasets (less than 200 sequences), the strategies E-INS-i, L-INS-i or G-INS-i should work.
* When we don't know much about the data, or we are working with a lot of different genes, we usually select the default options, that should work well for almost everything.

![Screenshot 2024-05-22 at 10 50 52 PM](https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/99adeb94-3f56-4975-a46f-2df638b31f02)

5. Hit submit!

6. Once the alignment is done, you should get a results page with a button at the top that says `FASTA`. <br>
Hit that button to download the alignment in FASTA format, and **save it in your `tutorial 3` folder with a meaningful name.** 
* for example, `FOXP2_nuc_aligned_mafft.fasta` 

***

### 🍄 Using MAFFT on command line

1. Go on your terminal, and log in on our lab's server
2. Navigate to your Tutorial 3 folder using `cd`
3. Activate the conda environment where MAFFT is installed by entering: 
```bash 
source activate mafft
``` 
_Very important! Without this, MAFFT won't work!_

4. Let's run MAFFT! 
For that, we will build a command with this format: `mafft --options [input] > [output]` <br>

🐞 **Let's break down the command:**
* `--options`: all possible settings you can choose for MAFFT (see a full list [here](https://mafft.cbrc.jp/alignment/software/manual/manual.html))
* `input`: the name or path to your unaligned sequence file
* `output`: the name or path to your output file (i.e., your alignment when it's ready)

Here's an example of a real MAFFT command that you can copy and paste to align your sequence: <br>
```
mafft --nuc --globalpair --maxiterate 1000 --inputorder FOXP2_mammals.fasta > FOXP2_nuc_aligned_mafft.fasta
```

`FOXP2_mammals.fasta` is your **unaligned** sequence downloaded from NCBI. <br>
`FOXP2_nuc_aligned_mafft.fasta` is the name I chose for my output, but you can choose any name (just make sure it ends with `.fasta`)

🍄 _If you want to build your own custom command:_

5. Go to the [MAFFT manual](https://mafft.cbrc.jp/alignment/software/manual/manual.html) and find out what are the options I set up in my MAFFT command above, and what they mean.

6. Choose your own options to build an alignment, like you did on the online version, and build your own MAFFT command.

7. Run your command on the terminal and watch the magic happen!



### 🍄 Using PRANK on command line

1. On your terminal, make sure you're logged in on our lab's server
2. Activate the PRANK environment by typing: `source activate prank`
3. Run PRANK by typing a command like this one: `prank -d=input_file.fasta -o=output_file.fasta -F` 
(with the necessary changes for your data)

Let's break down this command:
* `-d`: stands for data, so this is where you will type the path or name to your input file
* `-o`: stands for output, so here you will type the name/path to your output file 
* `-F` is an option recommended by the manual, to make sure that gaps and insertions are not ignored

4. Visualize your alignment on the terminal using the `cat alignment_name.fasta` command.

## 4. Visualizing alignments

* There are many cool software where we can visualize and edit multi-species alignments. <br>
You can find a list of the most popular ones [here](https://en.wikipedia.org/wiki/List_of_alignment_visualization_software)
* Most visualizing software have similar options, so there's not really one that's way better - feel free to choose the one that best suits your preferences 🌸
* My favourite one is [Aliview](https://ormbunkar.se/aliview/), so on this tutorial we will learn how to set it up and use Aliview for visualizing alignments

### 🍄 Using Aliview to visualize alignments
1. Download Aliview from this page: https://ormbunkar.se/aliview/#DOWNLOAD <br>
Don't forget to select the appropriate download link to your operating system and version
2. After initializing Aliview, go to the top menu and select `File > Open file` and navigate to the alignment you want to open. <br>
You will see something like this:


