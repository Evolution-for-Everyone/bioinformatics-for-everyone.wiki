## Learning goals
* [Why align sequences](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-4.-Building-sequence-alignments#1-why-align-sequences)
* [Aligning with MAFFT](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-4.-Building-sequence-alignments#2-aligning-with-mafft)
* [Aligning with PRANK](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-4.-Building-sequence-alignments#3-aligning-with-prank)
* [Visualizing alignments](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-4.-Building-sequence-alignments#4-visualizing-alignments)

## 1. Why align sequences?

Once we have extracted the gene sequences from NCBI, we need to align them. <br>

> [!IMPORTANT] 
> But what does aligning mean? <br>
> Basically, we will line up the similar parts of a sequence across the different species, and this will allow us to compare them. <br>
> In an alignment, each position (each letter) is considered as descended from a common ancestral sequence.

🍄 There are many different software to build multi-species alignments. Here we are going to learn about two very popular ones: [MAFFT](https://mafft.cbrc.jp/alignment/server/) and [PRANK](http://wasabiapp.org/software/prank/#Translated_alignment_and_codon_alignment)

MAFFT is available online and in command-line version, and we will learn how to use both of them! <br>
Then, we will also learn how to use PRANK on command line.

## 2. Aligning with MAFFT

### 🍄 Using MAFFT online 

1. Access the MAFFT online server website: https://mafft.cbrc.jp/alignment/server/
2. Copy and paste your entire sequence file into the white box or upload it from your computer folder using the `Chose file` button.
3. Select your output formatting options:

<img src="https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/52a2f08b-faf7-437c-886a-34fb99d7f541" width="800">

4. Select the aligning strategy + other advanced options:
* Since we are going to work with relatively small datasets (less than 200 sequences), the strategies E-INS-i, L-INS-i or G-INS-i should work.
* When we don't know much about the data, or we are working with a lot of different genes, we usually select the default options, that should work well for almost everything.

<img src="https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/99adeb94-3f56-4975-a46f-2df638b31f02" width="1000">

5. Hit submit!

6. Once the alignment is done, you should get a results page with a button at the top that says `FASTA`. <br>
Hit that button to download the alignment in FASTA format, and **save it in your `tutorial 3` folder with a meaningful name.** 
* for example, `FOXP2_nuc_aligned_mafft.fasta` 

***

### 🍄 Using MAFFT on command line

1. Go on your terminal, and log in to your server user (Awarnach, Alliance or other)
2. Navigate to your Tutorial 3 folder, and then to the subfolder where your FOXP2 sequences are stored:
```bash
cd tutorial_3/ncbi_dataset/data/
```
3. Make a copy of your sequence files (`cds.fna`, `rna.fna`, `protein.faa`) from the Tutorial 3 folder to the Tutorial 4 folder: 
```bash
cp cds.fna cds_headers.fna protein.faa rna.fna ../../../tutorial_4/
```
4. Navigate to your Tutorial 4 folder and list the items to check if your files were successfully copied:
```bash
cd ../../../tutorial_4
ls
```
You should now see the following files inside your folder: `cds.fna  protein.faa  rna.fna`

5. (For Awarnach Users only) Activate the conda environment where MAFFT is installed by entering:
_Very important! Without this, MAFFT won't work!_ 
```bash 
source activate mafft
``` 
6. Let's run MAFFT! 
For that, we will build a command with this format: 
```bash
mafft --options [input] > [output]`
```
🐞 **Let's break down the command:**
* `--options`: all possible settings you can choose for MAFFT (see a full list [here](https://mafft.cbrc.jp/alignment/software/manual/manual.html))
* `input`: the name or path to your unaligned sequence file
* `output`: the name or path to your output file (i.e., your alignment when it's ready)

Here's an example of a real MAFFT command that you can copy and paste to align your sequence: <br>
```bash
mafft --nuc --globalpair --maxiterate 1000 --inputorder cds.fna > FOXP2_nuc_aligned_mafft.fasta
```

`cds.fna` is your **unaligned** sequence downloaded from NCBI. <br>
`FOXP2_nuc_aligned_mafft.fasta` is the name I chose for my output, but you can choose any name (just make sure it ends with `.fasta`)

🐞 _If you want to build your own custom command:_

7. Go to the [MAFFT manual](https://mafft.cbrc.jp/alignment/software/manual/manual.html) and find out what are the options I set up in my MAFFT command above, and what they mean.

8. Choose your own options, like you did on the online version, and build your own MAFFT command.

9. Run your command on the terminal and watch the magic happen!

## 3. Aligning with PRANK

### 🍄 Using PRANK on command line

1. On your terminal, make sure you're logged in on our lab's server
2. Activate the PRANK environment by typing: `source activate prank`
3. Run PRANK by typing a command with this format (with the necessary changes for your data): 

```bash
prank -d=[input] -o=[output] -F` 
```
🐞 Let's break down this command:
* `-d`: stands for data, so this is where you will type the path or name to your input file
* `-o`: stands for output, so here you will type the name/path to your output file 
* `-F` is an option recommended by the manual, to make sure that gaps and insertions are not ignored

4. Visualize your alignment on the terminal using the `cat` command.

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

## 5. Editing alignments

```bash
## Removing stop codons of an alignment

seqkit mutate -i -p "TAA|TAG|TGA" -r "" alignment.fasta > alignment_no_stops.fasta
```