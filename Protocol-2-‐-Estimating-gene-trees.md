## 1. Create a folder structure
- Log in to your server account
- Create a folder to run store the results from IQtree, and another folder to store the alignments you will use as input <br> 
`mkdir codon_trees/alignments`

- Use Filezilla or `scp` to transfer the alignments from your computer to the alignments folder on the server.

## 2. Create a for loop script
- This script will run the analyses one after the other automatically for you

```bash
for i in $(find path/to/folder -name "*file_name"); do iqtree -s ${i} -st CODON/AA/DNA -m MFP -pre ${i:N1:(${#i}-N1-N2)}_codon -nt AUTO; done
```

- Adjust the script according to your data, replacing the following: <br>
* `path/to/folder` -> path to the folder where your input alignments are
* `"*file_name"` -> a part of your file names that all files have in common. <br> 
For example, if your file names all have _codon_aligned.fasta, you can write `"*_codon_aligned.fasta"`. <br> 
The `*` at the beginning stands for "anything", so this expression will capture anything that ends with _codon_aligned.fasta.  
* `-st CODON/AA/DNA` -> choose either CODON, AA or DNA, depending on what your sequence type is
* `${i:N:(${#i}-N-N)}_codon` -> replace N1 with the number of characters before the common expression (aka _codon_aligned.fasta in this example), and N2 with the number of characters after.

**TEST:** `for i in $(find path/to/folder -name "*file_name"); do echo ${i:N1:(${#i}-N1-N2)}; done`


## 3. Create a script file 
- Create and open an empty text file to write your loop script:
`nano iqtree_codon.sh`
- Copy and paste the loop script with your modifications you made on step 2.

## 4. Run the script on the background
- Use the command `nohup` to run your script on the terminal background: <br>
`nohup bash iqtree_codon.sh &` 

## 5. Run the script using grid engine [alternative option]
``` bash 
#!/bin/bash
#$ -S /bin/bash
. /etc/profile
#$ -o path/to/run/folder
#$ -e path/to/run/folder
#$ -M your_email.com
#$ -m be

cd path/to/run/folder
source activate iqtree
for i in $(find path/to/folder -name "*file_name"); do iqtree -s ${i} -st CODON/AA/DNA -m MFP -pre ${i:N1:(${#i}-N1-N2)}_codon -nt AUTO; done
```

`qrsh -q queue_name script_name` 
- replace queue_name with `256G` or `old`.