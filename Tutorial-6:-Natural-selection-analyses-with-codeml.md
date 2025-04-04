## Learning goals
* [What are evolutionary models?](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Natural-selection-analyses-with-codeml#-what-are-evolutionary-models)
* [How do we measure evolution on a sequence](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Natural-selection-analyses-with-codeml#-how-do-we-measure-evolution-on-a-sequence)
* [What is codeml](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Natural-selection-analyses-with-codeml#-what-is-codeml)
* [Running codeml on command-line](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Natural-selection-analyses-with-codeml#-running-codeml-on-command-line)
* [Creating a codon alignment](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Natural-selection-analyses-with-codeml#-creating-a-codon-alignment)
* [Creating a codon tree](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Natural-selection-analyses-with-codeml#-creating-a-codon-tree)
* [Preparing your input files](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Natural-selection-analyses-with-codeml#-preparing-your-input-files)
* [Writing the control file](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Natural-selection-analyses-with-codeml#-writing-the-control-file)
* [Running codeml](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Natural-selection-analyses-with-codeml#-running-codeml)

## 🌺 What are evolutionary models?
On the previous tutorials, we learned how to:
* extract genomic sequences from online databases
* make sequence alignments 
* and estimate gene trees

Now, we are going to use our sequence alignments and gene trees as input for an evolutionary model, on a program called codeml. <br>

> [!IMPORTANT]
> **A model is a representation of a process** - in our case, the evolutionary process! <br>
> The models on codeml, in particular, are mathematical representations of how a genomic sequence evolved.

### **🍂 Why are evolutionary models important?**

We use evolutionary models to ask questions and test hypothesis about how a genomic sequence changed through time. <br>
Here are some examples of questions we can investigate: 
* Did brain genes evolve differently in humans than other animals?
* What genes are evolving faster in our genome?
* What genes/non-coding sequences are behind the adaptations of marine mammals?


## 🌺 How do we measure evolution on a sequence?
There are many ways of representing evolution mathematically in a model. <br>
In molecular evolution (= for genes, proteins etc) one of the most popular ways is using the **omega ratio**, or *ω*. <br>
> [!IMPORTANT]
> **ω** is a measurement of natural selection acting on a sequence. It tells you how strong and in what direction natural selection is acting.

See the infographic below for a brief explanation about the **ω ratio** and read [these slides](https://drive.google.com/file/d/1ncnQr0jN3sovM9SUYjGnSPND9xjAoe4N/view?usp=sharing) for more details.

![Screenshot 2024-07-17 at 10 36 19 PM](https://github.com/user-attachments/assets/ca800bb4-6c67-457c-8222-27b043c4797f)

## 🌺 What is codeml?

* **Codeml** is a program that allows you to run evolutionary models - more specifically, models of codon and amino acid substitution. 
* Codeml models use the **ω ratio** to estimate how codon or protein sequences changed through time, and across different lineages of living beings.

### **🍂 What can we do with codeml?** <br> 
We can use codeml for basically 2 things: hypothesis-testing or model fitting.
* **On hypothesis testing**, we usually have an alternative hypothesis (a possible explanation to the patterns you saw on the data) and a null hypothesis (what would happen if your explanation is not true). We use codeml's models to ask: does the data allow me to reject the null? 
* **On model fitting**, we don't have a preexisting hypothesis and we are just trying to learn more about what happened. So we use codeml's models to ask: what does the data (=sequences + trees) tell us about the evolutionary process?

OBS: when we get support to our alternative hypothesis, we can also use codeml to find more detail about which specific parts of the gene are evolving in a particular way.

> [!TIP]
> Codeml is part of a program package called **PAML**, that has other cool programs. <br>
> You can learn more about it [here](http://abacus.gene.ucl.ac.uk/software/paml.html), or consulting the [PAML Manual](http://abacus.gene.ucl.ac.uk/software/pamlDOC.pdf). <br>
> Recommended readings to learn more about PAML/codeml, ranked from beginner's level to advanced:
> * [Beginner's Guide on the Use of PAML to Detect Positive Selection](https://academic.oup.com/mbe/article/40/4/msad041/7140562)
> * [Adaptive Molecular Evolution: Detection Methods](http://awarnach.mathstat.dal.ca/~joeb/PAML_lab/resources/00171.PUBLISHED.pdf)
> * [Detecting the Signatures of Adaptive Evolution in Protein-Coding Genes](https://drive.google.com/file/d/1QYjR8H_bx5qI_9T0sdX-jId0VU1NRqt2/view?usp=sharing)
> * [Inference of Episodic Changes in Natural Selection Acting on Protein Coding Sequences via CODEML](https://drive.google.com/file/d/1F9_Ig2p5dEE6MLiLWp5hPxxHIrrCgRZh/view?usp=sharing)

### **🍂 What types of models does codeml have?** <br> 
Codeml has three types of models: branch models, site models and branch-site models.
* **Branch models** allow ω to vary only among branches. We used them to find out if some lineages (branches) in a phylogenetic tree evolved differently from others. <br> 
For example: _I wonder if whales evolved differently from other mammals..._
* **Site models** allow ω to vary only among codons (sites). We can use them to ask if a few sites in a sequence evolved differently from the rest, or under positive selection. <br>
For example: _I want to find what codons in this virus DNA are evolving faster so I can understand how the virus is adapting to the vaccine_
* **Branch-site models** allow ω to vary among branches AND sites. We can use them to ask if some particular sites on specific branches evolved differently, or under positive selection. <br>
For example: _I found out that whales ARE evolving differently from other mammals! But I wonder what sites are evolving faster in these whale genes?_


## 🌺 Running codeml on command-line

Before everything, let's access our your account on the lab's server (check out the instructions [here](https://github.com/leticiamagpali/vocal-learning-project/wiki/Tutorial-2:-Working-on-a-server)) <br>
Now to run codeml, first we will need a codon alignment and a codon tree. So let's do that! <br>

### 🍂 Creating a codon alignment 
To generate a codon alignment, we will take our **FOXP2 nucleotide alignment** that we generated with MAFFT (on [Tutorial 3](https://github.com/leticiamagpali/vocal-learning-project/wiki/Tutorial-3:-Visualizing-and-aligning-genomic-sequences)) and run it through PRANK. So let's do this!
* Activate the prank environment with `source activate prank`
* Run the following command on prank: 
 ```bash
prank -d=[input] -o=[output] -codon -F
```
Remember to replace:
* `input` with the name or pathway to your nucleotide alignment
*  `output` with the name you wish to give your output file (no extension needed)

Here's a real example of how this command would look like: 
 ```bash
prank -d=FOXP2_nuc_aligned.fasta -o=FOXP2_codon_aligned.fasta -codon -F
```
**Converting alignment format** \
Codeml requires a specific format (called "the paml" format) that is basically a modified phylip. To convert your codon alignment to paml format, you can use prank with the `convert` option:

```bash
prank -convert -d=alignment_codon.fas -f=paml -o=output_file_name -keep
```

### 🍂 Creating a codon tree
Now that we have a codon alignment, we can run it through IQtree to generate a codon tree! Let's do that on the server:
* Activate the IQTree environment with `source activate iqtree`
* Run IQtree with the command:
   * Note that, on the sequence type or `st` option, we will write **codon**!
```bash
iqtree -s sequence_alignment -st codon -m MFP -pre output_file_prefix -nt AUTO

# Replace sequence_alignment with the name of your codon alignment!
# and output_file_prefix with the name you wish to give your output files (no extension needed here)
```
For more details on running IQtree, visit our [Tutorial 4](https://github.com/leticiamagpali/vocal-learning-project/wiki/Tutorial-4:-Estimating-gene-trees-using-IQTree).

### 🍂 Preparing your input files
* Create a master folder for all your codeml analyses, using `mkdir codeml` (you can replace "codeml" with the name you prefer for your folder) 
* Create a folder for your codeml run. This folder will be named after the model you are running! 
    * We will start will model M0, so create your folder using `mkdir codeml_M0`
* Now navigate your server folders and find your **codon alignment** and **codon tree** for the FOXP2 gene. 

> [!WARNING]
> It is very important that you use a codon alignment and a codon tree. <br>
> _If you have a DNA or a protein alignment, codeml will not run!_

* Use the `mv` command to transfer these files into your `codeml_M0` folder, like in the template below:
```bash
mv path/to/file/you/want/to/move path/to/destination
# modify this according to your paths!
```

### 🍂 Writing the control file
We're almost there! Now we just need to write the codeml control file 😄

> [!TIP]
> The control file is a text document where we write all our custom options for codeml. <br>
> This file is what tells codeml which models to run (and their parameters), where are the input files, and many other things!

The codeml control file looks like this:
```
seqfile = Mx_aln.phy                    * Path to the alignment file
treefile = Mx_unroot.tree               * Path to the tree file
outfile = out_M0.txt                    * Path to the output file
noisy = 3                               * Display moderate information on the screen
verbose = 1                             * Detailed output file
seqtype = 1                             * Codon data
ndata = 1                               * One gene alignment
icode = 0                               * Universal genetic code
cleandata = 0                           * Do not remove sites with ambiguity data
model = 0                               * One ω for all branches (M0 and site models)
NSsites = 0                             * One ω for all sites (M0 and branch model)
CodonFreq = 2                           * Use F3x4 model
clock = 0                               * Assume no clock
fix_omega = 0                           * Enables option to estimate omega
omega = 0.5                             * Initial omega value
```
* The first column shows the custom options of codeml, and the second column is where we put the values we chose for those options. 
* On the third column, all lines start with a `*`. That is because they are comments! They are not read by codeml, they are just here to remind you what each of the options mean.

I know, it's has a lot of options! But don't be scared - think of them as buttons or dials we can push to fine-tune our models. <br>
In this tutorial, we are going to work only with 5 options. They are:

#### **🍁 The essential options for codeml beginners**:
1. `seqfile` = here is where you write the name or path to your codon alignment
2. `treefile`= and here, the name/path to your codon tree
3. `outfile` = write here the name you wish to give your codeml output file
4. `model`= write here the **branch model** you want to run
5. `NSsites` = and here, the **site model** you want to run
6. `omega` = write here the initial omega value (

Now let's configure our control file for model M0 by changing these 5 options!

#### **🍁 Setting up the control file for the M0 model**

_1). What is the M0 model?_
* The **M0 model** is one of the most basic models in codeml, commonly used as a null hypothesis or to explore data you don't know much about.
* The M0 model is also called "one-ratio", because it calculates **only one ω ratio for all branches and sites on a phylogenetic tree**. In other words, it assumes that all lineages and all codons in their genes are evolving at the same rate (everyone is equal!) <br>
  * ✋ **But, wait...** isn't this assumption kinda unrealistic? I mean what kind of gene would evolve the same for every single species and site on a tree? <br>
  * Well, believe it or not, for some genes this model actually fits pretty well - but also remember: **models are always simplified representations of a process that is usually way more complex in real life**

* M0 can be very useful as a **null hypothesis** - i.e., as a reference to be compared with more complex models and decide if they fit the data better or not.
* Also, by looking at M0's estimate of the ω ratio, we get an idea of how natural selection is acting on that gene, on average (over all sites and lineages). **It's a baseline insight on how that gene is evolving!**

_2). Now let's set up the M0 control file!_
To specify the M0 model, write the following options on your control file:
```
seqfile = name_sequence.phy             * Name or path to the alignment file
treefile = name_tree.tree               * Name or path to the tree file
outfile = out_M0.txt                    * Name or path to the output file
model = 0                               * One ω for all branches (M0 and site models)
NSsites = 0                             * One ω for all sites (M0 and branch model)
omega = 0.5                             * Initial omega value
```

### 🍂 Running codeml
* Activate the paml environment using `source activate paml`
* Run codeml using the command:
```bash
codeml control_file.ctl
# Replace control_file.ctl with the name of your control file!
```
