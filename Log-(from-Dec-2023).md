_This log is for all bioinformatic work starting December 2023. All 21 samples have been sequenced at this point._

## 2023-12-06 (trimming, filtering and de novo assembly)

* All 21 samples were processed in Geneious Prime
* Trimming: BBDuk, trimmed from both ends, minimum quality score: 10, discard reads shorter than 10.
* Remove duplicates
* De novo assembly using Flye

## 2023-12-18 (Annotation using Prokka)

Prokka was used to annotate the contigs. Adjusting the e-value did not change number of genes detected in the samples. It is uncertain if Prokka is available to detect all genes of interest, if there is any mutations/sequencing errors. It has been concluded to manually annotate the samples in Geneious Prime instead.

[Prokka results](https://github.com/TomasCumlin/sAureus_patientSamples/wiki/Log#2023-12-18)


## 2023-12-20 (QC with CheckM)

| Sample        | marker lineage    | # genomes | Completeness (%) | Contamination (%) | GC     | Genome size | contigs | Longest contig | N50 (contigs) |
|---------------|-------------------|-----------|------------------|-------------------|--------|-------------|---------|----------------|---------------|
|   176_22_08   | g__Staphylococcus |        45 |            99,51 |              0,24 | 32,90% |     2761887 |       8 |         802430 |        791950 |
|      193      | g__Staphylococcus |        45 |            99,51 |              0,08 | 32,86% |     2807167 |       2 |        2803563 |       2803563 |
|     193_66    | g__Staphylococcus |        45 |            99,51 |              0,64 | 32,88% |     2824928 |       2 |        2821312 |       2821312 |
|   16_02_70_b  | g__Staphylococcus |        45 |            99,51 |              0,08 | 32,85% |     2907442 |       3 |        2894885 |       2894885 |
|      196      | g__Staphylococcus |        45 |            99,51 |              0,08 | 32,82% |     2829276 |       3 |        2798278 |       2798278 |
|    16_02_70   | g__Staphylococcus |        45 |            99,51 |              0,08 | 32,79% |     2879089 |       8 |         886378 |        859894 |
|      196E     | g__Staphylococcus |        45 |            99,51 |              0,08 | 32,79% |     2824174 |       3 |        2793176 |       2793176 |
|     17791     | g__Staphylococcus |        45 |            99,51 |              0,08 | 32,81% |     2859153 |       5 |        2821855 |       2821855 |
|    25923_78   | k__Bacteria       |      5449 |            93,86 |             29,62 | 32,78% |     3403632 |     941 |          17992 |          3836 |
|     209_67    | k__Bacteria       |      5449 |           100,00 |            204,23 | 39,35% |    10776720 |     452 |         396200 |         60821 |
| 196_66_Naxtra | g__Staphylococcus |        45 |            99,51 |              0,08 | 32,89% |     2812552 |       2 |        2808428 |       2808428 |
|      6131     | g__Staphylococcus |        45 |            99,23 |              0,78 | 32,88% |     2751446 |       9 |        1026129 |       1024477 |
|      5209     | g__Staphylococcus |        45 |            99,51 |              0,08 | 32,89% |     2776130 |       2 |        2772571 |       2772571 |
|    25923_81   | g__Staphylococcus |        45 |            98,99 |              5,12 | 32,81% |     2976342 |      73 |         375691 |         69929 |
|     209_79    | g__Staphylococcus |        45 |            89,83 |             11,38 | 32,87% |     2921320 |     313 |          68743 |         14914 |
|      8530     | g__Staphylococcus |        45 |            99,51 |              0,22 | 32,93% |     2890150 |       5 |        2076439 |       2076439 |
|    AMB-81-3   | g__Staphylococcus |        45 |            99,51 |              0,50 | 32,82% |     2907247 |       6 |        2830788 |       2830788 |
|     CAMP1     | g__Staphylococcus |        45 |            98,71 |              2,33 | 32,73% |     2793850 |     129 |         116791 |         39613 |
|     US1000    | g__Staphylococcus |        45 |            99,51 |              0,08 | 32,79% |     2753605 |       3 |        2722590 |       2722590 |
|     COVAN1    | g__Staphylococcus |        45 |            99,51 |              0,22 | 32,91% |     2879852 |       3 |        2848852 |       2848852 |
|     R3811     | g__Staphylococcus |        45 |            95,73 |             10,58 | 32,79% |     3134767 |     362 |          80476 |         13461 |

_Table 1. Summary results from the CheckM analysis._
