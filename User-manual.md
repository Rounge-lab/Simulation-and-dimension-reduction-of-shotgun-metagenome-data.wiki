This page contains information about how to run the scripts and pipelines in this repository.

Contents
===========
* [[Dependencies|#Dependencies]]

# Dependencies

## Operation system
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