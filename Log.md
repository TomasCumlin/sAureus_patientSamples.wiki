# Before July 2023
## Flye Assembly

Initially, the fastq files were assembled in Geneious Prime using [Flye](https://github.com/fenderglass/Flye)

16S were extracted using [barrnap](https://github.com/tseemann/barrnap). The sequences were blasted against the 16S database on ncbi.

| Barcode | file_name              | Accession     | Match | Notes                           |
|---------|------------------------|---------------|-------|---------------------------------|
|    1    | 16S_barcode_01_0.fasta | strain S33 R  | 99,68 | n/a                             |
|    1    | 16S_barcode_01_1.fasta | strain S33 R  | 99,81 | n/a                             |
|    1    | 16S_barcode_01_2.fasta | strain S33 R  | 99,81 | n/a                             |
|    1    | 16S_barcode_01_3.fasta | strain S33 R  | 99,87 | n/a                             |
|    2    | 16S_barcode_02_0.fasta | strain S33 R  | 99,87 | n/a                             |
|    2    | 16S_barcode_02_1.fasta | strain S33 R  | 99,87 | n/a                             |
|    2    | 16S_barcode_02_2.fasta | strain S33 R  | 99,87 | n/a                             |
|    2    | 16S_barcode_02_3.fasta | strain S33 R  | 99,87 | n/a                             |
|    2    | 16S_barcode_02_4.fasta | strain S33 R  | 99,87 | n/a                             |
|    2    | 16S_barcode_02_5.fasta | strain S33 R  | 99,87 | n/a                             |
|    3    | 16S_barcode_03_0.fasta | strain S33 R  | 99,84 | n/a                             |
|    3    | 16S_barcode_03_1.fasta | strain S33 R  | 99,84 | n/a                             |
|    3    | 16S_barcode_03_2.fasta | n/a           | n/a   | No significant similarity found |
|    3    | 16S_barcode_03_3.fasta | n/a           | n/a   | No significant similarity found |
|    3    | 16S_barcode_03_4.fasta | n/a           | n/a   | No significant similarity found |
|    4    | 16S_barcode_04_0.fasta | n/a           | n/a   | No significant similarity found |
|    4    | 16S_barcode_04_1.fasta | n/a           | n/a   | No significant similarity found |
|    5    | 16S_barcode_05_0.fasta | strain S33 R  | 99,87 | n/a                             |
|    5    | 16S_barcode_05_1.fasta | strain S33 R  | 99,87 | n/a                             |
|    5    | 16S_barcode_05_2.fasta | strain S33 R  | 99,87 | n/a                             |
|    5    | 16S_barcode_05_3.fasta | strain S33 R  | 99,87 | n/a                             |
|    5    | 16S_barcode_05_4.fasta | strain S33 R  | 99,87 | n/a                             |
|    6    | 16S_barcode_06_0.fasta | strain S33 R  | 99,81 | n/a                             |
|    6    | 16S_barcode_06_1.fasta | strain S33 R  | 99,87 | n/a                             |
|    6    | 16S_barcode_06_2.fasta | strain S33 R  | 99,81 | n/a                             |
|    6    | 16S_barcode_06_3.fasta | strain S33 R  | 99,87 | n/a                             |
|    6    | 16S_barcode_06_4.fasta | strain S33 R  | 99,87 | n/a                             |
|    6    | 16S_barcode_06_5.fasta | strain S33 R  | 99,87 | n/a                             |

Table 1. Besides sample barcode1, the 16S sequences did not align well against each other within the same sample. Because of this reason, a new assembler (canu) was tested to see if the 16S extractions were more successful.

![](https://github.com/TomasCumlin/sAureus_patientSamples/blob/main/images/pairwise_alignment_flye.pdf)

# 2023-08-03
## Canu Assembly

Sample barcode3 were assembled using [canu](https://github.com/marbl/canu)

Unlike flye, the 16S sequences extracted with barrnap had similar blast results to the 16S sequences from the reference genomes. For this reason, canu was treated as a more suitable assembler for this data. The 16S sequences of barcode3 also aligned to each other with a match of 99.8 - 100 %, suggesting that the 16S genes are all copies within the same sample. 

| Barcode3                   |              |                |              |
|----------------------------|--------------|----------------|--------------|
| Assembly                   | canu_trimmed | canu_untrimmed | flye_trimmed |
| # contigs (>= 0 bp)        |           26 |              2 |            5 |
| # contigs (>= 1000 bp)     |           26 |              2 |            5 |
| # contigs (>= 5000 bp)     |           16 |              1 |            4 |
| # contigs (>= 10000 bp)    |           11 |              1 |            4 |
| # contigs (>= 25000 bp)    |            4 |              1 |            3 |
| # contigs (>= 50000 bp)    |            3 |              1 |            3 |
| Total length (>= 0 bp)     |      2981496 |        2818947 |      2820928 |
| Total length (>= 1000 bp)  |      2981496 |        2818947 |      2820928 |
| Total length (>= 5000 bp)  |      2943935 |        2815251 |      2817308 |
| Total length (>= 10000 bp) |      2913928 |        2815251 |      2817308 |
| Total length (>= 25000 bp) |      2804173 |        2815251 |      2799365 |
| Total length (>= 50000 bp) |      2764414 |        2815251 |      2799365 |
| # contigs                  |           26 |              2 |            5 |
| Largest contig             |      1325767 |        2815251 |      1436301 |
| Total length               |      2981496 |        2818947 |      2820928 |
| GC (%)                     |         32.8 |       33.29.00 |     33.23.00 |
| N50                        |      1323964 |        2815251 |      1436301 |
| N90                        |       114683 |        2815251 |       293693 |
| auN                        |    1183079.6 |      2811564.7 |    1167383.8 |
| L50                        |            2 |              1 |            1 |
| L90                        |            3 |              1 |            3 |
| # N's per 100 kbp          |            0 |              0 |            0 |

Table 2. Comparing the assemblers, the canu on untrimmed data (not processed with NanoFilt) gave the least contigs, whereof one was around 2.8m bp long.

| Barcode03 | 1     | 2     | 3     | 4     | 5     | 6     |
|-----------|-------|-------|-------|-------|-------|-------|
| 1         | 100.0 | 99.8  | 99.9  | 99.9  | 99.9  | 99.9  |
| 2         | 99.8  | 100.0 | 99.9  | 99.9  | 99.9  | 99.8  |
| 3         | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 99.9  |
| 4         | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 99.9  |
| 5         | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 99.9  |
| 6         | 99.9  | 99.8  | 99.9  | 99.9  | 99.9  | 100.0 |

Table 3. Pairwise alignments between the 16S copies of sample barcode3. 

The other samples are currently assembled with canu for more comparisons. 

# 2023-08-04
## Barcode01 (via canu)

### Blastn

Similar results to the 16S sequences extracted from various reference SA genomes.

### Pairwise alignment

| barcode01 | 1     | 2     | 3     | 4     | 5     | 6     | 7     |
|-----------|-------|-------|-------|-------|-------|-------|-------|
| 1         | 100.0 | 100.0 | 99.9  | 99.9  | 99.9  | 99.9  | 99.9  |
| 2         | 100.0 | 100.0 | 99.9  | 99.9  | 99.9  | 99.9  | 99.9  |
| 3         | 99.9  | 99.9  | 100.0 | 100.0 | 99.9  | 99.8  | 99.9  |
| 4         | 99.9  | 99.9  | 100.0 | 100.0 | 99.9  | 99.8  | 99.9  |
| 5         | 99.9  | 99.9  | 99.9  | 99.9  | 100.0 | 99.9  | 99.9  |
| 6         | 99.9  | 99.9  | 99.8  | 99.8  | 99.9  | 100.0 | 99.9  |
| 7         | 99.9  | 99.9  | 99.9  | 99.9  | 99.9  | 99.9  | 100.0 |

Table 4. high similarity between the genes.  

### Quast analysis

| Assembly                   | barcode1_canu | barcode1_flye |
|----------------------------|---------------|---------------|
| # contigs (>= 0 bp)        | 3             | 8             |
| # contigs (>= 1000 bp)     | 3             | 8             |
| # contigs (>= 5000 bp)     | 2             | 7             |
| # contigs (>= 10000 bp)    | 2             | 7             |
| # contigs (>= 25000 bp)    | 2             | 6             |
| # contigs (>= 50000 bp)    | 1             | 5             |
| Total length (>= 0 bp)     | 2781629       | 2772387       |
| Total length (>= 1000 bp)  | 2781629       | 2772387       |
| Total length (>= 5000 bp)  | 2777942       | 2768701       |
| Total length (>= 10000 bp) | 2777942       | 2768701       |
| Total length (>= 25000 bp) | 2777942       | 2751475       |
| Total length (>= 50000 bp) | 2736840       | 2724049       |
| # contigs                  | 3             | 8             |
| Largest contig             | 2736840       | 1370187       |
| Total length               | 2781629       | 2772387       |
| GC (%)                     | 32.84         | 32.8          |
| N50                        | 2736840       | 740192        |
| N90                        | 2736840       | 179803        |
| auN                        | 2693384.4     | 928339.1      |
| L50                        | 1             | 2             |
| L90                        | 1             | 4             |
| # N's per 100 kbp          | 0             | 0             |

Table 5. Less contigs using canu.

## Barcode02 (via canu)

### Blastn

Similar results to the 16S sequences extracted from various reference SA genomes.

### Pairwise alignment

| Barcode02 | 1     | 2     | 3     | 4     | 5     | 6     | 7     |
|-----------|-------|-------|-------|-------|-------|-------|-------|
| 1         | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 99.9  | 99.5  |
| 2         | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 99.9  | 99.5  |
| 3         | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 99.9  | 99.5  |
| 4         | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 99.9  | 99.5  |
| 5         | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 99.9  | 99.5  |
| 6         | 99.9  | 99.9  | 99.9  | 99.9  | 99.9  | 100.0 | 99.7  |
| 7         | 99.5  | 99.5  | 99.5  | 99.5  | 99.5  | 99.7  | 100.0 |

Table 6. high similarity between the genes. 

### Quast analysis

| Assembly                   | barcode2_canu | barcode2_flye |
|----------------------------|---------------|---------------|
| # contigs (>= 0 bp)        | 4             | 3             |
| # contigs (>= 1000 bp)     | 4             | 3             |
| # contigs (>= 5000 bp)     | 3             | 2             |
| # contigs (>= 10000 bp)    | 3             | 2             |
| # contigs (>= 25000 bp)    | 3             | 2             |
| # contigs (>= 50000 bp)    | 3             | 1             |
| Total length (>= 0 bp)     | 2942406       | 2879852       |
| Total length (>= 1000 bp)  | 2942406       | 2879852       |
| Total length (>= 5000 bp)  | 2938704       | 2876286       |
| Total length (>= 10000 bp) | 2938704       | 2876286       |
| Total length (>= 25000 bp) | 2938704       | 2876286       |
| Total length (>= 50000 bp) | 2938704       | 2848852       |
| # contigs                  | 4             | 3             |
| Largest contig             | 2167230       | 2848852       |
| Total length               | 2942406       | 2879852       |
| GC (%)                     | 32.9          | 32.91         |
| N50                        | 2167230       | 2848852       |
| N90                        | 701815        | 2848852       |
| auN                        | 1765322.7     | 2818451.5     |
| L50                        | 1             | 1             |
| L90                        | 2             | 1             |
| # N's per 100 kbp          | 0             | 0             |

Table 7. The assembly using flye in Geneious created less contigs, whereof one was 2.8m bp, creating a ring structure. Meanwhile, the canu assembly had more contigs and the sequences more chopped up in comparison. For that reason, the flye assembly looks more successful. On the other hand, the 16s extraction of the canu assembly appears more correct.  

# 2023-08-06
- Assembly of the six samples via canu are completed and transferred to the marvin cluster.

# 2023-08-07

## Barcode04 (via canu)

### Blastn

Similar results to the 16S sequences extracted from various reference SA genomes.

### Pairwise alignment

| Barcode04 | 1     | 2     | 3     | 4     | 5     | 6     |
|-----------|-------|-------|-------|-------|-------|-------|
| 1         | 100.0 | 99.9  | 99.9  | 99.5  | 99.5  | 94.5  |
| 2         | 99.9  | 100.0 | 99.9  | 99.6  | 99.6  | 94.6  |
| 3         | 99.9  | 99.9  | 100.0 | 99.5  | 99.5  | 94.5  |
| 4         | 99.5  | 99.6  | 99.5  | 100.0 | 100.0 | 95.0  |
| 5         | 99.5  | 99.6  | 99.5  | 100.0 | 100.0 | 95.0  |
| 6         | 94.5  | 94.6  | 94.5  | 95.0  | 95.0  | 100.0 |

Table 8. high similarity between the genes. 

### Quast analysis

| Assembly                   | barcode4_flye | saureus_barcode4.contigs |
|----------------------------|---------------|--------------------------|
| # contigs (>= 0 bp)        | 129           | 8                        |
| # contigs (>= 1000 bp)     | 128           | 8                        |
| # contigs (>= 5000 bp)     | 94            | 6                        |
| # contigs (>= 10000 bp)    | 74            | 6                        |
| # contigs (>= 25000 bp)    | 44            | 5                        |
| # contigs (>= 50000 bp)    | 12            | 4                        |
| Total length (>= 0 bp)     | 2793850       | 2762284                  |
| Total length (>= 1000 bp)  | 2793129       | 2762284                  |
| Total length (>= 5000 bp)  | 2683440       | 2756741                  |
| Total length (>= 10000 bp) | 2538102       | 2756741                  |
| Total length (>= 25000 bp) | 2073045       | 2746339                  |
| Total length (>= 50000 bp) | 900066        | 2701170                  |
| # contigs                  | 129           | 8                        |
| Largest contig             | 116791        | 1395801                  |
| Total length               | 2793850       | 2762284                  |
| GC (%)                     | 32.73         | 32.84                    |
| N50                        | 39613         | 1395801                  |
| N90                        | 10399         | 155699                   |
| auN                        | 45824         | 1107211.1                |
| L50                        | 24            | 1                        |
| L90                        | 72            | 3                        |
| # N's per 100 kbp          | 0             | 0                        |

Table 9. The assembly using canu has less and longer contigs.

## Barcode05 (via canu)

### Blastn

Similar results to the 16S sequences extracted from various reference SA genomes.

### Pairwise alignment

| barcode05 | 1     | 2     | 3     | 4     | 5     | 6     |
|-----------|-------|-------|-------|-------|-------|-------|
| 1         | 100.0 | 99.9  | 99.9  | 99.9  | 99.9  | 99.8  |
| 2         | 99.9  | 100.0 | 99.9  | 99.9  | 99.9  | 99.8  |
| 3         | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 99.9  |
| 4         | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 99.9  |
| 5         | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 99.9  |
| 6         | 99.8  | 99.8  | 99.9  | 99.9  | 99.9  | 100.0 |

Table 10. high similarity between the genes. 

### Quast analysis
| Assembly                   | barcode05_flye | saureus_barcode5.contigs |
|----------------------------|----------------|--------------------------|
| # contigs (>= 0 bp)        | 6              | 2                        |
| # contigs (>= 1000 bp)     | 6              | 2                        |
| # contigs (>= 5000 bp)     | 4              | 1                        |
| # contigs (>= 10000 bp)    | 3              | 1                        |
| # contigs (>= 25000 bp)    | 2              | 1                        |
| # contigs (>= 50000 bp)    | 1              | 1                        |
| Total length (>= 0 bp)     | 2907247        | 2902816                  |
| Total length (>= 1000 bp)  | 2907247        | 2902816                  |
| Total length (>= 5000 bp)  | 2899486        | 2899125                  |
| Total length (>= 10000 bp) | 2894391        | 2899125                  |
| Total length (>= 25000 bp) | 2874717        | 2899125                  |
| Total length (>= 50000 bp) | 2830788        | 2899125                  |
| # contigs                  | 6              | 2                        |
| Largest contig             | 2830788        | 2899125                  |
| Total length               | 2907247        | 2902816                  |
| GC (%)                     | 32.82          | 32.81                    |
| N50                        | 2830788        | 2899125                  |
| N90                        | 2830788        | 2899125                  |
| auN                        | 2757156.7      | 2895443.4                |
| L50                        | 1              | 1                        |
| L90                        | 1              | 1                        |
| # N's per 100 kbp          | 0              | 0                        |

Table 11. The assembly using canu has less contigs.


## Barcode06 (via canu)

### Blastn

Similar results to the 16S sequences extracted from various reference SA genomes.

### Pairwise alignment

| Barcode06 | 1     | 2     | 3     | 4     | 5     | 6     |
|-----------|-------|-------|-------|-------|-------|-------|
| 1         | 100.0 | 100.0 | 100.0 | 99.9  | 99.9  | 99.9  |
| 2         | 100.0 | 100.0 | 100.0 | 99.9  | 99.9  | 99.9  |
| 3         | 100.0 | 100.0 | 100.0 | 99.9  | 99.9  | 99.9  |
| 4         | 99.9  | 99.9  | 99.9  | 100.0 | 99.8  | 99.9  |
| 5         | 99.9  | 99.9  | 99.9  | 99.8  | 100.0 | 99.8  |
| 6         | 99.9  | 99.9  | 99.9  | 99.9  | 99.8  | 100.0 |

Table 12. high similarity between the genes. 

### Quast analysis

| Assembly                   | barcode06_flye | saureus_barcode6.contigs |
|----------------------------|----------------|--------------------------|
| # contigs (>= 0 bp)        | 5              | 11                       |
| # contigs (>= 1000 bp)     | 5              | 11                       |
| # contigs (>= 5000 bp)     | 4              | 9                        |
| # contigs (>= 10000 bp)    | 4              | 9                        |
| # contigs (>= 25000 bp)    | 4              | 9                        |
| # contigs (>= 50000 bp)    | 3              | 2                        |
| Total length (>= 0 bp)     | 2852916        | 3116319                  |
| Total length (>= 1000 bp)  | 2852916        | 3116319                  |
| Total length (>= 5000 bp)  | 2849266        | 3108951                  |
| Total length (>= 10000 bp) | 2849266        | 3108951                  |
| Total length (>= 25000 bp) | 2849266        | 3108951                  |
| Total length (>= 50000 bp) | 2821832        | 2896354                  |
| # contigs                  | 5              | 11                       |
| Largest contig             | 2472699        | 2840819                  |
| Total length               | 2852916        | 3116319                  |
| GC (%)                     | 32.81          | 32.46                    |
| N50                        | 2472699        | 2840819                  |
| N90                        | 293486         | 2840819                  |
| auN                        | 2174700.2      | 2592839.8                |
| L50                        | 1              | 1                        |
| L90                        | 2              | 1                        |
| # N's per 100 kbp          | 0              | 0                        |

Table 13. The assembly using canu has less and longer contigs.

## Summary of the assemblies
* Canu was tried for assembling instead of flye
* Canu assemblies gave fewer contigs and longer "largest contig"
* 16S sequences were extracted using barrnap 
* 16S sequences of canu-assemblies showed same blastn results as to some SA reference genomes. 
* 16S sequences of canu-assemblies has high similarity in the pairwise alignment, suggesting they are copies. 
* Overall, the canu assembly gave more reliable contig files. 
* A phylogentic tree using phylophlan is currently run on the marvin cluster, using 1000 reference genomes and the 6 canu assemblies. 

# 2023-08-10

Tree-file completed using Phylophlan and 1000 reference genomes available in one of their tutorials. 

File:

[RAxML_bestTree.input_references_refined.tre](https://github.com/TomasCumlin/sAureus_patientSamples/blob/main/tree_files/RAxML_bestTree.input_references_refined.tre)

# 2023-08-15

## Gene annotation using Prokka

Prokka was used to annotate genes in the six samples. Thereafter, the detected genes were compared with a list with genes of interest (completed by Maria and Maryna).


| Gene    | Sample_1 | Sample_2 | Sample_3 | Sample_4 | Sample_5 | Sample_6 |
|---------|----------|----------|----------|----------|----------|----------|
| hlgA    | *        | *        | *        | *        | *        | *        |
| hlgB    | *        | *        | *        | *        | *        | *        |
| sspA    | *        | *        | *        | *        | *        | *        |
| sspB    | *        | *        | *        | *        | *        | *        |
| sspC    | *        | *        | *        | *        | *        | *        |
| aroE    | *        | *        | *        | *        | *        | *        |
| glpF    | *        | *        | *        | *        | *        | *        |
| gmk     | *        | *        | *        | *        | *        | *        |
| pta     | *        | *        | *        | *        | *        | *        |
| femB    | *        | *        | *        | *        | *        | *        |
| icaA    | *        | *        | *        | *        | *        | *        |
| fnbB    | *        | *        | *        | *        | *        | *        |
| katA    | *        | *        | *        | *        | *        | *        |
| gyrA    | *        | *        | *        | *        | *        | *        |
| gyrB    | *        | *        | *        | *        | *        | *        |
| hlgC    | *        | n/a      | *        | *        | *        | *        |
| splB    | *        | *        | n/a      | *        | *        | *        |
| sak     | *        | *        | *        | n/a      | *        | *        |
| nuc     | *        | *        | *        | *        | *        | n/a      |
| mecA    | *        | *        | *        | *        | n/a      | *        |
| spA     | n/a      | *        | *        | *        | *        | *        |
| spA     | n/a      | *        | *        | *        | *        | *        |
| fnbA    | n/a      | *        | *        | *        | *        | *        |
| fnbA    | n/a      | *        | *        | *        | *        | *        |
| clfa    | *        | n/a      | *        | *        | n/a      | n/a      |
| sraP    | n/a      | n/a      | *        | *        | *        | n/a      |
| blaZ    | *        | n/a      | n/a      | n/a      | *        | n/a      |
| hlb     | n/a      | n/a      | n/a      | *        | n/a      | n/a      |
| tst     | n/a      | n/a      | n/a      | n/a      | *        | n/a      |
| eta     | n/a      | n/a      | *        | n/a      | n/a      | n/a      |
| hla     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| hld     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| lukE    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| lukM    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| lukF-PV | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| lukS-PV | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| hysA    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| lip     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| pvl     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| mecC    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| arcC    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| tpi     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| yqi     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| 16S     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| femA    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| hla     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| sea     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| seb     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| sec     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| etb     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| msrA    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| tetK    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| erm(A)  | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| aacA    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| aacB    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| aacC    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| aphD    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| katB    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| norA    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| grlA    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| grlB    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| arlRS   | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| tetM    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| tetK    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| vanA    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| ermB    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| cfr     | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| lmrS    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |
| mepAR   | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |

Table 14. Gene detected in the annotated sample file is marked with a *

The genes were searched for using the script find_genes.py


# 2023-08-17

* Barcode 7-13 sequenced

* Canu assembly completed. Too low coverage for assembling barcode 9

## QUAST analysis

| Assembly                   | saureus_barcode07.contigs | saureus_barcode08.contigs | saureus_barcode10.contigs | saureus_barcode11.contigs | saureus_barcode12.contigs | saureus_barcode13.contigs |
|----------------------------|---------------------------|---------------------------|---------------------------|---------------------------|---------------------------|---------------------------|
| # contigs (>= 0 bp)        |                       106 |                         3 |                       356 |                        29 |                        64 |                         2 |
| # contigs (>= 1000 bp)     |                       106 |                         3 |                       356 |                        29 |                        64 |                         2 |
| # contigs (>= 5000 bp)     |                        87 |                         2 |                       284 |                        26 |                        48 |                         1 |
| # contigs (>= 10000 bp)    |                        66 |                         2 |                       161 |                        26 |                        41 |                         1 |
| # contigs (>= 25000 bp)    |                        46 |                         2 |                        63 |                        24 |                        32 |                         1 |
| # contigs (>= 50000 bp)    |                        13 |                         1 |                        23 |                        18 |                        20 |                         1 |
| Total length (>= 0 bp)     |                   2989263 |                   2900798 |                   8326873 |                   2809928 |                   2827072 |                   2817586 |
| Total length (>= 1000 bp)  |                   2989263 |                   2900798 |                   8326873 |                   2809928 |                   2827072 |                   2817586 |
| Total length (>= 5000 bp)  |                   2927293 |                   2897104 |                   8052145 |                   2798863 |                   2783438 |                   2813904 |
| Total length (>= 10000 bp) |                   2769792 |                   2897104 |                   7193903 |                   2798863 |                   2725493 |                   2813904 |
| Total length (>= 25000 bp) |                   2392082 |                   2897104 |                   5710410 |                   2770875 |                   2587875 |                   2813904 |
| Total length (>= 50000 bp) |                   1229619 |                   2859468 |                   4267495 |                   2555879 |                   2137051 |                   2813904 |
| # contigs                  |                       106 |                         3 |                       356 |                        29 |                        64 |                         2 |
| Largest contig             |                    203265 |                   2859468 |                   1575972 |                    361359 |                    242192 |                   2813904 |
| Total length               |                   2989263 |                   2900798 |                   8326873 |                   2809928 |                   2827072 |                   2817586 |
| GC (%)                     |                  33.22.00 |                  33.31.00 |                  39.07.00 |                  33.27.00 |                  33.21.00 |                  33.28.00 |
| N50                        |                     41406 |                   2859468 |                     52334 |                    166678 |                     84719 |                   2813904 |
| N75                        |                     29150 |                   2859468 |                     18206 |                    100688 |                     50471 |                   2813904 |
| L50                        |                        19 |                         1 |                        21 |                         6 |                        10 |                         1 |
| L75                        |                        41 |                         1 |                        88 |                        12 |                        20 |                         1 |
| # N's per 100 kbp          |                     00.00 |                     00.00 |                     00.00 |                     00.00 |                     00.00 |                     00.00 |

Table 15. Sample with barcode 7,10,11 and 12 consist of many contigs. Sample 10 has an unreasonable total length (8326873). Sample 8 and 13 seem to have the desired genome within its largets contig, which is around 2.8m. The other samples have more fractioned assembly.

## 16S analysis (Barrnap)

Barcode 8 and 13 have identical copies of 16S when aligning them pairwise. Sample 7, 10,11 and 12 do not have identical copies.

## Trimming + assembly

Sample 7,10,11 and 12 are trimmed with NanoFilt before assembling in an attempt to improve them. Flye couldn't be installed using conda, so canu is tried again. Sample 7 had too low coverage after trimming to be assembled. If the other assemblies look bad, a new attempt to install and use flye on trimmed data, will be made.
 
# 2023-08-18

## Trimming + assembly

Trimming had no affect when assembling using canu again. 


## CheckM

| Sample            | Lineage           | Genomes | Completeness | Contamination | GC     | Genome Size | Contigs | Largest contig | N50     | Strain heterogeneity |
|-------------------|-------------------|---------|--------------|---------------|--------|-------------|---------|----------------|---------|----------------------|
| saureus_barcode01 | g__Staphylococcus |      45 |        99,51 |          0,08 | 32,84% |     2781629 |       3 |        2736840 | 2736840 |                  0,0 |
| saureus_barcode02 | g__Staphylococcus |      45 |        99,51 |          0,22 | 32,90% |     2942406 |       4 |        2167230 | 2167230 |                  0,0 |
| saureus_barcode03 | g__Staphylococcus |      45 |        99,51 |          0,47 | 32,89% |     2818947 |       2 |        2815251 | 2815251 |                 92,1 |
| saureus_barcode04 | g__Staphylococcus |      45 |        99,51 |          0,08 | 32,84% |     2762284 |       8 |        1395801 | 1395801 |                  0,0 |
| saureus_barcode05 | g__Staphylococcus |      45 |        99,51 |          0,91 | 32,81% |     2902816 |       2 |        2899125 | 2899125 |                 62,5 |
| saureus_barcode06 | g__Staphylococcus |      45 |        99,51 |          1,48 | 32,46% |     3116319 |      11 |        2840819 | 2840819 |                 95,2 |
| saureus_barcode07 | g__Staphylococcus |      45 |        97,80 |          0,27 | 32,82% |     2989263 |     106 |         203265 |   41406 |                 67,1 |
| saureus_barcode08 | g__Staphylococcus |      45 |        99,51 |          0,22 | 32,91% |     2900798 |       3 |        2859468 | 2859468 |                  0,0 |
| saureus_barcode10 | root              |    5656 |       100,00 |        140,15 | 38,67% |     8326873 |     356 |        1575972 |   52334 |                 17,1 |
| saureus_barcode11 | g__Staphylococcus |      45 |        98,81 |          0,22 | 32,87% |     2809928 |      29 |         361359 |  166678 |                  0,0 |
| saureus_barcode12 | g__Staphylococcus |      45 |        99,51 |          0,44 | 32,81% |     2827072 |      64 |         242192 |   84719 |                 57,1 |
| saureus_barcode13 | g__Staphylococcus |      45 |        99,51 |          0,18 | 32,88% |     2817586 |       2 |        2813904 | 2813904 |                 75,0 |

Table 16. CheckM uses marker genes to estimate completeness, contamination etc. Barcode 10 looks awful. High heterogeneity in several samples! 

# 2023-08-23

## Gene Annotation

* It was concluded that the previous search for wanted genes in the annotation files from Prokka (Table 14), some of our gene names did not match the names in the annotation files. Therefore, the gene list was updated and removed genes that does not exist in the Prokka databse. However, the results in table 17 are not fully accurate either. The python code to detect the genes must be updated. 

| Gene   | Product                                          | Sample_1 | Sample_2 | Sample_3 | Sample_4 | Sample_5 | Sample_6 |
|--------|--------------------------------------------------|----------|----------|----------|----------|----------|----------|
| hlgB   | Gamma-hemolysin component B                      | *        | *        | *        | *        | *        | *        |
| sspA   | Glutamyl endopeptidase                           | *        | *        | *        | *        | *        | *        |
| sspB   | Staphopain B                                     | *        | *        | *        | *        | *        | *        |
| sspC   | Staphostatin B                                   | *        | *        | *        | *        | *        | *        |
| aroE   | Shikimate dehydrogenase (NADP(+))                | *        | *        | *        | *        | *        | *        |
| glpF   | Glycerol uptake facilitator protein              | *        | *        | *        | *        | *        | *        |
| gmk    | Guanylate kinase                                 | *        | *        | *        | *        | *        | *        |
| pta    | Phosphate acetyltransferase                      | *        | *        | *        | *        | *        | *        |
| femB   | Aminoacyltransferase FemB                        | *        | *        | *        | *        | *        | *        |
| icaA   | Poly-beta-1                                      | *        | *        | *        | *        | *        | *        |
| fnbB   | Fibronectin-binding protein B                    | *        | *        | *        | *        | *        | *        |
| katA   | Catalase                                         | *        | *        | *        | *        | *        | *        |
| gyrA   | DNA gyrase subunit A                             | *        | *        | *        | *        | *        | *        |
| gyrB   | DNA gyrase subunit B                             | *        | *        | *        | *        | *        | *        |
| hldD   | ADP-L-glycero-D-manno-heptose-6-epimerase        | *        | *        | *        | *        | *        | *        |
| lipA_1 | Lipase 1                                         | *        | *        | *        | *        | *        | *        |
| lipA_2 | Lipoyl synthase                                  | *        | *        | *        | *        | *        | *        |
| lip2   | Lipase 2                                         | *        | *        | *        | *        | *        | *        |
| femA_1 | Aminoacyltransferase FemA                        | *        | *        | *        | *        | *        | *        |
| femA_2 | Aminoacyltransferase FemA                        | *        | *        | *        | *        | *        | *        |
| msrA1  | Peptide methionine sulfoxide reductase MsrA 1    | *        | *        | *        | *        | *        | *        |
| msrA2  | Peptide methionine sulfoxide reductase MsrA 2    | *        | *        | *        | *        | *        | *        |
| msrAB  | Peptide methionine sulfoxide reductase msrA/msrB | *        | *        | *        | *        | *        | *        |
| tetA   | Tetracycline resistance protein                  | *        | *        | *        | *        | *        | *        |
| arcC1  | Carbamate kinase 1                               | *        | *        | *        | *        | *        | *        |
| arcC2  | Carbamate kinase 2                               | *        | *        | *        | *        | *        | *        |
| hlgC   | Gamma-hemolysin component C                      | *        | n/a      | *        | *        | *        | *        |
| splB   | Serine protease SplB                             | *        | *        | n/a      | *        | *        | *        |
| sak    | Staphylokinase                                   | *        | *        | *        | n/a      | *        | *        |
| nuc    | Thermonuclease                                   | *        | *        | *        | *        | *        | n/a      |
| mecA   | Adapter protein MecA                             | *        | *        | *        | *        | n/a      | *        |
| spA    | Immunoglobulin G-binding protein A               | n/a      | *        | *        | *        | *        | *        |
| fnbA   | Fibronectin-binding protein A                    | n/a      | *        | *        | *        | *        | *        |
| hlb_1  | Phospholipase C                                  | *        | *        | *        | n/a      | *        | *        |
| hlb_2  | Phospholipase C                                  | *        | *        | *        | n/a      | *        | *        |
| hly    | Alpha-hemolysin                                  | *        | n/a      | *        | *        | *        | *        |
| entA_1 | Enterotoxin type A                               | *        | *        | *        | n/a      | *        | *        |
| entA_2 | Enterotoxin type A                               | *        | *        | *        | n/a      | *        | *        |
| tpiA   | Triosephosphate isomerase                        | *        | *        | *        | *        | *        | n/a      |
| entA_3 | Enterotoxin type A                               | *        | *        | n/a      | n/a      | *        | *        |
| clfa   | Clumping factor A                                | *        | n/a      | *        | *        | n/a      | n/a      |
| sraP   | Serine-rich adhesin for platelets                | n/a      | n/a      | *        | *        | *        | n/a      |
| lukEv  | Leucotoxin LukEv                                 | *        | n/a      | n/a      | *        | n/a      | *        |
| hylB   | Hyaluronate lyase                                | *        | *        | n/a      | n/a      | *        | n/a      |
| entA_4 | Enterotoxin type A                               | *        | n/a      | n/a      | n/a      | *        | *        |
| entD_1 | Enterotoxin type D                               | *        | n/a      | *        | n/a      | n/a      | *        |
| entD_2 | Enterotoxin type D                               | *        | n/a      | *        | n/a      | n/a      | *        |
| blaZ   | Beta-lactamase                                   | *        | n/a      | n/a      | n/a      | *        | n/a      |
| tst    | Toxic shock syndrome toxin-1                     | n/a      | n/a      | n/a      | n/a      | *        | n/a      |
| entD_3 | Enterotoxin type D                               | n/a      | n/a      | n/a      | n/a      | n/a      | *        |
| entD_4 | Enterotoxin type D                               | n/a      | n/a      | n/a      | n/a      | n/a      | *        |
| pvl    | phage protein                                    | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |

Table 17. Updated table with summary of detected genes in the annotation files from Prokka, only samples 1-6.

# 2023-08-24

## Gene Annotation

The python script that searches for genes was modified so the reference gene name only needs to match the sample gene name of the same length, so any suffix won't affect the matching. The new results are in table 18. 

| Gene  | Product                                     | Sample_1 | Sample_2 | Sample_3 | Sample_4 | Sample_5 | Sample_6 |
|-------|---------------------------------------------|----------|----------|----------|----------|----------|----------|
| hlgB  | Gamma-hemolysin component B                 | *        | *        | *        | *        | *        | *        |
| sspA  | Glutamyl endopeptidase                      | *        | *        | *        | *        | *        | *        |
| sspB  | Staphopain B                                | *        | *        | *        | *        | *        | *        |
| sspC  | Staphostatin B                              | *        | *        | *        | *        | *        | *        |
| aroE  | Shikimate dehydrogenase (NADP(+))           | *        | *        | *        | *        | *        | *        |
| glpF  | Glycerol uptake facilitator protein         | *        | *        | *        | *        | *        | *        |
| gmk   | Guanylate kinase                            | *        | *        | *        | *        | *        | *        |
| pta   | Phosphate acetyltransferase                 | *        | *        | *        | *        | *        | *        |
| femB  | Aminoacyltransferase FemB                   | *        | *        | *        | *        | *        | *        |
| icaA  | Poly-beta-1                                 | *        | *        | *        | *        | *        | *        |
| fnbB  | Fibronectin-binding protein B               | *        | *        | *        | *        | *        | *        |
| katA  | Catalase                                    | *        | *        | *        | *        | *        | *        |
| gyrA  | DNA gyrase subunit A                        | *        | *        | *        | *        | *        | *        |
| gyrB  | DNA gyrase subunit B                        | *        | *        | *        | *        | *        | *        |
| hlgC  | Gamma-hemolysin component C                 | *        | *        | *        | *        | *        | *        |
| nuc   | Thermonuclease                              | *        | *        | *        | *        | *        | *        |
| mecA  | Adapter protein MecA                        | *        | *        | *        | *        | *        | *        |
| hlb   | Phospholipase C                             | *        | *        | *        | *        | *        | *        |
| hldD  | ADP-L-glycero-D-manno-heptose-6-epimerase   | *        | *        | *        | *        | *        | *        |
| lipA  | Lipase                                      | *        | *        | *        | *        | *        | *        |
| femA  | Aminoacyltransferase FemA                   | *        | *        | *        | *        | *        | *        |
| hly   | Alpha-hemolysin                             | *        | *        | *        | *        | *        | *        |
| entA  | Enterotoxin type A                          | *        | *        | *        | *        | *        | *        |
| msrA  | Peptide methionine sulfoxide reductase MsrA | *        | *        | *        | *        | *        | *        |
| tetA  | Tetracycline resistance protein             | *        | *        | *        | *        | *        | *        |
| arcC  | Carbamate kinase                            | *        | *        | *        | *        | *        | *        |
| tpi   | Triosephosphate isomerase                   | *        | *        | *        | *        | *        | *        |
| splB  | Serine protease SplB                        | *        | *        | n/a      | *        | *        | *        |
| sak   | Staphylokinase                              | *        | *        | *        | n/a      | *        | *        |
| spA   | Immunoglobulin G-binding protein A          | n/a      | *        | *        | *        | *        | *        |
| fnbA  | Fibronectin-binding protein A               | n/a      | *        | *        | *        | *        | *        |
| clfa  | Clumping factor A                           | *        | n/a      | *        | *        | n/a      | *        |
| entD  | Enterotoxin type D                          | *        | n/a      | *        | *        | n/a      | *        |
| sraP  | Serine-rich adhesin for platelets           | n/a      | n/a      | *        | *        | *        | n/a      |
| blaZ  | Beta-lactamase                              | *        | n/a      | n/a      | n/a      | *        | *        |
| lukEv | Leucotoxin LukEv                            | *        | n/a      | n/a      | *        | n/a      | *        |
| hylB  | Hyaluronate lyase                           | *        | *        | n/a      | n/a      | *        | n/a      |
| tst   | Toxic shock syndrome toxin-1                | n/a      | n/a      | n/a      | n/a      | *        | n/a      |
| pvl   | phage protein                               | n/a      | n/a      | n/a      | n/a      | n/a      | n/a      |

Table 18. Genes present in sample 1-6, based on the reference gene list. 


# 2023-08-28

## Contamination check (fastq-screen)

Contamination check was performed using fastq-screen on sample 1-13. 

Databse included S. Aureus, Homo Sapiens, Vectors, E Coli, S Epidermidis among others. 

No major contamination detected of the species included in the database.

Most samples had most of its reads mapped to S Aureus reference genome. 

Sample 5 and 10 only had 13.5 and 33.33% match with S aureus respectively. 

Sample 6 failed to be analysed with fastq-screen. 

# 2023-08-29

## Pairwise alignment (needle.py) - Sample 7-13


| Barcode07 | 1     | 2      | 3     | 4      |
|-----------|-------|--------|-------|--------|
| 1         | 100.0 | 98.8   | 45.0  | -98.8  |
| 2         | 98.8  | 100.0  | 46.1  | -100.1 |
| 3         | 45.0  | 46.1   | 100.0 | -82.9  |
| 4         | -98.8 | -100.1 | -82.9 | 100.0  |


| Barcode08 | 1     | 2     | 3     | 4     | 5     | 6     |
|-----------|-------|-------|-------|-------|-------|-------|
| 1         | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 99.9  |
| 2         | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 99.9  |
| 3         | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 99.9  |
| 4         | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 99.9  |
| 5         | 100.0 | 100.0 | 100.0 | 100.0 | 100.0 | 99.9  |
| 6         | 99.9  | 99.9  | 99.9  | 99.9  | 99.9  | 100.0 |


| barcode10  | 1     | 2     | 3     | 4     | 5     | 6     | 7     | 8     | 9     | 10    |
|----|-------|-------|-------|-------|-------|-------|-------|-------|-------|-------|
| 1  | 100.0 | 100.0 | 100.0 | 99.9  | 99.9  | 99.9  | 98.8  | 69.6  | 70.0  | 69.4  |
| 2  | 100.0 | 100.0 | 100.0 | 99.9  | 99.9  | 99.9  | 98.8  | 69.6  | 70.0  | 69.4  |
| 3  | 100.0 | 100.0 | 100.0 | 99.9  | 99.9  | 99.9  | 98.8  | 69.6  | 70.0  | 69.4  |
| 4  | 99.9  | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 98.7  | 69.6  | 70.0  | 69.4  |
| 5  | 99.9  | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 98.7  | 69.6  | 70.0  | 69.4  |
| 6  | 99.9  | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 98.7  | 69.6  | 70.0  | 69.4  |
| 7  | 98.8  | 98.8  | 98.8  | 98.7  | 98.7  | 98.7  | 100.0 | 69.2  | 69.7  | 69.0  |
| 8  | 69.6  | 69.6  | 69.6  | 69.6  | 69.6  | 69.6  | 69.2  | 100.0 | 99.5  | 99.4  |
| 9  | 70.0  | 70.0  | 70.0  | 70.0  | 70.0  | 70.0  | 69.7  | 99.5  | 100.0 | 99.2  |
| 10 | 69.4  | 69.4  | 69.4  | 69.4  | 69.4  | 69.4  | 69.0  | 99.4  | 99.2  | 100.0 |


| barcode11 | 1     | 2     | 3     | 4     | 5     |
|-----------|-------|-------|-------|-------|-------|
| 1         | 100.0 | 100.0 | 100.0 | 100.0 | 62.0  |
| 2         | 100.0 | 100.0 | 100.0 | 100.0 | 62.0  |
| 3         | 100.0 | 100.0 | 100.0 | 100.0 | 62.0  |
| 4         | 100.0 | 100.0 | 100.0 | 100.0 | 62.0  |
| 5         | 62.0  | 62.0  | 62.0  | 62.0  | 100.0 |


| barcode12 | 1      | 2      | 3      | 4      | 5      | 6      | 7      | 8      |
|---|--------|--------|--------|--------|--------|--------|--------|--------|
| 1 | 100.0  | 100.0  | 24.1   | -1.5   | -16.2  | -86.3  | -128.1 | -253.6 |
| 2 | 100.0  | 100.0  | 24.1   | -1.5   | -16.2  | -86.3  | -128.1 | -253.6 |
| 3 | 24.1   | 24.1   | 100.0  | 70.7   | 53.9   | -56.6  | -74.3  | -218.0 |
| 4 | -1.5   | -1.5   | 70.7   | 100.0  | 82.3   | -37.5  | -52.4  | -203.5 |
| 5 | -16.2  | -16.2  | 53.9   | 82.3   | 100.0  | -25.1  | -38.8  | -194.5 |
| 6 | -86.3  | -86.3  | -56.6  | -37.5  | -25.1  | 100.0  | -5.0   | -156.1 |
| 7 | -128.1 | -128.1 | -74.3  | -52.4  | -38.8  | -5.0   | 100.0  | -102.5 |
| 8 | -253.6 | -253.6 | -218.0 | -203.5 | -194.5 | -156.1 | -102.5 | 100.0  |


| barcode13 | 1     | 2     | 3     | 4     | 5     | 6     |
|-----------|-------|-------|-------|-------|-------|-------|
| 1         | 100.0 | 99.9  | 99.9  | 99.9  | 99.9  | 99.9  |
| 2         | 99.9  | 100.0 | 99.9  | 99.9  | 99.9  | 99.9  |
| 3         | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 100.0 |
| 4         | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 100.0 |
| 5         | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 100.0 |
| 6         | 99.9  | 99.9  | 100.0 | 100.0 | 100.0 | 100.0 |


# 2023-09-05

## Plasmids extracted from contigs

All canu assemblies (barcode 01-13, excluding barcode 09), had their plasmids detected and extracted using web tool PlasmidFinder.

Sample 3,10 and 13 had no plasmids detected. 

The other files, fsa-files with plasmid-sequences and tsv-files with summaries, are uploaded to GitHub under the folder "Plasmids"

### Plasmids annotated with Prokka

All fsa-files annotated with Prokka only presented hypothetical protein. 

# 2023-12-18

*All 21 samples were given their correct sample name
*The raw data was assembled in Geneious using Flye
* The contigs (fasta files) were annotated using prokka
* Abundance of relevant genes were checked using find_genes_updated.py

## Prokka results (--evalue 1e-6)

| Gene  | Product                                     | 16_02_70 | 16_02_70_b | 176_22_08 | 193_66 | 193_66_Naxtra | 193 | 196 | 196E | 209_67 | 209_79 | 5209 | 6131 | 8530 | 17791 | 25923_78 | 25923_81 | AMB-81-3 | CAMP1 | COVAN1 | R3811 | US1000 |
|-------|---------------------------------------------|----------|------------|-----------|--------|---------------|-----|-----|------|--------|--------|------|------|------|-------|----------|----------|----------|-------|--------|-------|--------|
| hlgB  | Gamma-hemolysin component B                 | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| sspA  | Glutamyl endopeptidase                      | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| sspB  | Staphopain B                                | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| sspC  | Staphostatin B                              | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| aroE  | Shikimate dehydrogenase (NADP(+))           | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| gmk   | Guanylate kinase                            | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| femB  | Aminoacyltransferase FemB                   | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| icaA  | Poly-beta-1                                 | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| fnbB  | Fibronectin-binding protein B               | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| katA  | Catalase                                    | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| gyrA  | DNA gyrase subunit A                        | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| gyrB  | DNA gyrase subunit B                        | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| hlgC  | Gamma-hemolysin component C                 | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| nuc   | Thermonuclease                              | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| hlb   | Phospholipase C                             | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| hldD  | ADP-L-glycero-D-manno-heptose-6-epimerase   | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| lipA  | Lipase                                      | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| femA  | Aminoacyltransferase FemA                   | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| hly   | Alpha-hemolysin                             | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| entA  | Enterotoxin type A                          | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| msrA  | Peptide methionine sulfoxide reductase MsrA | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| tetA  | Tetracycline resistance protein             | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| arcC  | Carbamate kinase                            | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| glpF  | Glycerol uptake facilitator protein         | *        | *          | *         | *      | *             | *   | *   | *    | *      | n/a    | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | *      |
| pta   | Phosphate acetyltransferase                 | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | n/a      | *        | *        | *     | *      | *     | *      |
| mecA  | Adapter protein MecA                        | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | n/a   | *      | *     | *      |
| spA   | Immunoglobulin G-binding protein A          | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | *     | n/a    |
| tpi   | Triosephosphate isomerase                   | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | n/a      | *        | *        | *     | *      | *     | *      |
| fnbA  | Fibronectin-binding protein A               | *        | *          | *         | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | *        | *        | *        | *     | *      | n/a   | n/a    |
| splB  | Serine protease SplB                        | *        | *          | *         | n/a    | n/a           | n/a | *   | *    | *      | *      | *    | *    | *    | *     | n/a      | *        | *        | *     | *      | *     | *      |
| sak   | Staphylokinase                              | *        | *          | n/a       | *      | *             | *   | *   | *    | *      | *      | *    | *    | *    | *     | n/a      | n/a      | *        | n/a   | *      | *     | *      |
| clfa  | Clumping factor A                           | *        | *          | n/a       | *      | *             | *   | *   | *    | *      | n/a    | *    | n/a  | n/a  | *     | *        | n/a      | n/a      | *     | n/a    | *     | *      |
| lukEv | Leucotoxin LukEv                            | *        | *          | n/a       | n/a    | n/a           | n/a | *   | *    | *      | *      | *    | *    | n/a  | *     | n/a      | n/a      | n/a      | *     | n/a    | *     | *      |
| sraP  | Serine-rich adhesin for platelets           | *        | *          | n/a       | *      | *             | *   | *   | *    | n/a    | n/a    | n/a  | n/a  | n/a  | n/a   | *        | n/a      | *        | *     | n/a    | *     | n/a    |
| hylB  | Hyaluronate lyase                           | n/a      | n/a        | *         | n/a    | n/a           | n/a | n/a | n/a  | *      | *      | *    | *    | *    | n/a   | *        | n/a      | *        | *     | *      | n/a   | *      |
| entD  | Enterotoxin type D                          | n/a      | n/a        | n/a       | *      | *             | *   | *   | *    | *      | *      | *    | n/a  | n/a  | *     | n/a      | n/a      | n/a      | *     | n/a    | n/a   | *      |
| blaZ  | Beta-lactamase                              | n/a      | n/a        | n/a       | n/a    | n/a           | n/a | *   | *    | n/a    | n/a    | n/a  | n/a  | n/a  | *     | n/a      | n/a      | *        | n/a   | n/a    | *     | *      |
| tst   | Toxic shock syndrome toxin-1                | n/a      | n/a        | n/a       | n/a    | n/a           | n/a | n/a | n/a  | n/a    | n/a    | n/a  | *    | n/a  | n/a   | n/a      | n/a      | *        | n/a   | n/a    | n/a   | n/a    |
| pvl   | phage protein                               | n/a      | n/a        | n/a       | n/a    | n/a           | n/a | n/a | n/a  | n/a    | n/a    | n/a  | n/a  | n/a  | n/a   | n/a      | n/a      | n/a      | n/a   | n/a    | n/a   | n/a    |

_Table 19. Looks in genes_sorted_all.csv to see all samples._