This wiki page serves as documentation for the custom R functions defined in the [all_functions.R](https://github.com/Rounge-lab/Simulation-and-dimension-reduction-of-shotgun-metagenome-data/blob/main/scripts/functions/all_functions.R) script, designed specifically to process and analyze MetaPhlAn tables as well as to perform Principal Coordinates Analysis (PCoA) and various plotting tasks. 

List of Functions
===========
* [process_metaphlan_table_rel_abundance_filtering](#process_metaphlan_table_rel_abundance_filtering)
* [process_metaphlan_table_pcoa](#process_metaphlan_table_pcoa)
* [get_random_samples](#get_random_samples)
* [joining_data](#joining_data)
* [perform_pcoa_and_plot](#perform_pcoa_and_plot)
* [perform_pcoa_and_plot_3_df](#perform_pcoa_and_plot_3_df)
* [samples_per_species_histograms](#samples_per_species_histograms)
* [species_per_sample_boxplot](#species_per_sample_boxplot)
* [calculate_species_abundances](#calculate_species_abundances)
* [plot_abundance](#plot_abundance)
* [calculate_prevalence](#calculate_prevalence)
* [plot_prevalence](#plot_prevalence)
* [adjRand_test](#adjRand_test)
* [abundance_profile](#abundance_profile)
* [write_profiles_to_file](#write_profiles_to_file)
* [profiles_pcoa_plot](profiles_pcoa_plot)
* [export_data_for_umap](#export_data_for_umap)
* [plotting_umap](#plotting_umap)
* [HC_umap](#HC_umap)
* [kmeans_umap](#kmeans_umap)
* [process_metaphlan_table_pcoa_profile_based_sim](#process_metaphlan_table_pcoa_profile_based_sim)
* [metaphlan_pcoa_plot](#metaphlan_pcoa_plot)
* [export_data_for_umap_metaphlan](#export_data_for_umap_metaphlan)
* [plotting_umap_metaphlan](#plotting_umap_metaphlan)

## process_metaphlan_table_rel_abundance_filtering

**Purpose**: Filter raw Metaphlan tables to include only species-level data and converts the values into to relative abundances (0-1).

**Parameters**:
- `filepath`: String, the path to the Metaphlan table. This should be a tab-delimited file.

**Returns**:
- DataFrame containing the processed Metaphlan table with species as rows and samples as columns, showing relative abundances.

**Example**:
```R
processed_data <- process_metaphlan_table_rel_abundance_filtering("path/to/metaphlan_output.tsv")
```
## process_metaphlan_table_pcoa

**Purpose**: Prepares a MetaPhlAn table for Principal Coordinates Analysis (PCoA). This function transposes the table, converts abundance values to numeric, and adds a data source identifier, making it suitable for PCoA analysis.

**Parameters**:
- `metaphlan_df`: DataFrame - The processed MetaPhlAn data frame, expected to have species as rows and samples as columns with relative abundance values (0-1).
- `data_source`: String - A descriptor indicating the origin or grouping variable of the data, used for analysis.

**Returns**:
- DataFrame: A data frame ready for PCoA, formatted with samples as rows and species as columns. This includes a 'sample_id' column and a 'data_source' column for grouping or identifying the data.

**Example**:
```R
# Assuming 'metaphlan_df' is a DataFrame formatted by the 'process_metaphlan_table_rel_abundance_filtering' function
metaphlan_pcoa_df <- process_metaphlan_table_pcoa(metaphlan_df, "Dataset1")
```

## get_random_samples

**Purpose**: Extracts a specified number of random rows (samples) from a MetaPhlAn data frame prepared for PCoA analysis. This function is useful for creating subsamples of data for testing or further analysis.

**Parameters**:
- `metaphlan_data`: DataFrame - A data frame containing MetaPhlAn output data specifically structured by the `process_metaphlan_table_pcoa` function, with samples as rows and species as columns.
- `num_rows`: Integer - The number of random rows to extract from `metaphlan_data`.
- `seed`: Integer - The seed value for the random number generator to ensure reproducibility. Default is 123.

**Returns**:
- DataFrame: A data frame containing a random subset of rows from the `metaphlan_data`. The number of rows in the returned data frame equals `num_rows`, provided that `metaphlan_data` contains a sufficient number of rows.

**Example**:
```R
# Assuming 'metaphlan_data' is a DataFrame structured for PCoA analysis
subset_metaphlan_data <- get_random_samples(metaphlan_data, 10, seed = 42)
```
## joining_data

**Purpose**: Joins two MetaPhlAn data frames, which have been pre-processed for PCoA analysis. It combines the data frames row-wise and replaces any resulting NA values with zeros. This function is especially useful for aggregating data from different datasets or experimental conditions into a single dataset for comprehensive analysis.

**Parameters**:
- `df1`: DataFrame - A data frame, structured by the `process_metaphlan_table_pcoa` function, containing MetaPhlAn output data with samples as rows and species as columns.
- `df2`: DataFrame - Another data frame with the same structure as `df1`, to be combined with `df1`.

**Returns**:
- DataFrame: A single data frame where the rows from `df1` and `df2` are combined. NA values resulting from the join are replaced with zeros.

**Example**:
```R
# Assuming 'processed_metaphlan_data1' and 'processed_metaphlan_data2' are data frames prepared for PCoA
combined_metaphlan_data <- joining_data(processed_metaphlan_data1, processed_metaphlan_data2)
``` 

## perform_pcoa_and_plot

**Purpose**: Conducts a principal coordinates analysis (PCoA) on a given MetaPhlAn data frame preprocessed for PCoA and generates two plots: a PCoA plot and a scree plot. This function is useful for visualizing the multidimensional scaling of microbial community data and understanding the variance explained by the principal coordinates.

**Parameters**:
- `df`: DataFrame - A data frame containing processed MetaPhlAn output data, structured by the `process_metaphlan_table_pcoa` function, with samples as rows and species as columns.
- `method`: String - The method used to calculate distances between samples, default is "bray".
- `k`: Integer - The number of principal coordinates to compute, default is 2.
- `remove_columns`: Numeric vector - Indices of columns to remove before PCoA, default is c(1,2) (typically `sample_id` and `data_source`).
- `log_mu`: Numeric - A parameter used in the simulation of data.
- `log_sigma`: Numeric - A parameter used in the simulation of data.
- `mode`: String - The mode of the simulation, default is "differential abundance".

**Returns**:
- List: A list containing two ggplot objects:
  - `pcoa_plot`: The PCoA plot showing the samples in the space defined by the first two principal coordinates.
  - `scree_plot`: The scree plot showing the percentage of variance explained by each principal coordinate.

**Example**:
```R
# Assuming 'processed_metaphlan_df' is a DataFrame prepared for PCoA
list_of_plots <- perform_pcoa_and_plot(processed_metaphlan_df, method = "bray", k = 2, 
                                       remove_columns = c(1,2), log_mu = 1, log_sigma = 2,
                                       mode = "differential abundance")
```

## perform_pcoa_and_plot_3_df

**Purpose**: Performs Principal Coordinates Analysis (PCoA) on three MetaPhlAn data frames and creates visualizations. The function takes three data frames preprocessed for relative abundance and one preprocessed for PCoA. It then joins these data frames, performs PCoA, and generates a PCoA plot and a scree plot.

**Parameters**:
- `metaphlan_df_1`: DataFrame - A data frame preprocessed by `process_metaphlan_table_rel_abundance_filtering`, representing the first dataset.
- `metaphlan_df_2`: DataFrame - A data frame preprocessed by `process_metaphlan_table_rel_abundance_filtering`, representing the second dataset.
- `metaphlan_df_3`: DataFrame - A data frame preprocessed by `process_metaphlan_table_rel_abundance_filtering`, representing the third dataset.
- `metaphlan_df_crc`: DataFrame - A data frame preprocessed by `process_metaphlan_table_pcoa`, representing the CRCbiome dataset.
- `source_1`: String - A descriptor for the first data source.
- `source_2`: String - A descriptor for the second data source.
- `source_3`: String - A descriptor for the third data source.
- `method`: String - The method used to calculate distances for PCoA, default is "bray".
- `k`: Integer - The number of principal coordinates to compute, default is 2.
- `remove_columns`: Numeric vector - Indices of columns to remove before joining and PCoA, default is c(1:2).
- `alpha`: Numeric - Transparency level for the points in the PCoA plot, default is 0.8.

**Returns**:
- List: A list containing two elements:
  - `pcoa_plot`: A ggplot object representing the PCoA plot.
  - `scree_plot`: A ggplot object representing the scree plot with the percentage of variance explained.

**Example**:
```R
plots <- perform_pcoa_and_plot_3_df(metaphlan_df_1, metaphlan_df_2, metaphlan_df_3,
                                    metaphlan_df_crc, "Source 1", "Source 2", "Source 3",
                                    method = "bray", k = 2, remove_columns = c(1,2), alpha = 0.8)
```

## samples_per_species_histograms

**Purpose**: Calculates the number of samples per species within multiple MetaPhlAn data frames and creates a histogram grid with data from each of the data sources. This function also executes a Wilcoxon test to assess the statistical differences between the groups.

**Parameters**:
- `metaphlan_df_1`: DataFrame - A data frame preprocessed by `process_metaphlan_table_rel_abundance_filtering`, representing the first dataset.
- `metaphlan_df_2`: DataFrame - A data frame preprocessed by `process_metaphlan_table_rel_abundance_filtering`, representing the second dataset.
- `metaphlan_df_3`: DataFrame - A data frame preprocessed by `process_metaphlan_table_rel_abundance_filtering`, representing the third dataset.
- `metaphlan_df_crc`: DataFrame - A data frame preprocessed by `process_metaphlan_table_pcoa`, representing the CRCbiome dataset.
- `source_1`: String - A descriptor for the first data source.
- `source_2`: String - A descriptor for the second data source.
- `source_3`: String - A descriptor for the third data source.

**Returns**:
- List: Contains one ggplot object:
  - `histogram_grid`: Combined histogram plot for all data sources.

**Example**:
```R
example <- samples_per_species_histograms(metaphlan_df_1, 
                                          metaphlan_df_2, 
                                          metaphlan_df_3, 
                                          metaphlan_df_crc,
                                          "Source 1", 
                                          "Source 2", 
                                          "Source 3")
histogram <- example$histogram_grid
wilcoxon <- example$wilcoxon_res
```

## species_per_sample_boxplot

**Purpose**: Aggregates the count of species per sample from multiple MetaPhlAn data frames and creates a box plot visualizing the distribution of species counts across different data sources. The function processes each MetaPhlAn data frame to calculate the number of species present in each sample and combines this information into a single data frame for plotting. It also executes a Wilcoxon test to statistically compare the distributions.

**Parameters**:
- `metaphlan_df_1`: DataFrame - A data frame preprocessed by `process_metaphlan_table_rel_abundance_filtering`, representing the first dataset.
- `metaphlan_df_2`: DataFrame - A data frame preprocessed by `process_metaphlan_table_rel_abundance_filtering`, representing the second dataset.
- `metaphlan_df_3`: DataFrame - A data frame preprocessed by `process_metaphlan_table_rel_abundance_filtering`, representing the third dataset.
- `metaphlan_df_crc`: DataFrame - A data frame preprocessed by `process_metaphlan_table_pcoa`, representing the CRCbiome dataset.
- `source_1`: String - A label for the first data source to be used in the plot.
- `source_2`: String - A label for the second data source to be used in the plot.
- `source_3`: String - A label for the third data source to be used in the plot.

**Returns**:
- List: Contains a single ggplot object `box_plot` which is a box plot of the number of species per sample across the provided data sources.

**Example**:
```R
example <- species_per_sample_boxplot(metaphlan_df_1, 
                                      metaphlan_df_2, 
                                      metaphlan_df_3, 
                                      metaphlan_df_crc,
                                      "Source 1", 
                                      "Source 2", 
                                      "Source 3")
box_plot <- example$boxplot
wilcoxon <- example$wilcoxon_res
```

## calculate_species_abundances

**Purpose**: This function processes a MetaPhlAn data frame, extracting the species names and calculating the mean relative abundance of each species across all samples. The data frame is expected to have samples as columns and species as rows. The function then returns a data frame with species sorted by their mean relative abundance in descending order.

**Parameters**:
- `metaphlan_df`: DataFrame - A data frame that has been preprocessed by `process_metaphlan_table_rel_abundance_filtering` with species as rows and samples as columns.

**Returns**:
- DataFrame: A data frame where each row corresponds to a species. The data frame contains the species names and their corresponding mean relative abundances, sorted in descending order of the mean abundance.

**Example**:
```R
sorted_species_abundances <- calculate_species_abundances(processed_metaphlan_df)
```

## plot_abundance

**Purpose**: This function plots the relative abundance of taxa across multiple sources. It takes abundance data from multiple sources along with a list of taxa sorted by abundance. The function merges the data and calculates the mean relative abundance for each taxon, then plots the top taxa based on their mean abundance.

**Parameters**:
- `all_abundances_a`, `all_abundances_b`, `all_abundances_c`: DataFrames, containing abundance data for each taxon from three different sources.
- `sorted_species_a`, `sorted_species_b`, `sorted_species_c`: DataFrames, with sorted taxa names sorted by abundance.
- `source_a`, `source_b`, `source_c`: Strings, labels for the sources to be used in the plot legend.

**Returns**:
- ggplot object: A bar plot representing the mean relative abundance of taxa.

**Example**:
```R
all_abundances_a <- calculate_species_abundances(metaphlan.sim5_a)$all_species_abundances
sorted_species_a <- calculate_species_abundances(metaphlan.sim5_a)$sorted_species
    
all_abundances_b <- calculate_species_abundances(metaphlan.sim5_b)$all_species_abundances
sorted_species_b <- calculate_species_abundances(metaphlan.sim5_b)$sorted_species
    
all_abundances_c <- calculate_species_abundances(metaphlan.sim5_c)$all_species_abundances
sorted_species_c <- calculate_species_abundances(metaphlan.sim5_c)$sorted_species

abundance_plot <- plot_abundance(
    all_abundances_a = all_abundances_a,
    all_abundances_b = all_abundances_b,
    all_abundances_c = all_abundances_c,
    sorted_species_a = sorted_species_a,
    sorted_species_b = sorted_species_b,
    sorted_species_c = sorted_species_c,
    source_a = "seed = 632741178", 
    source_b = "seed = 584925030", 
    source_c = "seed = 470267527"
)
```

## calculate_prevalence

**Purpose**: Calculates the prevalence of taxa in a MetaPhlAn dataset based on a specified presence threshold. This function processes the dataset to identify the presence or absence of taxa across samples and calculates the overall prevalence of each taxon. Additionally, it returns the prevalence of the top N taxa based on prevalence.

**Parameters**:
- `df`: DataFrame - The processed metagenomic abundance table from `process_metaphlan_table_rel_abundance_filtering` with relative abundances, where the first column is taxa names and the remaining columns are samples.
- `presence_threshold`: Numeric - The minimum abundance value to consider a taxon as present in a sample (default is 0).
- `top_n`: Integer - The number of top taxa to return based on prevalence (default is 10).

**Returns**:
- A list containing two elements:
  - `taxa_prevalence`: A DataFrame with taxa names and their corresponding prevalence across samples.
  - `top_taxa_prevalence`: A DataFrame of the top N taxa by prevalence.

**Example**:
```R
metaphlan_path <- "path/to/metaphlan_table.tsv"
processed_data <- process_metaphlan_table_rel_abundance_filtering(metaphlan_path)
prevalence_results <- calculate_prevalence(processed_data, presence_threshold = 0.01, top_n = 5)
```

## plot_prevalence

**Purpose**: This function visualizes the prevalence of taxa across multiple sources by plotting the data. It uses prevalence data from different sources along with a list of taxa sorted by prevalence to calculate and display the prevalence of each taxon across these sources, providing a bar plot showing the taxa with the highest prevalence.

**Parameters**:
- `all_prevalences_a`, `all_prevalences_b`, `all_prevalences_c`: DataFrames - The prevalence data for taxa from three different sources. These should be outputs from `calculate_prevalence`.
- `sorted_species_a`, `sorted_species_b`, `sorted_species_c`: DataFrames - Sorted taxa names from three sources, which are outputs from `calculate_prevalence`.
- `source_a`, `source_b`, `source_c`: Strings - The labels for the data sources to be used in the plot legend.

**Returns**:
- ggplot object: A bar plot representing the prevalence of taxa.

**Example**:
```R
# Assuming data is prepared and prevalence has been calculated for three different datasets
prevalence_data_a <- calculate_prevalence(processed_metaphlan_data_a)
all_prevalences_a <- prevalence_data_a$taxa_prevalence
sorted_species_a <- prevalence_data_a$top_taxa_prevalence

all_prevalences_b <- calculate_prevalence(metaphlan.sim5_b)$taxa_prevalence
sorted_species_b <- calculate_prevalence(metaphlan.sim5_b)$top_taxa_prevalence

all_prevalences_c <- calculate_prevalence(metaphlan.sim5_c)$taxa_prevalence
sorted_species_c <- calculate_prevalence(metaphlan.sim5_c)$top_taxa_prevalence

prevalence_plot <- plot_prevalence(
    all_prevalences_a = all_prevalences_a,
    all_prevalences_b = all_prevalences_b,
    all_prevalences_c = all_prevalences_c,
    sorted_species_a = sorted_species_a,
    sorted_species_b = sorted_species_b,
    sorted_species_c = sorted_species_c,
    source_a = "Dataset A",
    source_b = "Dataset B",
    source_c = "Dataset C"
)
```

## adjRand_test

This function is a part of the [GeometricMorphometricsMix](https://github.com/fruciano/GeometricMorphometricsMix) R library. Visit their GitHub page for more documentation. 

## abundance_profile

**Purpose**: Simulates a differential abundance profile based on median coverage data of metagenomic samples. The function divides the samples into two groups, calculates the prevalence of MAGs (Metagenomic Assembled Genomes) in each group, randomly selects MAGs to be differentially abundant, and adjusts coverage values to create a simulated abundance profile, considering the set prevalence threshold and an adjustment factor.

**Parameters**:
- `coverage_df`: DataFrame - Median coverage data for metagenomic samples, with samples as rows and features (MAGs) as columns.
- `rand_mags_n`: Integer - Number of random MAGs to select for differential abundance.
- `seed`: Integer - Seed for random number generation to ensure reproducibility.
- `adjustment_factor`: Numeric - Factor by which to adjust the coverage of selected MAGs in group 2.

**Returns**:
- DataFrame: Relative abundance profiles with adjusted coverage for the selected differentially abundant MAGs.

**Example**:
```R
# Assuming 'median_coverage_genomes' is a DataFrame containing median coverage data
df <- abundance_profile(
    coverage_df = median_coverage_genomes, 
    rand_mags_n = 10, 
    seed = 123, 
    adjustment_factor = 2.0
)
```

## write_profiles_to_file

**Purpose**: Writes abundance profiles to files suitable for downstream analysis or simulation tools like CAMISIM. This function takes a data frame of relative abundance profiles and writes them to individual TSV files for each sample. It also creates two strings listing the TSV files for each group, which can be used in CAMISIM configuration files.

**Parameters**:
- `df.long`: DataFrame - The long format of abundance profiles, which is output from the `abundance_profile` function.
- `out_dir_tsv`: String - The directory path where the TSV files will be saved.

**Returns**:
- A list containing three elements:
  - `gr1_string`: A string with paths to the group 1 TSV files concatenated together, separated by commas.
  - `group1_tsv_files`: A vector containing the paths to the TSV files for group 1.
  - `gr2_string`: A string with paths to the group 2 TSV files concatenated together, separated by commas.
  - `group2_tsv_files`: A vector containing the paths to the TSV files for group 2.

**Example**:
```R
# Assuming 'df.long' is the long format data frame obtained from the abundance_profile function
relative_abundance_df <- abundance_profile(...)
df.long <- abundance_profile(
    coverage_df = median_coverage_genomes, 
    rand_mags_n = 50, 
    seed = 123, 
    adjustment_factor = 10.0
)
out_dir <- "/path/to/somewhere/"
writing_files <- write_profiles_to_file(df.long, out_dir)
```

## profiles_pcoa_plot

**Purpose**: Performs Principal Coordinate Analysis (PCoA) based on abundance profiles and plots the results. This function prepares the data for PCoA, calculates distance matrices, runs the PCoA, and then generates a PCoA plot, a scree plot, and a box plot of PCoA scores for each dimension. It provides a comprehensive visualization of the data’s dimensional structure and variability.

**Parameters**:
- `df.long`: DataFrame - A long-format DataFrame of relative abundance profiles.
- `method`: String - The method to be used for distance calculation in PCoA (default is "bray").
- `k`: Integer - The number of principal coordinates to calculate (default is 200).

**Returns**:
- A list containing:
  - `pcoa_plot`: A ggplot object of the PCoA plot.
  - `scree_plot`: A ggplot object of the scree plot.
  - `box_plot`: A ggplot object of the box plot for PCoA scores.
  - `coordinates_with_groups`: A DataFrame with PCoA coordinates and group assignments.
  - `explained_var`: A vector of the percentage of variation explained by each PCoA axis.

**Example**:
```R
abundance_profiles_long <- read.csv("path/to/abundance_profiles_long.csv")
pcoa_results <- profiles_pcoa_plot(df.long = abundance_profiles_long, method = "bray", k = 200)
pcoa_plot <- pcoa_results$pcoa_plot
```

## export_data_for_umap

**Purpose**: Processes a list of abundance profile data frames and exports them to CSV files in a specified output directory to be used in UMAP (Uniform Manifold Approximation and Projection) analysis. Each file is named with a provided suffix corresponding to each data frame. The data is pivoted to a wide format required for UMAP analysis, with MAGs as columns and relative abundance as values.

**Parameters**:
- `df_list`: List of DataFrames - Where each DataFrame contains long-format abundance profile data.
- `suffixes`: Vector of strings - Suffixes to be appended to each output CSV file corresponding to the data frames in `df_list`.
- `output_dir`: String - The directory path where the CSV files will be saved.

**Returns**:
- No direct return value. CSV files are written to the specified directory, one for each DataFrame in `df_list`.

**Example**:
```R
abundance_profiles <- list(df1, df2, df3)  # replace with actual data frame variables
suffixes <- c("timepoint1", "timepoint2", "timepoint3")  # replace with relevant suffixes
output_directory <- "path/to/output_directory/"
export_data_for_umap(df_list = abundance_profiles, suffixes = suffixes, output_dir = output_directory)
```

## plotting_umap

**Purpose**: Creates UMAP plots for visualizing high-dimensional abundance profiles grouped by sample categories. This function processes the data to extract the necessary information for UMAP plotting, reads the UMAP embeddings from CSV files, generates individual UMAP plots for each file, and compiles them into a grid layout. It also adds annotations for the total number of MAGs in the title.

**Parameters**:
- `files`: Vector of strings - Paths to CSV files containing UMAP embeddings.
- `groups_df`: DataFrame - Containing group information for each sample.
- `n_col`: Integer - Number of columns in the plot grid.
- `n_row`: Integer - Number of rows in the plot grid.
- `grid_plot_title`: String - Title for the entire grid plot (optional, defaults to an empty string).

**Returns**:
- A list with the following elements:
  - `plot_grid`: A ggplot object of the UMAP plots arranged in a grid.
  - `annotated_grid`: The grid plot with annotations.

**Example**:
```R
files_vector <- c("umap_embeddings_timepoint1.csv", "umap_embeddings_timepoint2.csv")
umap_plots <- plotting_umap(files = files_vector, groups_df = df.long,
                            n_col = 2, n_row = 2, grid_plot_title = "UMAP Visualization")
```

## HC_umap

**Purpose**: This function reads a CSV file containing UMAP embeddings, performs hierarchical clustering based on the specified method, and calculates the Adjusted Rand Index (ARI) along with its p-value to compare the predicted clusters against a given grouping variable.

**Parameters**:
- `embedding_file`: String - The file path to the CSV containing UMAP embeddings.
- `groups`: Vector - Contains the true group assignments of samples for comparison.
- `hc_method`: String - Hierarchical clustering method to use (default: "average").

**Returns**:
- A list with the following components:
  - `ari`: Numeric - Adjusted Rand Index indicating the similarity between true groups and clusters.
  - `p_val`: Numeric - p-value indicating the statistical significance of the ARI.

**Example**:
```R
embedding_csv <- "path/to/umap_embeddings.csv"
clustering_results <- HC_umap(embedding_file = embedding_csv, groups = true_groups, hc_method = "average")
print(paste("ARI:", clustering_results$ari))
print(paste("p-value:", clustering_results$p_val))
```

## kmeans_umap

**Purpose**: This function applies k-means clustering to UMAP embeddings to identify clusters within the data. It then computes the Adjusted Rand Index (ARI) to evaluate the agreement between the k-means clustering results and a predefined grouping, assessing the quality of the clustering.

**Parameters**:
- `embedding_file`: String - The path to the CSV file containing UMAP embedding coordinates.
- `groups`: Vector or Factor - Contains the true group labels for each sample in the dataset, used for validation.

**Returns**:
- A list containing:
  - `ari`: Numeric - The Adjusted Rand Index, measuring the similarity between the k-means clustering output and the true groups.
  - `p_val`: Numeric - The p-value for the ARI, assessing the significance of the similarity measured by the ARI.

**Example**:
```R
umap_embeddings_csv <- "path/to/umap_embeddings.csv"
true_group_labels <- c("Group1", "Group1", "Group2", "Group2")  # Replace with actual group labels
kmeans_results <- kmeans_umap(embedding_file = umap_embeddings_csv, groups = true_group_labels)
print(paste("ARI:", kmeans_results$ari))
print(paste("p-value:", kmeans_results$p_val))
```

## process_metaphlan_table_pcoa_profile_based_sim

**Purpose**: Further processes a MetaPhlAn table that has already been processed by `process_metaphlan_table_rel_abundance_filtering` to fit the format required for Principal Coordinates Analysis (PCoA). This function transposes the table to have samples as rows and species as columns, ensuring all abundance values are numeric for the PCoA analysis.

**Parameters**:
- `metaphlan_df`: DataFrame - The processed MetaPhlAn table from `process_metaphlan_table_rel_abundance_filtering` with relative abundances.

**Returns**:
- DataFrame: The prepared MetaPhlAn table ready for PCoA analysis with 'sample_id' as the first column, formatted with samples as rows and species as columns.

**Example**:
```R
metaphlan_filtered <- process_metaphlan_table_rel_abundance_filtering(metaphlan_path)
metaphlan_prepared_for_pcoa <- process_metaphlan_table_pcoa_profile_based_sim(metaphlan_filtered)
```

## metaphlan_pcoa_plot

**Purpose**: Conducts a Principal Coordinate Analysis (PCoA) on a processed MetaPhlAn table. It computes the distance matrix, executes the PCoA, extracts the explained variance for each axis, and creates a PCoA plot, a scree plot to visualize the variance explained by each principal coordinate, and a box plot showing the distribution of PCoA scores for each dimension. This function is tailored for abundance data with samples as rows and species as columns after being processed by `process_metaphlan_table_pcoa_profile_based_sim`.

**Parameters**:
- `df.wide`: DataFrame - A wide-format MetaPhlAn table ready for PCoA analysis, typically the output of the `process_metaphlan_table_rel_abundance_filtering` and `process_metaphlan_table_pcoa_profile_based_sim` functions.
- `method`: String - The method used to calculate the distance matrix for PCoA (default is "bray").
- `k`: Integer - The number of dimensions to compute for the PCoA (default is 200).

**Returns**:
- A list containing:
  - `pcoa_plot`: A ggplot object representing the PCoA plot.
  - `scree_plot`: A ggplot object representing the scree plot.
  - `box_plot`: A ggplot object representing the box plot of PCoA scores.
  - `coordinates_with_groups`: A DataFrame combining group assignments with PCoA coordinates.
  - `explained_var`: A numeric vector with the percentage of variance explained by each PCoA axis.

**Example**:
```R
metaphlan_processed <- process_metaphlan_table_rel_abundance_filtering(metaphlan_path)
metaphlan_processed <- process_metaphlan_table_pcoa_profile_based_sim(metaphlan_processed)
pcoa_results <- metaphlan_pcoa_plot(df.wide = metaphlan_processed, method = "bray", k = 20)
print(pcoa_results$pcoa_plot)
print(pcoa_results$scree_plot)
print(pcoa_results$box_plot)
```

## export_data_for_umap_metaphlan

**Purpose**: Exports a list of wide-format MetaPhlAn data frames to CSV files for UMAP analysis. This function is designed to take the output data frames from the MetaPhlAn analysis pipeline and save them with corresponding suffixes to distinguish between different conditions or time points.

**Parameters**:
- `df_list`: List of DataFrames - The wide-format MetaPhlAn tables to be exported.
- `suffixes`: Vector of strings - The suffixes for the output file names, corresponding to each data frame.
- `output_dir`: String - The directory path where the CSV files will be saved.

**Returns**:
- No direct return value. CSV files are written to the specified directory, one for each DataFrame in `df_list`.

**Example**:
```R
metaphlan_tables <- list(df1, df2)  # df1, df2,... are data frames from MetaPhlAn analysis
suffixes <- c("s1", "s2")
output_dir <- "/path/to/somewhere/"
export_data_for_umap_metaphlan(df_list = metaphlan_tables, suffixes = suffixes, output_dir = output_dir)
```

## plotting_umap_metaphlan

**Purpose**: Creates UMAP plots for visualizing high-dimensional abundance profiles, specifically tailored for MetaPhlAn data. This function processes the data to extract the necessary information for UMAP plotting, reads the UMAP embeddings from CSV files, generates individual UMAP plots for each file, and compiles them into a grid layout. Annotations for the total number of MAGs in the title are also added.

**Parameters**:
- `files`: Vector of strings - Paths to CSV files containing UMAP embeddings.
- `groups`: DataFrame - Containing group information for each sample, which correlates with the embeddings.
- `n_col`: Integer - Number of columns in the plot grid.
- `n_row`: Integer - Number of rows in the plot grid.
- `grid_plot_title`: String - Title for the entire grid plot (optional, defaults to an empty string).

**Returns**:
- A list with the following elements:
  - `grid`: A ggplot object of the UMAP plots arranged in a grid.
  - `annotated_grid`: The grid plot with annotations.

**Example**:
```R
files_vector <- c("umap_embeddings_timepoint1.csv", "umap_embeddings_timepoint2.csv")
umap_plots <- plotting_umap_metaphlan(files = files_vector, groups = df.long,
                                      n_col = 2, n_row = 1, grid_plot_title = "UMAP Visualization")
```