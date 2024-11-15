Welcome to the 🔥🌿🐦🔥 PhyloPHoeNIx wiki!

⁠PhyloPHoeNIx was built and is maintained by the **CDC's [Division of Healthcare Quality Promotion (DHQP)](https://www.cdc.gov/ncezid/divisions-offices/about-dhqp.html?CDC_AAref_Val=https://www.cdc.gov/ncezid/dhqp/index.html)** to standardize pathogen surveillance and support public health laboratories in their genomic analysis. Next generation sequencing (NGS) is a powerful tool to aid in characterization, prevention and control of bacteria that cause healthcare-associated infections (HAIs) - this includes surveillance, outbreak investigations, molecular epidemiology, transmission patterns, and virulence mechanisms, including antimicrobial resistance (AR) mechanisms.

CDC’s Antimicrobial Resistance Laboratory Network ([AR Lab Network](https://www.cdc.gov/drugresistance/laboratories.html)) mission is to rapidly detect emerging and novel antimicrobial resistance threats. PhyloPHoeNIx was developed to advance these objectives. Specifically, it is meant to seamlessly integrate with its companion pipeline, PHoeNIx (Portable Healthcare Nextgen Informatics pipeline). PHoeNIx analysis includes quality control, assembly, taxonomic identification, sequence typing (MLST), plasmid replicons, antimicrobial resistance gene identification, and hypervirulence gene identification.

PhyloPHoeNIx takes in a [PHoeNIx style output directory](https://github.com/CDCgov/phoenix/wiki/Running-PHoeNIx#output-file-structure) or samplesheet with the location of samples that have already be run through PHoeNIx and was designed for use with pathogens causing healthcare-associated bacterial infections. This comprehensive pipeline performs:
- Automation of DHQP's iterative outbreak analysis (runs analysis on all samples and when --by_st is passed also separates isolates by ST and runs each group through the analysis).  
- SNV (single-nucleotide variant) matrix creation  
- Phylogenetic tree building  
- Reports the % core genome used the SNV determination  

PhyloPHoeNIx generates several files that are compatible with downstream visualization tools like [Microreact](https://microreact.org/). PHoeNIx was developed to support bioinformatics capacity in public health laboratories. This pipeline is currently only available to run on CLI, but in the future support for Terra, Nextflow tower, and Illumina Connect Analysis will be added. Broad distribution of this tool will enhance both local public health capacity and national efficiency in utilizing WGS data for healthcare-associated infection (HAI) surveillance and investigation.

If you require assistance, please contact the DHQP Clinical and Environmental Microbiology Branch (CEMB) at HAISeq@cdc.gov. You can also contact us in the [Slack #phoenix-dev channel](https://staph-b-dev.slack.com/channels/phoenix-h-dev). Like PHoeNIx, PhyloPHoeNIx is a bioinformatics analysis pipeline built using [Nextflow](https://www.nextflow.io), a workflow tool to run tasks across multiple compute infrastructures in a portable manner. It uses containers making installation trivial and results highly reproducible. The [Nextflow DSL 2](https://www.nextflow.io/docs/latest/dsl2.html) implementation of this pipeline uses one container per process which makes it easier to maintain and update software dependencies. 

We highly encourage collaboration and welcome feedback on DHQP’s 🔥🌿🐦🔥 PhyloPHoeNIx pipeline. However, if you choose to fork the code, you are assuming responsibility for that new fork. The DHQP Clinical and Environmental Microbiology Branch does not guarantee the performance or results of any pipelines or scripts that have been forked or copied from this repo.  

Credits: 
* Jill Hagey [@jvhagey](jvhagey.github.io)
* Nick Vlachos [@nvlachos](https://github.com/nvlachos)
* Thao Masters [@masters-thao](https://github.com/masters-thao)
* Alyssa Kent [@Alyssa-Kent](https://github.com/Alyssa-Kent)