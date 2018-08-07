## Steps


![alt tag](https://github.com/alipirani88/variant_calling_pipeline/blob/master/pipeline.png)

Pipeline is divided into three individual steps(-steps option) which should be run in sequential order. 

**1. Variant Calling:** This step will run all standard variant calling steps on sample reads residing in input reads directory.

The possible options are:

Option ***All*** :  This will run all variant calling steps starting from read trimming to variant calling. 

Option ***clean,align,post-align,varcall,filter,stats*** :  This option will run variant calling steps starting from read trimming, alignment to reference genome, post-alignment format conversion, variant call/filter and finally generates mapping/variant statistics.

You can run a part of the pipeline by customizing the order of -steps argument. For example, to skip Trimmomatic cleaning part, run it with following options: "align,post-align,varcall,filter,stats" 


Note: The order of variant calling steps needs to be sequential. While skipping any of the steps, make sure those skipped steps finished without any errors.


**2. Preparing files for Core SNP extraction and diagnostic purposes:**


Option ***core_prep*** : Run this step before running the last core steps. This will generate all the intermediate data files required for core SNP matrix/consensus.


**3. Generate Core SNP consensus and data matrix for diagnostics plots:**

Option ***core*** : This step will generate core SNP/Indel Matrix and different types of consensus fasta files. Various data matrices will be generated during this step that can be used for diagnosing variant filter criterias and their impact on the overall distribution core variants. 

**4. Generate report and aggregate results for the pipeline:**

Option ***report*** : This step will aggregate and move final results to prefix_core_results directory under the output directory.

**5. Phylogenetic reconstruction and recombination filtering using FastTree/RAxML/Gubbins:**

Option ***tree*** : This step will generate FastTree/RAxML tree from pre-recombination filtered consensus files. If -gubbins option is set to yes, it will run gubbins on all final consensus files..

## Command line options

```

usage: variant_call.py [-h] -type TYPE -readsdir DIR -outdir OUTPUT_FOLDER
                       -index INDEX [-steps STEPS] -analysis ANALYSIS_NAME
                       [-config CONFIG] [-suffix SUFFIX]
                       [-filenames FILENAMES] [-cluster CLUSTER]
                       [-clean CLEAN] [-extract_unmapped EXTRACT_UNMAPPED]
                       [-datadir DATADIR] [-snpeff_db SNPEFF_DB]
                       [-debug_mode DEBUG_MODE] [-gubbins GUBBINS]

Variant Calling pipeline for Illumina PE/SE data.

optional arguments:
  -h, --help            show this help message and exit

Required arguments:
  -type TYPE            Type of reads: SE or PE
  -readsdir DIR         Path to Sequencing Reads Data directory. NOTE: Provide full/absolute path.
  -outdir OUTPUT_FOLDER
                        Output Folder Path ending with output directory name to save the results. Creates a new output directory path if it doesn't exist. NOTE: Provide full/absolute path.
  -index INDEX          Reference Index Name. Most Frequently used reference genomes index options: KPNIH1 | MRSA_USA_300 | MRSA_USA_100 | CDIFF_630 | paris Make sure the paths are properly set in config file
  -steps STEPS          Variant Calling Steps in sequential order.
                        1.   All: This will run all the steps starting from cleaning the reads to variant calling;
                        2.   clean,align,post-align,varcall,filter,stats : This will also run all steps starting from cleaning to variant calling. 
                        You can also run part of the pipeline by giving "align,post-align,varcall,filter,stats" which will skip the cleaning part.
                        The order is required to be sequential while using this option. Also, while skipping any of the step make sure you have results already present in your output folder.
                        3.   coverage_depth_stats: Run Only Depth of Coverage Stats module after cleaning and read mapping steps
                        4.   core_prep: Run this step before running the core steps. This will prepare the data required for generating core SNPs
                        5.   core: extract core snps and generate diagnostics plot data matrices to explore filtered snps.
  -analysis ANALYSIS_NAME
                        Unique analysis name that will be used as prefix to saving results and log files.

Optional arguments:
  -config CONFIG        Path to Config file, Make sure to check config settings before running pipeline
  -suffix SUFFIX        Fastq reads suffix such as fastq, fastq.gz, fq.gz, fq; Default: fastq.gz
  -filenames FILENAMES  fastq filenames with one single-end filename per line. 
                        If the type is set to PE, it will detect the second paired-end filename with the suffix from first filename. 
                        Useful for running variant calling pipeline on selected files in a reads directory or extracting core snps for selected samples in input reads directory. 
                        Otherwise the pipeline will consider all the samples available in reads directory.
  -cluster CLUSTER      Run variant calling pipeline in one of the four modes. Default: local. Suggested mode for core snp is cluster that will run all the steps in parallel with the available cores. Make sure to provide a large memory node for this option
                        The possible modes are: cluster/parallel-cluster/parallel-local/local
                        cluster: Runs all the jobs on a single large cluster. This will mimic the local run but rather on a large compute node.
                        parallel-cluster: Submit variant call jobs for each sample in parallel on compute nodes. This mode is no available for core snp extraction step.
                        parallel-local: Run variant call jobs for each sample in parallel locally.
                        local: Run variant call jobs locally.
                        Make Sure to check if the [scheduler] section in config file is set up correctly for your cluster.
  -clean CLEAN          clean up intermediate files. Default: OFF
  -extract_unmapped EXTRACT_UNMAPPED
                        Extract unmapped reads, assemble it and detect AMR genes using ariba
  -datadir DATADIR      Path to snpEff data directory
  -snpeff_db SNPEFF_DB  Name of pre-build snpEff database to use for Annotation
  -debug_mode DEBUG_MODE
                        yes/no for debug mode
  -gubbins GUBBINS      yes/no for running gubbins

```