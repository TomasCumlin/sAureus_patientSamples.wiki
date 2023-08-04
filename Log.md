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

|   |    1 |    2 |    3 |    4 |    5 |    6 |
|---|-----:|-----:|-----:|-----:|-----:|-----:|
| 1 |  100 | 99,8 | 99,9 | 99,9 | 99,9 | 99,9 |
| 2 | 99,8 |  100 | 99,9 | 99,9 | 99,9 | 99,8 |
| 3 | 99,9 | 99,9 |  100 |  100 |  100 | 99,9 |
| 4 | 99,9 | 99,9 |  100 |  100 |  100 | 99,9 |
| 5 | 99,9 | 99,9 |  100 |  100 |  100 | 99,9 |
| 6 | 99,9 | 99,8 | 99,9 | 99,9 | 99,9 |  100 |

Table 3. Pairwise alignments between the 16S copies of sample barcode3. 

The other samples are currently assembled with canu for more comparisons. 

# 2023-08-04
## Barcode01 (via canu)

### Blastn

Similar results to the 16S sequences extracted from various reference SA genomes.

### Pairwise alignment

| Barcode 1  |      |      |      |      |      |      |      |
|------------|------|------|------|------|------|------|------|
|            |    1 |    2 |    3 |    4 |    5 |    6 |    7 |
|          1 |  100 |  100 | 99,9 | 99,9 | 99,9 | 99,9 | 99,9 |
|          2 |  100 |  100 | 99,9 | 99,9 | 99,9 | 99,9 | 99,9 |
|          3 | 99,9 | 99,9 |  100 |  100 | 99,9 | 99,8 | 99,9 |
|          4 | 99,9 | 99,9 |  100 |  100 | 99,9 | 99,8 | 99,9 |
|          5 | 99,9 | 99,9 | 99,9 | 99,9 |  100 | 99,9 | 99,9 |
|          6 | 99,9 | 99,9 | 99,8 | 99,8 | 99,9 |  100 | 99,9 |
|          7 | 99,9 | 99,9 | 99,9 | 99,9 | 99,9 | 99,9 |  100 |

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

| Barcode 2 |      |      |      |      |      |      |      |
|-----------|------|------|------|------|------|------|------|
|           |    1 |    2 |    3 |    4 |    5 |    6 |    7 |
|         1 |  100 |  100 |  100 |  100 |  100 | 99,9 | 99,8 |
|         2 |  100 |  100 |  100 |  100 |  100 | 99,9 | 99,8 |
|         3 |  100 |  100 |  100 |  100 |  100 | 99,9 | 99,8 |
|         4 |  100 |  100 |  100 |  100 |  100 | 99,9 | 99,8 |
|         5 |  100 |  100 |  100 |  100 |  100 | 99,8 | 99,8 |
|         6 | 99,9 | 99,9 | 99,9 | 99,9 | 99,8 |  100 | 99,9 |
|         7 | 99,8 | 99,8 | 99,8 | 99,8 | 99,8 | 99,9 |  100 |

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