This page contains information about the contents and usage of the repository.

Contents
===========
* [Dependencies](#Dependencies)
* [Usage and contents](#Usage-and-contents)
	* [CAMISIM](#CAMISIM)
	* [CAMISIM_input](#CAMISIM_input)
	* [metaphlan](#metaphlan)
	* [metaphlan_input](#metaphlan_input)
	* [metaphlan_output](#metaphlan_output)
	* [py_env](#py_env)
	* [scripts](#scripts)
	* [umap_embedding_data](#umap_embedding_data)
	* [umap_embedding_data_metaphlan](#umap_embedding_data_metaphlan)
	* [umap_input_data](#umap_input_data)
	* [umap_input_data_metaphlan](#umap_input_data_metaphlan)
	* [umap_plotting_data](#umap_plotting_data)

# Dependencies

## Operating System
The scripts have only been tested on [TSD](https://www.uio.no/tjenester/it/forskning/sensitiv/) and might fail to run on any other systems.

## Software
**The following software is required for the scripts to run:**

* #### [R 4.2.0](https://www.R-project.org/)
* #### [Python 3.8.6](https://www.python.org/)
* #### [Python 3.9.6](https://www.python.org/)
* #### [CAMISIM 1.3](https://github.com/CAMI-challenge/CAMISIM/)
* #### [SAMtools 1.14](https://doi.org/10.1093/gigascience/giab008)
* #### [Perl 5.34.0](https://www.oreilly.com/library/view/programming-perl-3rd/0596000278/)
* #### [Snakemake 5.8.2](https://doi.org/10.12688/f1000research.29032.2)
* #### [MetaPhlAn 4.0.6](https://www.nature.com/articles/s41587-023-01688-w)

**The following libraries were used with R version 4.2.0:**
* #### [tidyverse 2.0.0](https://joss.theoj.org/papers/10.21105/joss.01686)
* #### [vegan 2.6 - 2](https://CRAN.R-project.org/package=vegan)
* #### [glue 1.6.2](https://CRAN.R-project.org/package=glue)
* #### [patchwork 1.2.0](https://CRAN.R-project.org/package=patchwork)
* #### [mclust 6.1](https://mclust-org.github.io/book/)
* #### [ggpubr 0.6.0](https://cran.r-project.org/web/packages/ggpubr/index.html)
* #### [grid 4.2.0](https://www.R-project.org/)
* #### [gridExtra 4.2.0](https://www.R-project.org/)
* #### [GeometricMorphometricsMix](https://github.com/fruciano/GeometricMorphometricsMix)

**The following libraries were used with Python version 3.8.6:**
* #### [numpy 1.24.4](https://www.nature.com/articles/s41586-020-2649-2)
* #### [umap-learn 0.5.3](https://joss.theoj.org/papers/10.21105/joss.00861)
* #### [scipy 1.10.1](https://www.nature.com/articles/s41592-019-0686-2)
* #### [pandas 1.1.3](https://conference.scipy.org/proceedings/scipy2010/mckinney.html)
* #### [glob 3.8.6](https://www.python.org/)
* #### [os 3.8.6](https://www.python.org/)

**The following libraries were used with Python version 3.9.6:**
* #### [matplotlib 3.4.3](https://ieeexplore.ieee.org/document/4160265)
* #### [biopython 1.79](https://doi.org/10.1093/bioinformatics/btp163)
* #### [biom-format 2.1.12](https://doi.org/10.1186/2047-217X-1-7)
* #### [scikit-learn 1.0.1](http://jmlr.org/papers/v12/pedregosa11a.html)

# Usage and contents
Below the usage of the different scripts and directories are described

## CAMISIM
This directory contains the pipeline used to generate reads from predefined abundance profiles or _de-novo_. This directory contains all scripts needed to run the pipeline. Minor modifications were needed to make the pipeline run on TSD. The sub folder "config_files" contains the configuration files for the simulations executed in the current Master's thesis. 

The pipeline is created by Fritz et al. (Fritz*, Hofmann*, et al. (2019). CAMISIM: Simulating metagenomes and microbial communities. _Microbiome_, 2019, 7:17. doi:[10.1186/s40168-019-0633-6](https://doi.org/10.1186/s40168-019-0633-6). 

The CAMISIM repository is available [here](https://github.com/CAMI-challenge/CAMISIM)

## CAMISIM_input
This directory contains the input data and SLURM scripts needed to run the CAMISIM pipeline. Python 3.9.6 is used to execute the pipeline. Modules needed to run the pipeline on TSD are specified in the SLURM scripts.
* _genomes_to_id_all_MAGs.tsv_ 
	
	Tab separated data table. It maps genome ids with the file path to genomes.
	* Column 1: Genome id
	* Column 2: file path

* _metadata_all_MAGs.tsv_

	Tab separated data table which maps genome ids with additional information of their classification
	* Row 1 (header): genome_ID\tOTU\tNCBI_ID\tnovelty_category
	* Column 1: Genome id
	* Column 2: Operational taxonomic unit (OTU) - membership in some taxonomic unit
	* Column 3: NCBI taxonomy identifier
	* Column 4: novelty category

* 20_5x_scripts contains SLURM scripts to run simulations using a profile based community design on TSD

* 50_10x_scripts contains SLURM scripts to run simulations using a profile based community design on TSD

* abundance_profiles_20_5x

	This directory should contain the abundance profiles for the samples in the 20 MAGs 5x dataset, but due to sensitive information this folder is empty. One file per samle. Each abundance profile is a tsv file with two columns (no header)
	* Column 1: Genome id
	* Column 2: Relative abundance

* abundance_profiles_50_10x

	This directory should contain the abundance profiles for the samples in the 50 MAGs 10x dataset, but due to sensitive information this folder is empty. One file per samle. Each abundance profile is a tsv file with two columns (no header)
	* Column 1: Genome id
	* Column 2: Relative abundance

* slurm_scrits_de_novo
	
	SLURM scripts to run simulations using a de novo based community design on TSD

## metaphlan
This directory contains the Snakemake pipeline used to run MetaPhlAn 4 in the current study. 

To be able to run the pipeline CRCbiome's atalas environment needs to be activated. This is done by running:

`conda activate /PATH/atlasenv/`

When the environment is activated the pipeline can be executed using this command:

`snakemake -j 20 --use-conda --conda-prefix /PATH/snakemake_condas/`

The path to the sample table (sample ids) and the path to the fastq files need to be specified in _config/config.yaml_.

## metaphlan_input
This directory contains the files needed to run the metaphlan pipeline.

* fastq

	This sub directory is where the fastq input files (the reads) should be stored.

* _samples.tsv_

	This files contains the sample ids of the samples that are to be taxonomically profiled. The sample ids need to match the sample ids in the fastq file names. 

## metaphlan_output
This directory contains the output tables from MetaPhlan for the differetn simulations in the current study. The files used in the study are named `profiles.tsv`.

## py_env
This directory contains the conda environment for running Python 3.8.6. The environment is activated by running:

`source py_env/bin/activate`

## scripts
This directory contains all R and Python scripts used in the current study.

* CAMISIM_preproc

	This sub directory contains the script needed to create the input tables for the CAMISIM pipeline in the correct format.

* de_novo_design_processing_results

	This sub directory contains the scripts where the results from the de novo based community design simulation approaches are processed. 

* functions

	This sub directory contains the script with the R functions made specifically for this study. More information about the functions can be found inside the R script _all_functions.R_ and [here](https://github.com/Rounge-lab/Simulation-and-dimension-reduction-of-shotgun-metagenome-data/wiki/Documentation-for-custom-made-functions).

* metaphlan_preproc

	This sub directory contains the scripts needed for preprocessing the data for the MetaPhlAn pipeline.

	* _concat_reads_per_sample.sh_ is used to concatenate the reads from the CAMISIM output. The CAMISIM output contains two fastq file per genome (R1 and R2) for each sample, while the MetaPhlAn pipeline requires two fastq files per sample (with reads form all genomes inside those two files).

	* _rename_files.sh_ is used to rename files from the CAMISIM output. Due to the parallelization I conducted myself, I needed to change the names of the files after CAMISIM was finished, before taxonomically classifying the reads. 

	* _rename_files_dryrun.sh_ is used to test that _rename_files.sh_ will rename the files correctly. 

	* _samples_tbl.R_ is used to create the _samples.tsv file, which is required in the [metaphlan pipeline](#metaphlan)

* profile_based_design_processing_results

	This sub directory contains the scripts where the results from the profile based community design simulation approaches are processed. The scripts also contain code where the abundance profiles are generated. 

	* _data_ contains the stored results from looping over PCoA dimensions inside the scripts called _profile_based_design_analysis_selected_data.R_ and _analysis_metaphlan_post_simulation.R_. The results are stored in a .rds format. 

	* _analysis_metaphlan_post_simulation.R_ is where the MetaPhlAn data, based on the reads from the 20 MAGs 5x and 50 MAGs 10x abundance profiles, are processed. Dimension reduction and clustering is also conducted.

	* _finding_sample_paths.R_ is a script that can be used to find the complete paths of the storage location of the abundance profiles that are going to be used in the CAMISIM pipeline when simulating using a profile based community design. The paths to the abundance profiles are needed in the configuration file of the [CAMISIM pipeline](#CAMISIM).

	* _pcoa_looping_plots_with_sim_metaphlan_real_data.R_ is where the collective plots for the PCoA dimensions looping is created. Results from the _data_ folder are gathered into one table and plotted. These plots contains the results from the simulated data (10 MAGs 2x, 20 MAGs 5x, 50 MAGs 10x, and 100 MAGs 20x), the simulated MetaPhlAn data (20 MAGs 5x MetaPhlAn, 50 MAGs 10x MetaPhlAn), and the real data with sex and screening center as grouping variables. 

	* _permanova_analysis.R_ is where the PERMANOVA analysis for all datasets is performed. 

	* _profile_based_design_analysis_all_data.R_ is where the 20 abundance profiles are generated. PCoA is conducted on all datasets, and the resulting PCoA plots is plotted in an annotated grid. 

	* _profile_based_design_analysis_selected_data.R_ is where the 4 selected abundance profiles and their results from dimension reduction and clustering are processed. 

	* _umap_python_script.py_ is a script performng dimension reduction with UMAP for the different datasets. 

## umap_embedding_data
This directory contains the resulting UMAP dimensions for the simulated and real data when varying the parameter settings for UMAP. 

## umap_embedding_data_metaphlan
This directory contains the resulting UMAP dimensions for the simulated MetaPhlAn data when varying the parameter settings for UMAP. 

## umap_input_data
This directory should contain the abundance profiles and datasets that are to be used in UMAP.

## umap_input_data_metaphlan
This directory should contain the MetaPhlAn datasets that are to be used in UMAP.

## umap_plotting_data
This directory contains the results when using UMAP dimensions for clustering. These results are used for plotting in _profile_based_design_analysis_all_data.R_ . The results are stored in a .rds format.