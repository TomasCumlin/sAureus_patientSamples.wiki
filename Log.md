# Before July 2023
# Flye Assembly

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