## Learning goals
* [What are gene trees?](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Estimating-gene-trees-using-IQTree#-iqtree---a-program-to-estimate-phylogenetic-trees)
* [IQtree - a program to estimate phylogenetic trees](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Estimating-gene-trees-using-IQTree#-iqtree---a-program-to-estimate-phylogenetic-trees)
* [Using IQtree web version](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Estimating-gene-trees-using-IQTree#-using-iqtree-web-version)
* [Using IQtree on command line](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Estimating-gene-trees-using-IQTree#-using-iqtree-on-command-line)
* [Visualizing IQtree gene trees](https://github.com/Evolution-for-Everyone/bioinformatics-for-everyone/wiki/Tutorial-5:-Estimating-gene-trees-using-IQTree#-visualizing-iqtree-gene-trees)

## 🌺 What are gene trees?

Gene trees, just like regular phylogenetic trees, represent a hypothesis about the evolution of a particular group of living beings. <br>
However, while phylogenetic trees are usually made using hundreds or thousands of genes, along with phenotypic characters, **gene trees are made from the alignment of only  one gene**. 

> [!NOTE]
> This changes a bit how we interpret a gene tree: it will most likely represent the evolutionary history of that particular gene - which means that sometimes it will disagree with the regular phylogenetic trees, or species trees. <br>

📍Similar to gene trees, we can also use a protein alignment to make protein trees, and a codon alignment to make codon trees.

### **🍄 IQtree - a program to estimate phylogenetic trees**

* One of the most popular and widely used programs to estimate phylogenetic trees is [IQtree](http://www.iqtree.org/). <br>
* We can use IQtree to estimate gene, protein and codon trees, **that will inform us about the evolution of a sequence alignment and be used as input for evolutionary models.** <br> 

📍IQtree has a web version and a command-line version. Let’s learn how use both, by following the steps below:

## 🌺 Using IQtree web version 

1. Access the IQtree web server: http://iqtree.cibiv.univie.ac.at/
2. Read the quick start [IQtree web tutorial ](http://www.iqtree.org/doc/Web-Server-Tutorial)
3. Use the `browse` button to import your **sequence alignment** file from your computer. 
4. Now it’s time to choose your options! For this project, we will select the following: 
* On **Sequence type**, select what type of alignment you have: `DNA` (nucleotides), `codon` or `protein`

![Screenshot 2024-05-30 at 2 38 26 PM](https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/d593f8d0-19ce-45ef-a558-6ff63e3c7c1c)

* On **Substitution model**, we will leave the default option `Auto` - which allows IQtree to automatically select the best-fitting substitution model for your data

![Screenshot 2024-05-30 at 2 35 33 PM](https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/4d434787-df01-4d58-b100-f52aa65c21bf)

* On **Branch Support Model**, we will select `None` for bootstrap analysis and `No` for SH-aLRT branch test
  * these tests are for providing statistical support for the tree topology, but we are only interested in the topology itself, so we won’t need them 😊

![Screenshot 2024-05-30 at 5 27 07 PM](https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/37e356cd-f622-4318-baad-aee479e00283)

5. Type your email at the bottom (if you'd like to get notified) and then hit **Submit**!
6. You will be taken to the `Analysis Results` tab, where you will see your jobs running and their status at the top left bar. <br>
When the status is shown as **Success** in green, it means your results are ready! <br>
Then, you can select the white box beside your job and click on `Download selected jobs` at the bottom left.


## 🌺 Using IQtree on command-line

1. Access the lab server (see instructions [here](https://github.com/leticiamagpali/vocal-learning-project/wiki/Tutorial-2:-Working-on-a-server))
2. Navigate to the folder where you stored your sequence alignments <br> 
You should have one or more files in that folder that correspond to your nucleotide, protein and codon alignments. <br>
**Those are the files you will use to generate the trees!**
3. Activate the IQtree environment with `source activate iqtree`
4. Run IQtree with the following command, replacing each option according to your own data: 
```
iqtree -s sequence_alignment -st sequence_type -m model -pre output_file_prefix -nt number_threads
```
Let's see what each option means:
* `-s` path to your sequence alignment
* `st` DNA, AA, or codon (depending on the type of sequence you are using)
* `-m` model selection - allows you to specify which model IQTree should use to estimate the tree. <br>
If you would like IQtree to select the best model, just use `-m TEST` or `-m MFP` (this last option seems to be more recommended now)
* `pre` prefix of your output file - write down how you would like your output files to be named (no need to specify a file extension, because which output file will have a different one)
* `nt` specifies the number of CPU cores, which you can increase to make the analysis go faster. You can use `-nt AUTO` to allow IQtree to determine the best number of cores given your data and computer

Here is an **example** of how the command will look for your data:
```
iqtree -s FOXP2_nuc_aligned.fasta -st DNA -m MFP -pre FOXP2 -nt AUTO
```
📍To learn more about the command line options of IQtree and how to use them, visit this link: http://www.iqtree.org/doc/Command-Reference

5. After running IQtree, list all the output files on your folder using `ls FOXP2*` (=lists all files that start with FOXP2)
* There should be a file ending with `.treefile` - download it to your computer using `scp` or `Filezilla`. <br>
**This file is your main result: contains the phylogenetic tree that was estimated by IQtree!**

📍Now let's move on to the next part of the tutorial and take a look at your tree!

## 🌺 Visualizing IQtree gene trees

The main output of IQtree is a tree file in the `newick` format - **but what is the newick format?** <br> Let's find out!

1. Open your `.treefile` on the terminal using `cat FOXP2.treefile`. You should see something like this:

```
(NM_212435.1_323-2467:0.0646339334,((NM_014491.4_557-2704:0.0025344249,XM_054687043.2_337-2613:0.0014022172):0.0196793068,(((NM_001205569.3_1-2238:0.0189337982,(XM_019925131.2_314-2584:0.0053703994,XM_036862984.1_730-2931:0.0083157654):0.0130501620):0.0061924234,XM_038439870.1_389-2602:0.0329259681):0.0027640605,XM_023760067.1_254-2446:0.0485376216):0.0026152117):0.0056417332,(XM_004382567.2_1-2250:0.0225517894,XM_023544567.1_404-2617:0.0163154299):0.0081864833);
```

2. Now, let's look at the tree using a more user friendly approach 😊 <br>
Download **[FigTree](http://tree.bio.ed.ac.uk/software/figtree/)** to your computer 

3. Open FigTree, go to the options at the top of your screen and click on `File > Open` and navigate to your tree file (FOXP2.treefile), then select it and click on `Open`. Your newick tree will load on the screen and you should see something like this:

![Screenshot 2024-06-04 at 3 45 52 PM](https://github.com/leticiamagpali/vocal-learning-project/assets/71052306/d9d3c394-5fe5-404c-af72-67b4e7917ce5)

4. FigTree has a menu at the left with a lot of different options
* If you expand the `Tip labels` section, for example, you will find options to increase the font type and size of the leaf names on your tree.
* Another cool section is `Appearance`, where you can change the width of the branches. 
* There are also many options at the top bar, which allow to change the color of branches, nodes or leafs, and rename the leafs. <br>

📍 Now, explore the options of FigTree and make your tree prettier! Do the following tasks: <br>
* Adjust the tree layout to your preference using the sliding options on `Tree Layout`
* Make the branches thicker - `Appearance > Line Weight`
* Change the colour of 3 branches (you can choose which ones) - at the top menu under `Selection Mode` select `Clade`, then select the branch, click on `Colour` and select the new color
* Rename the species - at the top menu under `Selection Mode` select `Taxa`, then select the leaf and click on `Annotate` and write down the new name
Once you are done, click on `File > Export PNG`.
