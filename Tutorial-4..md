### Pause for a deep breath

Brace yourself: take a deep breath, because things will get a little more complicated - but it's nothing you can't master with practice! <br>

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