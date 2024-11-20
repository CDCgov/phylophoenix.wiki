The following files will be created with this pipeline:  

📦phylophoenix_output  
 ┣ 📂<ST>  
 ┃ ┣ 📂<sample_id>  
 ┃ ┃ ┣ 📜<sample_id>.bam   
 ┃ ┃ ┣ 📜<sample_id>_sorted.bam   
 ┃ ┃ ┣ 📜<sample_id>_consolidated.bcf    
 ┃ ┃ ┣ 📜<sample_id>_consolidated.bcf.csi      
 ┃ ┃ ┣ 📜<sample_id>_filtered_density.txt       
 ┃ ┃ ┣ 📜<sample_id>_freebayes_filtered.bcf    
 ┃ ┃ ┣ 📜<sample_id>_freebayes_filtered.bcf.csi       
 ┃ ┃ ┣ 📜<sample_id>_freebayes_filtered.vcf.gz     
 ┃ ┃ ┣ 📜<sample_id>_freebayes.vcf    
 ┃ ┃ ┣ 📜<sample_id>_mpileup.bcf      
 ┃ ┃ ┗ 📜<sample_id>_mpileup.vcf.gz 
 ┃ ┣ 📜<ST>_centroid_info.txt 
 ┃ ┣ 📜<ST>_cleaned_metadata.tsv  
 ┃ ┣ 📜<ST>_phylogeneticTree.newick  
 ┃ ┣ 📜<ST>_snvAlignment.phy  
 ┃ ┣ 📜<ST>_snvMatrix.tsv  
 ┃ ┣ 📜<ST>_vcf2core.tsv  
 ┃ ┣ 📜bam_line.txt  
 ┃ ┣ 📜consolidation_line.txt
 ┃ ┣ 📜filtered_density_all.txt  
 ┃ ┣ 📜filterStats.txt   
 ┃ ┣ 📜mappingQuality.txt   
 ┃ ┣ 📜new_invalid_positions.bed  
 ┃ ┗ 📜phylogeneticTreeStats.txt  
 ┣ 📂ST_SampleSheets
 ┃ ┗ <ST>_samplesheet.csv
 ┣ 📂pipeline_info
 ┃ ┣ 📜execution_report_<date>.html 
 ┃ ┣ 📜execution_timeline_<date>.html     
 ┃ ┣ 📜execution_trace_<date>.txt   
 ┃ ┣ 📜pipeline_dag_<date>.html   
 ┃ ┣ 📜samplesheet.valid.csv
 ┃ ┗ 📜software_versions.yml    
 ┣ 📜Directory_samplesheet.csv   
 ┣ 📜SNVPhyl_GRiPHin_Summary.xlsx  
 ┗ 📜GRiPHin_Summary.xlsx  
 

# Outputs

## Output file structure

The project level output (phx_output is the project folder) of PHoeNIx is structured like the following: 

📦phylophoenix_output  
 ┣ 📂<ST>  
 ┃ ┣ 📂<sample_id>  
 ┃ ┃ ┣ 📜<sample_id>.bam   
 ┃ ┃ ┣ 📜<sample_id>_sorted.bam   
 ┃ ┃ ┣ 📜<sample_id>_consolidated.bcf    
 ┃ ┃ ┣ 📜<sample_id>_consolidated.bcf.csi      
 ┃ ┃ ┣ 📜<sample_id>_filtered_density.txt       
 ┃ ┃ ┣ 📜<sample_id>_freebayes_filtered.bcf    
 ┃ ┃ ┣ 📜<sample_id>_freebayes_filtered.bcf.csi       
 ┃ ┃ ┣ 📜<sample_id>_freebayes_filtered.vcf.gz     
 ┃ ┃ ┣ 📜<sample_id>_freebayes.vcf    
 ┃ ┃ ┣ 📜<sample_id>_mpileup.bcf      
 ┃ ┃ ┗ 📜<sample_id>_mpileup.vcf.gz 
 ┃ ┣ 📜<ST>_centroid_info.txt 
 ┃ ┣ 📜<ST>_cleaned_metadata.tsv  
 ┃ ┣ 📜<ST>_phylogeneticTree.newick  
 ┃ ┣ 📜<ST>_snvAlignment.phy  
 ┃ ┣ 📜<ST>_snvMatrix.tsv  
 ┃ ┣ 📜<ST>_vcf2core.tsv  
 ┃ ┣ 📜bam_line.txt  
 ┃ ┣ 📜consolidation_line.txt
 ┃ ┣ 📜filtered_density_all.txt  
 ┃ ┣ 📜filterStats.txt   
 ┃ ┣ 📜mappingQuality.txt   
 ┃ ┣ 📜new_invalid_positions.bed  
 ┃ ┗ 📜phylogeneticTreeStats.txt  
 ┣ 📂ST_SampleSheets
 ┃ ┗ <ST>_samplesheet.csv
 ┣ 📂pipeline_info
 ┃ ┣ 📜execution_report_<date>.html 
 ┃ ┣ 📜execution_timeline_<date>.html     
 ┃ ┣ 📜execution_trace_<date>.txt   
 ┃ ┣ 📜pipeline_dag_<date>.html   
 ┃ ┣ 📜samplesheet.valid.csv
 ┃ ┗ 📜software_versions.yml    
 ┣ 📜Directory_samplesheet.csv   
 ┣ 📜SNVPhyl_GRiPHin_Summary.xlsx  
 ┗ 📜GRiPHin_Summary.xlsx

