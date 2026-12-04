![](https://img.shields.io/badge/language-R_and_Python-orange.svg) ![version](https://img.shields.io/badge/GiHub_version-1.1.0-519dd9) ![GitHub code size in bytes](https://img.shields.io/github/languages/code-size/viktormiok/AstrocytesHeterogenityARC) ![GitHub issues](https://img.shields.io/github/issues/viktormiok/AstrocytesHeterogenityARC)

![dependencies](https://img.shields.io/badge/dependencies-up%20to%20date-orange)  	![commit](https://img.shields.io/github/last-commit/viktormiok/AstrocytesHeterogenityARC) ![GitHub](https://img.shields.io/github/license/viktormiok/AstrocytesHeterogenityARC)

[![Edit with Gitpod](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/viktormiok/AstrocytesHeterogenityARC) 



- [Introduction](#introduction)
  * [Summary of main findings](#summary-of-main-findings)
  * [Overview](#overview)
- [Data and analysis](#data-and-analysis)
- [License](#license)
- [References](#references)

## Introduction
We provide a detailed multi-omics view of the spatial and
temporal changes of different astrocyte populations in response to a high-fat
high-sugar diet. Using a combination of proteomics, RNA-seq, and scRNAseq data
and their integrated analysis, together with in vivo labeling of astrocyte-specific
molecular markers, we show that the anatomical location of astrocytes
determines the cellular response to exposure to a high-caloric diet. Specifically,
our results identify a high sensitivity and strong molecular response of astrocytes
located in the arcuate nucleus of the hypothalamus upon exposure to a
hypercaloric diet.

<img src="https://github.com/viktormiok/AstrocytesHeterogenityARC/blob/main/GLIA_Graphical%20abstract_IGG.jpeg" align="center" height="540" width="730">

### Summary of main findings
- Long-term exposure to a hypercaloric diet differently affects
the transcriptional pattern of astrocytes located in the cortex, hippocampus, and
hypothalamus, with the most prominent changes in the proteomic profile
of hypothalamic astrocytes.
- Unlike other cell types in the ARC, astrocytes rapidly respond to
a hypercaloric diet with a remarkable, yet transient, transcriptional
activation.
- The number of astrocytes expressing the astrocytic markers Aldh1L1 and
GFAP increases upon a high-fat, high-sugar (HFHS) diet feeding in an
intraregional and time-dependent manner.
- The spatial location of Aldh1L1- and GFAP-expressing astrocytes in the
ARC undergoes a dynamic reorganization in response to a hypercaloric
diet. 

### Overview
Given that central nervous system–mediated metabolic regulation critically depends on the coordinated activity of hypothalamic astrocytes and neurons, the observation that a hypercaloric diet elicits rapid, selective astrocytic remodelling, preceding any measurable alterations in body weight, inflammation, or insulin sensitivity, is especially noteworthy. To elucidate these early adaptations, we provide a comprehensive multi‑omics dataset capturing astrocytes and other cell types across multiple time points during the initial response to a high‑calorie diet. This resource offers deeper insight into the cellular circuits of the ARC and how they are reorganized in response to HFHS feeding. Our spatial point-pattern analysis method advances cell analysis in various disciplines and experimental setups, helping to describe anatomy at a cellular level. 

## Data and analysis
All the data required for performing the analysis and publishing in the reference articles will soon be deposited in the National Center for Biotechnology Information Gene Expression Omnibus (GEO) and are accessible through the GEO Series accession numbers:
| Data type     | Link to the data | Notebook |
| ------------- | ------------- | ------------- |
| Transcriptomics  | [__`GSE205313`__](https://0-www-ncbi-nlm-nih-gov.brum.beds.ac.uk/geo/query/acc.cgi?acc=GSE205313)  | [transcriptomics_analysis_v1.ipynb](https://github.com/viktormiok/AstrocytesHeterogenityARC/blob/main/transcriptomics_analysis_v1.ipynb) |
| Proteomics  | [__`ProtData`__](https://www.biorxiv.org/content/10.1101/2022.03.30.486358v1.abstract) | [proteomics_analysis_v1.ipynb](https://github.com/viktormiok/AstrocytesHeterogenityARC/blob/main/proteomics_analysis_v1.ipynb) |
| Singel-Cell RNA-Seq  | [__`GSE205667`__](https://0-www-ncbi-nlm-nih-gov.brum.beds.ac.uk/geo/query/acc.cgi?acc=GSE205667)| [astrocyte_scRNAseq_cluster_approach.ipynb](https://github.com/viktormiok/AstrocytesHeterogenityARC/blob/main/astrocyte_scRNAseq_cluster_approach.ipynb)  |
| Astrocyte spatial point patterns  | [__`ASPP_data`__](https://github.com/viktormiok/AstrocytesHeterogenityARC/blob/main/SPP_data_all.csv)| [Csppa_analysis.ipynb](https://github.com/viktormiok/AstrocytesHeterogenityARC/blob/main/Csppa_analysis.ipynb)  |

To access one of the data sets, for instance, GSE78279, run the code below. Unpacking the data requires tar and gunzip, which should already be available on most systems.

```
cd ../  #To get to the main GitHub repo folder
mkdir -p data/AstrocytesHeterogenityARC/
cd data/AstrocytesHeterogenityARC/
wget ftp://ftp.ncbi.nlm.nih.gov/geo/series/GSE78nnn/GSE78279/suppl/GSE78279_RAW.tar
mkdir GSE78279_RAW
tar -C GSE78279_RAW -xvf GSE78279_RAW.tar
gunzip GSE78279_RAW/*_Regional_*
```
## License

__`AstrocytesHeterogenityARC`__ is distributed under the MIT license. Please read the license for __`AstrocytesHeterogenityARC`__distributed in the `LICENSE` file.

## References

Publications related to __`AstrocytesHeterogenityARC`__ include:

- Lutomska, L.M. *, **Miok, V.** *, Krahmer, N., González García, I., Gruber, T., Le Thuc, O., De Bernardis Murat, C., Legutko, B., Sterr, M., Saher, G., Lickert, H., Ussar, S., Tschöp, M., Lutter, D., García-Cáceres, C. (2022), [Diet triggers specific responses of hypothalamic astrocytes in time and region dependent manner](https://onlinelibrary.wiley.com/doi/full/10.1002/glia.24237), **_Glia_** 70 (10), 1795-2008.
  
- Lutomska, L.M. *, **Miok, V.** *, Krahmer, N., González García, I., Gruber, T., Le Thuc, O., De Bernardis Murat, C., Legutko, B., Sterr, M., Saher, G., Lickert, H., Ussar, S., Tschöp, M., Lutter, D., García-Cáceres, C.(2021), [Hypercaloric diet selectively triggers a transient molecular rearrangement of astrocytes in the arcuate nucleus]( https://www.biorxiv.org/content/10.1101/2022.03.30.486358v1.abstract), **_bioRxiv_**, 4(1).

Please cite the publication if you use __`AstrocytesHeterogenityARC`__.


