# Awesome Transposable Elements [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of software packages, databases, methods, and resources for transposable element research.

Transposable elements (TEs) are repetitive DNA sequences that comprise significant portions of most eukaryotic genomes (>45% human, >85% maize). They shape genome evolution, gene regulation, and contribute to genetic diversity and disease.

## Notes on Coverage

⚠️ **This is a living document.** Some sections may be sparse as TE research is a rapidly evolving field with tools being developed across diverse applications. We especially welcome additions in: Proteomic analysis of TEs, Multi-omics integration, TE visualization tools, QC and validation, and Conferences, but please contribute where you can! Just remember to be [awesome](https://github.com/sindresorhus/awesome/blob/main/awesome.md#comment-on-why-something-is-awesome)

**This will begin as a human-centered list**

## Contents

- [Background](#background)
  - [Learning Resources](#learning-resources)
  - [TE Databases](#te-databases)
  - [Classification Systems and Nomenclature](#classification-systems-and-nomenclature)
- [TE Detection and Annotation](#te-detection-and-annotation)
  - [Rapid TE Screening](#rapid-te-screening)
  - [De novo TE Discovery](#de-novo-te-discovery)
  - [TE Annotation Pipelines](#te-annotation-pipelines)
  - [TE Classification Tools](#te-classification-tools)
- [TE Activity Analysis](#te-activity-analysis)
  - [Transcriptomic Analysis](#transcriptomic-analysis)
  - [Epigenomic Analysis](#epigenomic-analysis)
  - [Proteomic Analysis](#proteomic-analysis)
  - [Multi-omics Integration](#multi-omics-integration)
- [Population and Comparative Studies](#population-and-comparative-studies)
  - [TE Polymorphism Detection](#te-polymorphism-detection)
  - [Comparative TE Analysis](#comparative-te-analysis)
- [Experimental Methods](#experimental-methods)
  - [TE-specific Sequencing Methods](#te-specific-sequencing-methods)
  - [TE Enrichment Techniques](#te-enrichment-techniques)
- [Specialized Computational Approaches](#specialized-computational-approaches)
  - [Long-read TE Analysis](#long-read-te-analysis)
- [Visualization](#visualization)
  - [Visualization Tools](#visualization-tools)
- [Quality Control and Validation](#quality-control-and-validation)
  - [Assessing TE Annotations](#assessing-te-annotations)
  - [Manual Curation Tools](#manual-curation-tools)
  - [Validation Datasets](#validation-datasets)
- [Community](#community)
  - [Forums and Discussion](#forums-and-discussion)
  - [Conferences](#conferences)
  - [Social Media](#social-media)
  - [Key Reviews](#key-reviews-and-collections)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Background

### Learning Resources

📚 Essential tutorials, and educational materials for understanding transposable elements.

### TE Databases

🧬 Databases containing TE sequences, annotations, and classifications.

- [DFAM](https://www.dfam.org/about): Open database of Repetitive DNA families organized around multiple sequence alignments of TE families. [This](https://www.youtube.com/watch?v=D1yxNDCeJgs) is a DFAM demo by Jessica Storer. 

### Classification Systems and Nomenclature

📋 Organizing and naming transposable elements across different communities.

## TE Detection and Annotation

### Rapid TE Screening

⚡ Tools for quickly estimating TE content without comprehensive annotation - useful for initial genome assessment.

### De novo TE Discovery

🔍 Software for identifying novel TEs without relying on existing TE libraries - e.g. for new species or finding species-specific TEs.

### TE Annotation Pipelines

🔄 Complete workflows that combine multiple tools to annotate TEs genome-wide, from initial detection to final classification.

### TE Classification Tools

🏷️ Software for categorizing identified TEs into families and superfamilies based on structural features and sequence similarity.

## TE Activity Analysis

### Transcriptomic Analysis

📊 Tools for analyzing TE activity in RNA sequencing data.

#### Bulk RNA-seq
Methods for quantifying TE expression from RNA-seq experiments, handling multi-mapping reads and ambiguous assignments.

#### Single-cell RNA-seq
Specialized approaches for detecting TE expression at single-cell resolution, revealing cell-type specific TE activity.

### Epigenomic Analysis

🧪 Tools for studying TE regulation through epigenetic modifications.

#### DNA methylation
Software for analyzing TE methylation patterns from bisulfite sequencing data (WGBS, RRBS).

#### Chromatin accessibility
Methods for assessing TE chromatin states using ATAC-seq, DNase-seq, and similar assays.

#### Histone modifications
Tools for analyzing histone marks at TE loci from ChIP-seq data.

### Proteomic Analysis

🔬 Software for detecting TE-derived peptides and proteins in mass spectrometry data.

### Multi-omics Integration

🔗 Tools that integrate multiple data types to provide comprehensive views of TE activity and regulation.

## Population and Comparative Studies

### TE Polymorphism Detection

👥 Tools for discovering TE insertions that vary between individuals, populations, or strains.

### Comparative TE Analysis

📈 Software for comparing TE landscapes across multiple genomes, studying TE evolution and dynamics.

## Experimental Methods

### TE-specific Sequencing Methods

🧫 Experimental techniques designed to specifically capture and sequence transposable elements or their insertion sites.

### TE Enrichment Techniques

🧲 Laboratory methods for enriching TE-containing DNA or RNA fragments, including immunoprecipitation and capture approaches.

## Specialized Computational Approaches

### Long-read TE Analysis

📏 Specialized tools that leverage PacBio or Oxford Nanopore long reads to resolve complex TE structures and insertions.

## Visualization

### Visualization Tools

🎨 Software for creating publication-quality figures of TE annotations, distributions, and comparative analyses.

## Quality Control and Validation

### Assessing TE Annotations

✅ Methods and metrics for evaluating the quality, completeness, and accuracy of TE annotations.

### Manual Curation Tools

👀 Software interfaces for expert review and refinement of automated TE predictions.

- [TEagle](https://github.com/tunabirgun/TEagle): Native Windows application for single-sequence TE evaluation, combining structural and protein-domain evidence with Wicker classification, optional Dfam matching, PCR target planning, and provenance-tracked exports.

### Validation Datasets

📁 Benchmark datasets, simulated data, and gold standards for testing and comparing TE detection methods.

## Community

### Forums and Discussion
- 💬 [BioStars TE Tag](https://www.biostars.org/tag/transposons/) - Q&A for TE analysis
- 💬 [Transposons Worldwide Slack Channel](https://transposonsworldwide.slack.com) - Active research community

### TE labs
- [Transposable elements labs](https://mobilednajournal.biomedcentral.com/labs): a list of labs studying TEs by the Mobile DNA journal

### Conferences
- 🎤 [International Conference on Transposable Elements](link needed) - e.g. Biennial conference
- 🎤 [Mobile DNA Conference](link needed) - e.g. Regional meetings

### Social Media
- 🦋 [Bluesky Transposable Elements Starter Pack](https://blueskystarterpack.com/starter-packs/@m-vincendeau.bsky.social/transposable-elements-3lbdkfaswho2w)

### Key Reviews and Collections
- 📄 [Bourque et al. 2018](https://genomebiology.biomedcentral.com/articles/10.1186/s13059-018-1577-z) - Ten things you should know about transposable elements
- 📄 [Wells & Feschotte 2020](https://www.annualreviews.org/doi/10.1146/annurev-genet-040620-022145) - A field guide to eukaryotic transposable elements
- 📄 [Goubert et al. 2022](https://mobilednajournal.biomedcentral.com/articles/10.1186/s13100-021-00259-7) - TE detection benchmarking

## Contributing

Please see our [contributing guidelines](contributing.md). We welcome additions of:
- Well-maintained software with clear documentation
- Databases actively used by the community
- Experimental protocols
- Educational resources that have proven helpful

### How to Contribute
1. Fork the repository
2. Add your tool/resource with appropriate description
3. Ensure you follow the format
4. Submit a pull request

See [here](https://github.com/sindresorhus/awesome/blob/main/contributing.md#adding-something-to-an-awesome-list) visual instructions.

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)

This work is licensed under a [Creative Commons Zero v1.0 Universal License](LICENSE).

## Acknowledgments

Inspired by other awesome bioinformatics lists. Special thanks to all contributors and the TE research community.

---

**Maintainers**: 
[@nixonlab](https://github.com/nixonlab), [@hreypar](https://github.com/hreypar), [@mlbendall](https://github.com/mlbendall)