## Output File Overview

The following are an explanation of the files that are output:
 
* [SNVPhyl](#SNVPhyl Programs) - Output of FastANI and Mash dist
  * [AMRFinder](#AMRFinder) - Output of FastANI and Mash dist
  * [assembly](#assembly) - Assembly output from SPADes and filtering/header renaming steps. 
* [annotation](#annotation) - Annotation output from PROKKA. 
* [BUSCO](#busco---only-run-with--entry-cdc_phoenix) - Output from BUSCO run on scaffolds summarizing assembly completeness.
* <ST> - this contains all the files produced for this Sequence type
  * [gamma_ar](#gamma) - Output of GAMMA hits from curated AR database
  * [gamma_hv](#gamma) - Output of GAMMA hits from hypervirulence gene database
  * [gamma_pf](#gamma) - Output of GAMMA-S hits from plasmid finder database
* Kraken2
  * [kraken2_trimd](#kraken2) - Output of Kraken2 run on trimmed reads and Krona plots
  * [kraken2_asmbld](#kraken2) - Output of Kraken2 run on the assembly and Krona plots
  * [kraken2_asmbld_weighted](#kraken2) - Output of Kraken2 run on the assembly weighted by sequence length and Krona plots
* [mlst](#mlst) - Output of MLST scans for assembly files against traditional PubMLST typing schemes
* [qc_stats](#qc_stats) - Output of fastqc on trimmed reads, BBDUK log (remove adapters and PhiX reads) and Fastp summary file `_trimmed_read_counts.txt`
* [Sample Specific Files](#sample-specific-files) - Files that summarize the results for a sample 
* [Run Specific Files](#run-specific-files) - Files that summarizes output *A good first place to start*
* [MultiQC](#multiqc) - Aggregate report describing results and FastQC from the whole pipeline
* [Pipeline information](#pipeline-information) - Report metrics generated during the workflow execution

### ANI

<details markdown="1">
<summary>Output files</summary>

* `ANI/`
    * `*_REFSEQ_[date].ani.txt`: Output of FastANI. Which shows the ANI estimate between the assembly and the top 20 closest genomes (determined via the mash distance). The remaining columns are the ANI estimate, the number of genomes that were aligned as orthologous matches, and the total sequence fragments from the assembly. For further details see the [FastANI documentation](https://github.com/ParBLiSS/FastANI#an-example-run).
    * `ANI/fastANI`
       * `*_REFSEQ_[date].fastANI.txt`: This is a reformatted version of `*.ani.txt` that list matches in order of ANI and includes the top match information as the first line of the file to be extracted in downstream processes for reporting. 
    * `ANI/mash_dist `
       * `*_REFSEQ_[date].txt`: output of mash distance.F or further details see the [Mash documentation](https://mash.readthedocs.io/en/latest/distances.html)
       * `*_REFSEQ_[date]_best_MASH_hits.txt`: A list of the top 20 matches found via mash dist that is past to FastANI to calculate 

</details>

[FastANI](https://github.com/ParBLiSS/FastANI) FastANI is developed for fast alignment-free computation of whole-genome Average Nucleotide Identity (ANI). ANI is defined as mean nucleotide identity of orthologous gene pairs shared between two microbial genomes. FastANI avoids expensive sequence alignments and uses [Mashmap](https://github.com/marbl/MashMap) as its MinHash based sequence mapping engine to compute the orthologous mappings and alignment identity estimates.

### AMRFinder

<details markdown="1">
<summary>Output files</summary>

* `AMRFinder/`
    * `*_AMRFinder_Organism.csv`: This file just contains the organism (if found) to be passed to amrfinder using the `--organism` parameter. Read more about the organism option in [AMRFinder's documentation](https://github.com/ncbi/amr/wiki/Running-AMRFinderPlus#--organism-option).
    * `*_all_mutations.tsv`: File generated by passing `--mutation_all` argument to AMRFinder read more about the mutation option in [AMRFinder's documentation](https://github.com/ncbi/amr/wiki/Running-AMRFinderPlus#less-frequently-used-options). 
    * `*_all_genes.tsv`: The AR gene calls by AMRFinder. Only the point mutations are reported in `Phoenix_Output_Report.tsv`.

</details>

[AMRFinder](https://github.com/ncbi/amr/wiki) AMRFinder and the accompanying database identify acquired antimicrobial resistance genes in bacterial protein and/or assembled nucleotide sequences as well as known resistance-associated point mutations for several taxa. AMRFinderPlus has added select members of additional classes of genes such as virulence factors, biocide, heat, acid, and metal resistance genes.

### Assembly

<details markdown="1">
<summary>Output files</summary>

* `assembly/`
    * `*.assembly.gfa.gz`: Contains SPAdes assembly graph and scaffolds paths in [GFA 1.0 format](https://github.com/GFA-spec/GFA-spec/blob/master/GFA1.md)
    * `*.bbmap_filtered.log`: The log file of bbmap which is used to remove scaffolds that have <500bp
    * `*.contigs.fa.gz`: Contains contigs generated by SPAdes
    * `*.filtered.scaffolds.fa.gz`: Scaffolds file that has <500bp sequences remove.
    * `*.renamed.scaffolds.fa.gz`: Same as the `*.filtered.scaffolds.fa.gz` file, but headers contain the sample name.
    * `*.scaffolds.fa.gz`: Contains scaffolds generated by SPAdes 
    * `*.spades.log`: SPAdes log

</details>

### Annotation

<details markdown="1">
<summary>Output files</summary>

* `annotation/`
    * `*.faa`: Protein FASTA file of the translated CDS sequences.
    * `*.fna`: Nucleotide FASTA file of the input contig sequences.
    * `*.gff`: This is the master annotation in GFF3 format, containing both sequences and annotations. It can be viewed directly in Artemis or IGV.

</details>

PROKKA – ⚡ ♒ Rapid prokaryotic genome annotation – Whole genome annotation is the process of identifying features of interest in a set of genomic DNA sequences, and labelling them with useful information. Prokka is a software tool to annotate bacterial, archaeal and viral genomes quickly and produce standards-compliant output files. For further reading and documentation see [PROKKA Output Details](https://github.com/tseemann/prokka#output-files).  

### BUSCO - only run with `-entry CDC_PHOENIX`

BUSCO output is based on evolutionarily-informed expectations of gene content of near-universal single-copy orthologs, thus the BUSCO metric is complementary to technical metrics like N50.

<details markdown="1">
<summary>Output files</summary>

* `BUSCO/`
    * `*-auto-busco.batch_summary.txt`: 
    * `short_summary.generic.*.filtered.scaffolds.fa.json`: Contains a summary of the results in JSON form.
    * `short_summary.generic.*.filtered.scaffolds.fa.txt`: Contains a plain text summary of the results in BUSCO notation.
    * `short_summary.specific.*.filtered.scaffolds.fa.json`: Contains a summary of the results in JSON form.
    * `short_summary.specific.*.filtered.scaffolds.fa.txt`: Contains a plain text summary of the results in BUSCO notation.

</details>

For further reading and documentation see the [BUSCO Users Guide](https://busco.ezlab.org/busco_userguide.html#outputs).

### Fastp

<details markdown="1">
<summary>Output files</summary>

* `fastp_trimd/`
    * `*.fastp.html`: Html output of fastp run on raw reads.
    * `*.fastp.json`: Same as the html output, just in json format
    * `*.singles.fastq.gz`: Unpaired reads that passed the QC filters when running fastp on the raw reads.
    * `*_1.trim.fastq.gz`: Forward reads from paired-end reads that passed the QC filters of fastp. 
    * `*_2.trim.fastq.gz `: Reverse reads from paired-end reads that passed the QC filters of fastp. 
    * `*_singles.fastp.html`: Html output of fastp run on unpaired reads.
    * `*_singles.fastp.json`: Same as the html output, just in json format.

</details>

FastP is a tool designed to provide fast all-in-one preprocessing for FastQ files. This tool is developed in C++ with multithreading supported to afford high performance. For further reading and documentation see the [Fastp documentation](https://github.com/OpenGene/fastp#input-and-output).

### GAMMA

<details markdown="1">
<summary>Output files</summary>

* `gamma_ar/`
    * `*_ResGANNCBI_ResGANNCBI_[date]_srst2.gamma`: Output of GAMMA that are the best matches from the [curated AR gene database](https://github.com/CDCgov/phoenix/wiki/Pipeline-Overview#analysis-of-assembled-scaffolds--500bps).
    * `*_ResGANNCBI_ResGANNCBI_[date]_srst2.psl`: blat output in psl format
* `gamma_hv/`
    * `*_HyperVirulence_ResGANNCBI_[date].gamma`: Output of GAMMA that are the best matches from the [hypervirulence database](https://github.com/CDCgov/phoenix/wiki/Pipeline-Overview#analysis-of-assembled-scaffolds--500bps).
    * `*_HyperVirulence_ResGANNCBI_[date].psl`: blat output in psl format
* `gamma_pf/`
    * `*_PF-Replicons_ResGANNCBI_[date].gamma`: Output of GAMMA-S that are the best matches from the [plasmid finder database](https://github.com/CDCgov/phoenix/wiki/Pipeline-Overview#analysis-of-assembled-scaffolds--500bps) without translating them. 
    * `*_PF-Replicons_ResGANNCBI_[date].psl`: blat output in psl format

</details>

GAMMA (Gene Allele Mutation Microbial Assessment) is a command line tool that finds gene matches in microbial genomic data using protein coding (rather than nucleotide) identity, and then translates and annotates the match by providing the type (i.e., mutant, truncation, etc.) and a translated description (i.e., Y190S mutant, truncation at residue 110, etc.). Because microbial gene families often have multiple alleles and existing databases are rarely exhaustive, GAMMA is helpful in both identifying and explaining how unique alleles differ from their closest known matches. GAMMA-S (Gene Allele Mutation Microbial Assessment-Sequence) finds best matches from a gene database without translating them--so it will find the best match by nucleotides, rather by the translated protein sequence. For further reading and documentation see the [GAMMA's github](https://github.com/rastanton/GAMMA).

### Kraken2

<details markdown="1">
<summary>Output files</summary>

* `kraken2_asmbld/`
    * `krona/`
      * `*_asmbld.html`: Interactive hierarchical chart of kraken2's taxa calls on the assembly that can be viewed with any modern web browser.
      * `*_asmbld.krona`: Krona file used to make the `*_asmbld.html` file.
    * `*.asmbld_summary.txt`: The kraken2 best hit for the scaffolds. 
    * `*.classified.fasta.gz`: The sequences that were able to be classified by kraken2. 
    * `*.kraken2_asmbld.classifiedreads.txt`: [Standard Kraken2 output](https://github.com/DerrickWood/kraken2/wiki/Manual#standard-kraken-output-format) on assembly scaffolds.
    * `*.kraken2_asmbld.report.txt`: [Kraken2 report](https://github.com/DerrickWood/kraken2/wiki/Manual#sample-report-output-format) for assembly scaffolds.
    * `*.mpa`: Converted Kraken report style output to a mpa (MetaPhlAn)-style TEXT file. Used downstream to collect final stats. 
    * `*.unclassified.fasta.gz`: The sequences that were unable to be classified by kraken2. 
* `kraken2_asmbld_weighted/`
    * `krona/`
      * `*_wtasmbld.html`: Interactive hierarchical chart of kraken2's taxa calls on the weighted assembly that can be viewed with any modern web browser.
      * `*_wtasmbld.krona`: Krona file used to make the `*_wtasmbld.html` file.
    * `*.kraken2_wtasmbld.report.txt`: [Kraken2 report](https://github.com/DerrickWood/kraken2/wiki/Manual#sample-report-output-format) for weighted assembly.
    * `*.wtasmbld_summary.txt`: The kraken2 best hit for the weighted assembly. 
* `kraken2_trimd/`
    * `krona/`
      * `*_trimd.html`: Interactive hierarchical chart of kraken2's taxa calls on the trimmed reads that can be viewed with any modern web browser.
      * `*_trimd.krona`: Krona file used to make the `*_trimd.html` file.
    * `*.classified_1.fasta.gz`: The forward reads that were able to be classified by kraken2. 
    * `*.classified_2.fasta.gz`: The reverse reads that were able to be classified by kraken2. 
    * `*.kraken2_trimd.classifiedreads.txt`: [Standard Kraken2 output](https://github.com/DerrickWood/kraken2/wiki/Manual#standard-kraken-output-format) on trimmed reads.
    * `*.kraken2_trimd.report.txt`: [Kraken2 report](https://github.com/DerrickWood/kraken2/wiki/Manual#sample-report-output-format) for trimmed reads.
    * `*.mpa`: Converted Kraken report style output to a mpa (MetaPhlAn)-style TEXT file. Used downstream to collect final stats. 
    * `*.trimd_summary.txt`: The kraken2 best hit for the trimmed reads. 
    * `*.unclassified_1.fasta.gz`: The forward reads that were unable to be classified by kraken2. 
    * `*.unclassified_2.fasta.gz`: The reverse reads that were unable to be classified by kraken2. 

</details>

Kraken2 is a taxonomic classification system using exact k-mer matches to achieve high accuracy and fast classification speeds. This classifier matches each k-mer within a query sequence to the lowest common ancestor (LCA) of all genomes containing the given k-mer. For further reading and documentation see the [Kraken2's github](https://github.com/DerrickWood/kraken2/wiki). Krona allows hierarchical data to be explored with zooming, multi-layered pie charts. The resulting interactive charts are self-contained and can be viewed with any modern web browser. For further reading and documentation see the [Krona's github](https://github.com/marbl/Krona/wiki).

### MLST

<details markdown="1">
<summary>Output files</summary>

* `mlst/`
    * All files will contain all schemes relevant to the identified taxonomy (e.g., Acinetobacter baumannii and Escherichia coli will have 2 schemes each)
    * `*.tsv`: Output of MLST that contains the filename, matching PubMLST scheme name, ST (sequence type), and allele IDs. 
      * This output has the following allele markers:  
        - '~' : full length novel allele  
        - '?' : partial match (>min_cov & > min_ID). Default min_cov = 10, Default min_ID=95%  
        - '-' : Allele is missing  

Example output of a novel allele:
```
source_file  Database  ST  locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 lous_9  locus_10
sample_A.filtered.scaffolds.fa   koxytoca        -       gapA(16)        infB(~28)       mdh(63) pgi(~37)        phoE(~7)        rpoB(20)        tonB(40?)
```

Example output of a partial allele match:
```
source_file  Database  ST  locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 lous_9  locus_10
sample_B.filtered.scaffolds.fa   klebsiella      -     gapA(3) infB(3?) mdh(1)  pgi(1)  phoE(1) rpoB(1) tonB(79)
```

Example output of missing allele:
```
source_file  Database  ST  locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 lous_9  locus_10
sample_C.filtered.scaffolds.fa   klebsiella      -     gapA(3) infB(3) mdh(-)  pgi(1)  phoE(1) rpoB(1) tonB(79)
```

   * `*_srst2.mlst`: Output of srst2 MLST that contains Sample, database, ST, mismatches, uncertainty, depth, maxMAF as well as all loci for the sample/database.  
     - This output has the following allele markers:  
        - '*' : Full length match with 1+ SNP (Novel)
        - '?' : edge depth is below N or average depth is below X (Default edge_depth = 2, Default average_depth = 5) 
        - '-' : No allele assigned, usually because no alleles achieved >90% coverage

Example of novel allele:
```
Sample  database        ST      mismatches      uncertainty     depth   maxMAF  locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 locus_9 locus_10
sample_D Klebsiella_pneumoniae   NF*     phoE_594/1snp   -       28.0804285714   0.25    gapA(3) infB(3) mdh(88) pgi(1)  phoE(594*)      rpoB(1) tonB(79)
```

Example output of low edge depth allele:
```
Sample  database        ST      mismatches      uncertainty     depth   maxMAF  locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 locus_9 locus_10
sample_E Klebsiella_pneumoniae   NF*?    gapA_178/31holes;mdh_88/19holes;pgi_1/1snp;phoE_594/2snp7holes;tonB_79/24holes  gapA_178/edge0.0;infB_3/edge1.0;mdh_88/edge0.0;pgi_1/edge1.0;phoE_594/edge1.0;tonB_79/edge0.0   4.65714285714   0.5 gapA(178*?)      infB(3?)        mdh(88*?)       pgi(1*?)        phoE(594*?)     rpoB(1) tonB(79*?)
```

Example output of missing allele:
```
Sample  database        ST      mismatches      uncertainty     depth   maxMAF  locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 locus_9 locus_10
sample_F Escherichia_coli#1      10      0       -       32.0842857143   0.0666666666667 adk(10) fumC(11)        gyrB(4) icd(8)  mdh(8)  purA(8) recA(2)
sample_F Escherichia_coli#2      NF       0       -       24.11425        0.1     dinB(8) icdA(-) pabB(7) polB(3) putP(7) trpA(1) trpB(4) uidA(2)
```

   * `*_combined.tsv`: Combines output of MLST and srst2 MLST results, if available, and also simplifies reasoning if a type is not able to be assigned.
What the above isolates look like in _combined.tsv form.  

Examples of what above entries look like when passed through clean up script:
```
Sample  Source  Pulled on       Database        ST      locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 locus_9 locus_10
sample_A standard/srst2  2023-01-17      koxytoca     Novel_allele      gapA(16) infB(~28) mdh(63) pgi(~37) phoE(~7) rpoB(20) tonB(40?)
```

```
Sample  Source  Pulled on       Database        ST      locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 locus_9 locus_10
sample_B standard/srst2  2023-01-17      klebsiella     Novel_allele     gapA(3) infB(3?) mdh(1)  pgi(1)  phoE(1) rpoB(1) tonB(79)
```

```
Sample  Source  Pulled on       Database        ST      locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 locus_9 locus_10
sample_C standard/srst2  2023-01-17      klebsiella     Novel_allele     gapA(3) infB(3) mdh(-)  pgi(1)  phoE(1) rpoB(1) tonB(79)
```

```
Sample  Source  Pulled on       Database        ST      locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 locus_9 locus_10
sample_D srst2   2023-01-17      klebsiella      Novel_allele    gapA(3) infB(3) mdh(88) pgi(1)  phoE(594*)      rpoB(1) tonB(79)
sample_D standard        2023-01-17      klebsiella      258     gapA(3) infB(3) mdh(1)  pgi(1)  phoE(1) rpoB(1) tonB(79)
```

```
Sample  Source  Pulled on       Database        ST      locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 locus_9 locus_10
sample_E srst2   2023-01-17      klebsiella      Novel_allele    gapA(178*?)     infB(3?)        mdh(88*?)       pgi(1*?)        phoE(594*?)     rpoB(1) tonB(79*?)
sample_E standard        2023-01-17      klebsiella      258     gapA(3) infB(3) mdh(1)  pgi(1)  phoE(1) rpoB(1) tonB(79)
```

```
Sample  Source  Pulled on       Database        ST      locus_1 locus_2 locus_3 locus_4 locus_5 locus_6 locus_7 locus_8 locus_9 locus_10
sample_F standard/srst2  2023-01-17      ecoli_2(Pasteur)        Novel_allele       dinB(8) icdA(-) pabB(7) polB(3) putP(7) trpA(1) trpB(4) uidA(2)
sample_F standard/srst2  2023-01-17      ecoli(Achtman)  10      adk(10) fumC(11)        gyrB(4) icd(8)  mdh(8)  purA(8) recA(2)
```

```diff
- If both assembly (MLST) and read mlst (SRST2 MLST) are run and they don't agree, but they are still hitting to the same database, they will be placed on separate lines. If they do agree the source column (#2) will indicate it is a match.
```

</details>

[MLST](https://github.com/tseemann/mlst) scans assembly files against traditional PubMLST typing schemes.
[srst2_MLST](https://github.com/katholt/srst2) scans read files against traditional PubMLST typing schemes. 

### QC_Stats

<details markdown="1">
<summary>Output files</summary>

* `qc_stats/`
    * `*_fastqc.html`: FastQC report containing quality metrics.
    * `*_fastqc.zip`: Zip archive containing the FastQC report, tab-delimited data file and plot images.
    * `*.bbduk.log`: log file for the bbduk run.
    * `*_trimmed_read_counts.txt`: Parsed `*.fastp.json` on trimmed reads and single reads with custom stat calculations. 

</details>

[FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/) gives general quality metrics about your sequenced reads. It provides information about the quality score distribution across your reads, per base sequence content (%A/T/G/C), adapter contamination and overrepresented sequences. For further reading and documentation see the [FastQC help pages](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/Help/).

BBDUK was developed to combine most common data-quality-related trimming, filtering, and masking operations into a single high-performance tool. For further reading and documentation see [BBDUK's Manual](https://jgi.doe.gov/data-and-tools/software-tools/bbtools/bb-tools-user-guide/bbduk-guide/).

### QUAST

<details markdown="1">
<summary>Output files</summary>

* `quast/`
    * `*_report.tsv`: tab-separated version of the summary, suitable for spreadsheets.

</details>

[QUAST](http://quast.sourceforge.net/quast.html) QUAST evaluates genome assemblies. For further reading and documentation see [QUAST's Manual](http://quast.sourceforge.net/docs/manual.html#sec3).

### Raw Stats

<details markdown="1">
<summary>Output files</summary>

* `raw_stats/`
     * `*_raw_read_counts.txt`: Parsed `*.fastp.json` on raw reads and custom stat calculations.
     * `*_FAIry_synopsis.txt`: FAIry stands for "FASTQ file Assessment of Integrity". This report will describe if the raw fastq files are corrupted and if there is a difference in the number of reads in R1 and R2.

</details>

### srst2 - only run with `-entry CDC_PHOENIX`

<details markdown="1">
<summary>Output files</summary>

* `srst2/`
    * `*._fullgenes__[date]__results.txt`: STs will be printed in tab-delim format to a file called [outputprefix]__mlst__[db]__results.txt, output is explained further [here](https://github.com/katholt/srst2#mlst-results). 

</details>

SRST2 Short Read Sequence Typing for Bacterial Pathogens. For further reading and documentation see [SRST2's GitHub](https://github.com/katholt/srst2).

### Serotype Specific Files

<details markdown="1">
<summary>Output files</summary>
* `*_centroid_info.txt`: 
* `*_centroid_info.txt`: 
* `*_centroid_info.txt`: 
* `*_centroid_info.txt`: 
* `*_centroid_info.txt`: 
* `*_centroid_info.txt`: 
* `*_centroid_info.txt`: 
* `*_centroid_info.txt`: 
* `*_centroid_info.txt`: 
</details>

### Run Specific Files

<details markdown="1">
<summary>Output files</summary>

* `SNVPhyl_GRiPHin_Summary.xlsx`: An excel file that summaries the output of both PHoeNIx and Phylophoenix for all samples.  
  * **ID** - The name of the sample ID, which is determined from the samplesheet.
  * QC Metrics
    * **Minimum_QC_Check** - Either PASS or FAIL of the [Auto PASS/FAIL](https://github.com/CDCgov/phoenix/wiki/Pipeline-Overview#auto-passfail)
    * **Minimum_QC_Issues** - The reason(s) for the auto failing the sample
    * **Warnings** - Short descriptions of the warnings for the sample. Further details on the warnings can be viewed in the `*.synopsis` file. See [Pipeline Overview](https://github.com/CDCgov/phoenix/wiki/Pipeline-Overview#warnings) for details on the warnings.   
    * **Alerts** - Short descriptions of the alerts for the sample. Further details on the alerts can be viewed in the `*.synopsis` file. See [Pipeline Overview](https://github.com/CDCgov/phoenix/wiki/Pipeline-Overview#alerts) for details on the alerts. 
    * **Raw_Q30_R1[%]** - The percentage of raw R1 bp that are at >=Q30.  
    * **Raw_Q30_R2[%]** - The percentage of raw R2 bp that are at >=Q30.  
    * **Total_Raw_[reads]** - The total raw read count.  
    * **Paired_Trimmed_[reads]** - The total paired reads (R1 and R2) that passed the filter and QC process.  
    * **Total_Trimmed_[reads]** - The total paired reads (R1 and R2) and singletons that passed the filter and QC process. We use paired and singleton reads for assembly.  
    * **Estimated_Trimmed_Coverage** - Estimated coverage as determined by (total trimmed bases / assembly length).  
    * **GC[%]** - G/C % in the assembled genome.  
    * **Scaffolds** - The number of scaffolds in the genome that are >500bp, those <500bp were filtered out of downstream analysis.
    * **Assembly_Length** - Length of the assembled genome in base pairs.  
    * **Assembly_Ratio** - The calculated assembly ratio (assembly size / median genome size of species) with the sample's standard deviation. Standard deviation is only calculated when there are >=10 reference genomes for that taxa.  
    * **Assembly_StDev** - The standard deviation for species  Only standard deviation is only calculated when there are >=10 reference genomes for that taxa. 
  * Taxonomic Information
    * **Taxa_Source** - This column will say which method was used to determine taxonomy. PHoeNIx will assign taxonomy based on the best match from FastANI that compares genomes from RefSeq. If FastANI fails PHoeNIx will fall back on the taxonomic assignment from Kraken2_Weighted and if no assembly was created then it will use Kraken2_Trimd.  
    * **BUSCO_Lineage** - The number of scaffolds in the genome that are >500bp, those <500bp were filtered out of downstream analysis.
    * **BUSCO_%Match** - % of G/C in the assembled genome.
    * **Kraken_ID_Raw_Reads_%** - Taxa determined by running kraken2 on the cleaned reads. The percent of reads per genus/species is presented in parenthesis in next to the respective taxa level.
    * **Kraken_ID_WtAssembly_%** - Taxonomic assignment based on the assembly (scaffolds) and the % is generated by weighting the scaffolds by their length. The percent per genus/species is presented in parenthesis in next to the respective taxa level.
    * **FastANI_Organism** - The taxa (genus and species) IDed by FastANI. 
    * **FastANI_%ID** - Calculated % average nucleotide identity (ANI). ANI is the mean nucleotide identity of orthologous gene pairs shared between two microbial genomes.
    * **FastANI_%Coverage** - % of scaffolds in the query genome (your assembled genome) that aligned successfully to the reference sequence (the closest hit in RefSeq to your assembled genome as determined by mash). 
    * **Species_Support_ANI** - The genome in RefSeq that is the closest match to your assembled genome.
  * MLST Schemes
    * **Primary_MLST_Scheme** - Primary MLST scheme used.  
    * **Primary_MLST_Source** - The source of the primary MLST determination (assembly: MLST or reads: srst2).  
    * **Primary_MLST** - The sequence type based on primary MLST scheme.  
    * **Primary_MLST_Alleles** - Primary MLST alleles.  
    * **Secondary_MLST_Scheme** - If there is a secondary scheme it will be listed here.  
    * **Secondary_MLST_Source** - The source of the secondary MLST determination (assembly: MLST or reads: srst2).  
    * **Secondary_MLST** - If there was a secondary MLST scheme the sequence type.   
    * **Secondary_MLST_Alleles** - Secondary MLST alleles. 
  * **Antibiotic Resistance Genes**
    * **AR_Database** - The database used for identifying AR genes. Genes IDed by Gamma are filtered to require a minimum of 98% amino acid identity and a 90% length to be included in report. Similarly for SRST2, genes are filtered with a threshold of >=98% nucleotide identity and >=90% of the length to be included in the report.
    * The next series of columns are the details of each AR gene identified in the isolates. As an example column name, **blaPAO_1_AY083595_(beta-lactam)** translates to the name of the gene "blaPAO", accession "AY083595" and the drug class it confers resistance for "beta-lactam". If there is a gene identified via GAMMA that passes the filter it is reported as [%Nuc_Identity/%AA_Identity/%Coverage: Contig Number the gene is found on]. Similarly, SRST2 identified genes are reported as [%Nuc_Identity/%Coverage]. 
  * **Hypervirulence_Genes**
    * **HV_Database** - The database used for identifying Hypervirulence genes.
    * The next series of columns are the details of each Hypervirulence genes. These will have the same structured output to the AR genes (i.e. [%Nuc_Identity/%AA_Identity/%Coverage: Contig Number the gene is found on]). There is no filter for the quality of these hits!
  * **Plasmid_Incompatibility_Replicons**
    * **Plasmid_Replicon_Database** - The database used for identifying plasmid incompatibility replicons.
    * The next series of columns are the details of each plasmid incompatibility replicons identified. These will have the same structured output to the AR and hypervirulence genes (i.e. [%Nuc_Identity/%Coverage: Contig Number the gene is found on]).
* `Directory_samplesheet.csv`: This file contains the best taxa id. The number after the ":" is the NCBI assigned taxID for easy lookup. This is an example output: 


(https://cdcpartners.sharepoint.com/:b:/r/sites/NCEZID/DHQP/ARLN/Lab%20Testing%20Guidance/HAI_AR/Guidance%20documents/WGS%20of%20HAI%20AR%20Pathogens/General-Guidance-for-WGS-of-HAI-AR-Pathogens_v2.pdf?csf=1&web=1&e=wHFt3I).

</details>

### MultiQC

<details markdown="1">
<summary>Output files</summary>

* `multiqc/`
    * `multiqc_report.html`: a standalone HTML file that can be viewed in your web browser.
    * `multiqc_data/`: directory containing parsed statistics from the different tools used in the pipeline.
    * `multiqc_plots/`: directory containing static images from the report in various formats.

</details>

[MultiQC](http://multiqc.info) is a visualization tool that generates a single HTML report summarizing all samples in your project. Most of the pipeline QC results are visualized in the report and further statistics are available in the report data directory.

Results generated by MultiQC collate pipeline QC from supported tools e.g. FastQC. The pipeline has special steps which also allow the software versions to be reported in the MultiQC output for future traceability. For more information about how to use MultiQC reports, see <http://multiqc.info>.

### Pipeline information

<details markdown="1">
<summary>Output files</summary>

* `pipeline_info/`
    * Reports generated by Nextflow: `execution_report.html`, `execution_timeline.html`, `execution_trace.txt` and `pipeline_dag.dot`/`pipeline_dag.svg`.
    * Reports generated by the pipeline: `pipeline_report.html`, `pipeline_report.txt` and `software_versions.yml`. The `pipeline_report*` files will only be present if the `--email` / `--email_on_fail` parameter's are used when running the pipeline.
    * Reformatted samplesheet files used as input to the pipeline: `samplesheet.valid.csv`.

</details>

[Nextflow](https://www.nextflow.io/docs/latest/tracing.html) provides excellent functionality for generating various reports relevant to the running and execution of the pipeline. This will allow you to troubleshoot errors with the running of the pipeline, and also provide you with other information such as launch commands, run times and resource usage.