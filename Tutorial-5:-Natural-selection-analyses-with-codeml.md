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
In molecular evolution (= for genes, proteins etc) one of the most popular ways is using the **omega ratio**, or *ω*.

See the infographic below for a brief explanation about the **ω ratio** and read [these slides](https://drive.google.com/file/d/1ncnQr0jN3sovM9SUYjGnSPND9xjAoe4N/view?usp=sharing) for more details.

![Screenshot 2024-07-17 at 10 36 19 PM](https://github.com/user-attachments/assets/ca800bb4-6c67-457c-8222-27b043c4797f)

## 🌺 What is codeml?

* **Codeml** is a program that allows you to run evolutionary models - more specifically, models of codon and amino acid substitution. 
* Codeml models use the **ω ratio** to estimate how codon or protein sequences changed through time, and across different lineages of living beings.

**What can we do with codeml?** <br> 
We can use codeml for basically 2 things: hypothesis-testing or model fitting.
* **On hypothesis testing**, we usually have an alternative hypothesis (a possible explanation to the patterns you saw on the data) and a null hypothesis (what would happen if your explanation is not true). We use codeml's models to ask: does the data allow me to reject the null? 
* **On model fitting**, we don't have a preexisting hypothesis and we are just trying to learn more about what happened. So we use codeml's models to ask: what does the data (=sequences + trees) tell us about the evolutionary process?

OBS: when we get support to our alternative hypothesis, we can also use codeml to find more detail about which specific parts of the gene are evolving in a particular way.

> [!TIP]
> Codeml is part of a program package called **PAML**, that has other cool programs. <br>
> You can learn more about it [here](http://abacus.gene.ucl.ac.uk/software/paml.html), or reading the [PAML Manual](http://abacus.gene.ucl.ac.uk/software/pamlDOC.pdf). <br>
> If you prefer an easier to read introduction to PAML, check out this [Beginner's Guide on the Use of PAML to Detect Positive Selection](https://academic.oup.com/mbe/article/40/4/msad041/7140562)

## 🌺 Running codeml on command-line

Before everything, let's access our your account on our lab's server (check out the instructions [here](https://github.com/leticiamagpali/vocal-learning-project/wiki/Tutorial-2:-Working-on-a-server))

### 🍂 Creating a codon alignment 
To run codeml, we will need a codon alignment and a codon tree. <br>
To generate a codon alignment, we will take our **FOXP2 nucleotide alignment** that we generated with MAFFT (on [Tutorial 3](https://github.com/leticiamagpali/vocal-learning-project/wiki/Tutorial-3:-Visualizing-and-aligning-genomic-sequences)) and run it through PRANK. So let's do this!
* Activate the prank environment with `source activate prank`
* Run the following command on prank: 
 ```bash
prank -d=input_dna.fasta -o=output_codon -codon -F
```
Remember to replace:
* `input_dna.fasta` with the name or pathway to your nucleotide alignment
*  `output_codon` with the name you wish to give your output file. Just make sure the name ends with `.phy`!

Here's a real example of how this command would look like: 
 ```bash
prank -d=FOXP2_nuc_aligned.fasta -o=FOXP2_codon_aligned.fasta -codon -F
```

### 🍂 Creating a codon tree
 

### 🍂 Preparing your input files
* Create a master folder for all your codeml analyses, using `mkdir codeml` (you can replace "codeml" with the name you prefer for your folder) 
* Create a folder for your codeml run. This folder will be named after the model you are running! 
    * We will start will model M0, so create your folder using `mkdir codeml_M0`
* Now navigate your server folders and find your **codon alignment** and **codon tree** for the FOXP2 gene. 

> [!WARNING]
> It is very important that you use a codon alignment and a codon tree. _If you have a DNA or a protein alignment, codeml will not run!_

### 🍂 Writing the control file

### 🍂 Running codeml
* Activate the paml environment using `source activate paml`
* Run codeml using the command:
```bash
codeml control_file.ctl
# Replace control_file.ctl with the name of your control file!
```
