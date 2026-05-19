# Nfeature: A Platform for Computing Features of Nucleotide Sequences

## Overview

Nfeature is a comprehensive computational platform developed for generating a wide range of numerical descriptors and feature vectors from DNA and RNA sequences.

The platform is designed to facilitate:

- Machine learning based sequence analysis
- Functional annotation of nucleotide sequences
- Structural analysis of DNA/RNA
- Motif prediction
- Genomics and transcriptomics research

Nfeature integrates both existing and novel feature generation techniques for nucleotide sequences.

---

# Research Paper Details

## Title

Nfeature: A platform for computing features of nucleotide sequences

## Authors

- Megha Mathur
- Sumeet Patiyal
- Anjali Dhall
- Shipra Jain
- Ritu Tomer
- Akanksha Arora
- Gajendra P. S. Raghava

## Published Date

16 December 2021

## DOI

https://doi.org/10.1101/2021.12.14.472723
https://doi.org/10.5281/zenodo.20289979

---

# Abstract

Nfeature is a web-based and standalone platform developed for computing comprehensive feature sets from nucleotide sequences.

The platform computes:

- Composition-based features
- Correlation-based features
- Binary profile-based features
- Entropy-based features
- Distance distribution features
- Nucleotide repeat index

Nfeature computes:

- 29,217 descriptors for DNA sequences
- 14,385 descriptors for RNA sequences

The platform integrates several previously available feature extraction methods along with novel descriptors.

---

# Major Modules

Nfeature contains three primary modules:

## 1. Composition Module

This module computes composition-based descriptors including:

- Mono-nucleotide composition
- Di-nucleotide composition
- Tri-nucleotide composition
- Reverse complement composition
- Pseudo composition
- Entropy
- Nucleotide Repeat Index (NRI)
- Distance Distribution of Nucleotides (DDN)

---

## 2. Correlation Module

This module computes correlation-based descriptors including:

- Auto-correlation
- Cross-correlation
- Auto-cross correlation
- Pseudo correlation

### Supported Correlation Features

- Dinucleotide autocorrelation
- Trinucleotide autocorrelation
- Moran autocorrelation
- Geary autocorrelation
- Moreau-Broto autocorrelation

---

## 3. Binary Profile Module

This module generates:

- One-hot encoded nucleotide profiles
- Dinucleotide binary profiles
- Trinucleotide binary profiles
- Property-based binary profiles

These features are useful for:

- Motif prediction
- Enhancer analysis
- Binding-site prediction
- Residue-level analysis

---

# Novel Features Introduced

Nfeature introduced several new feature extraction methods.

## Nucleotide Repeat Index (NRI)

Measures continuous nucleotide repetitions in sequences.

### Applications

- Repeat analysis
- Sequence pattern analysis
- Functional motif characterization

---

## Distance Distribution of Nucleotides (DDN)

Computes positional distribution information of nucleotides.

---

## Entropy-Based Features

Entropy is calculated at:

- Sequence level
- Nucleotide level

### Applications

- Sequence diversity analysis
- Exon/intron identification
- Information theoretic analysis

---

# Feature Statistics

## DNA Features

| Feature Type | Number of Features |
|---|---|
| Total DNA descriptors | 29,217 |

---

## RNA Features

| Feature Type | Number of Features |
|---|---|
| Total RNA descriptors | 14,385 |

---

# Binary Profile Features

## Nucleotide-Based Binary Profiles

### Mono-nucleotide Binary Profile (BPM)

Each nucleotide is represented by a vector of length 4.

Example:

| Nucleotide | Binary Representation |
|---|---|
| A | (1,0,0,0) |
| G | (0,1,0,0) |
| C | (0,0,1,0) |
| T/U | (0,0,0,1) |

---

## Dinucleotide Binary Profile (BPD)

Each dinucleotide is represented by a vector of length 16.

---

## Trinucleotide Binary Profile (BPT)

Each trinucleotide is represented by a vector of length 64.

---

# Property-Based Features

Nfeature computes binary profiles using:

- 38 dinucleotide physicochemical properties
- 12 trinucleotide physicochemical properties

---

# Correlation-Based Features

## Auto Correlation

- Dinucleotide autocorrelation
- Trinucleotide autocorrelation

---

## Moran Correlation

- Dinucleotide Moran autocorrelation
- Trinucleotide Moran autocorrelation

---

## Geary Correlation

- Dinucleotide Geary autocorrelation
- Trinucleotide Geary autocorrelation

---

## Pseudo Correlation

- Parallel correlation pseudo dinucleotide composition
- Serial correlation pseudo trinucleotide composition

---

# Web Server Implementation

## Technologies Used

### Backend

- PHP5
- Apache Server

### Frontend

- HTML
- CSS3

### Platform

- Linux/Ubuntu

---

# Supported Platforms

Nfeature supports:

- Windows
- Linux
- Mac OS

---

# Input Format

The server accepts:

- DNA sequences
- RNA sequences
- FASTA formatted sequences

---

# Output Format

Generated features can be downloaded in:

- CSV format

---

# Comparison with Existing Tools

Nfeature was compared with:

- PseKNC
- repDNA
- repRNA
- BioTriangle
- BioSeq-Analysis2.0
- PyBioMed

## Advantages of Nfeature

- Integrates existing features
- Includes novel descriptors
- Web server available
- Standalone package available
- Cross-platform compatibility
- User-friendly interface

---

# Applications

Nfeature can be used for:

- Machine learning model development
- DNA sequence analysis
- RNA sequence analysis
- Functional annotation
- Genomics research
- Transcriptomics analysis
- Motif prediction
- Enhancer prediction
- Binding-site analysis
- Bioinformatics pipeline development

---

# Web Server

https://webs.iiitd.edu.in/raghava/nfeature

---

# Key Findings

The study demonstrated that:

- Existing nucleotide feature extraction tools have limitations
- Novel entropy and repeat-based features improve sequence characterization
- Integrated feature generation platforms simplify computational analysis
- Binary profile descriptors are useful for residue-level prediction tasks

---

# Conclusion

Nfeature is a comprehensive feature extraction platform for nucleotide sequences.

The platform integrates:

- Composition-based features
- Correlation-based features
- Binary profile-based descriptors
- Novel entropy-based descriptors
- Repeat-based features

into a single user-friendly system suitable for large-scale bioinformatics and machine learning applications.

---

# Citation

Mathur M, Patiyal S, Dhall A, Jain S, Tomer R, Arora A, Raghava GPS.

Nfeature: A platform for computing features of nucleotide sequences.

DOI: https://doi.org/10.1101/2021.12.14.472723

---

# Contact

## Dr. G. P. S. Raghava

Email: raghava@iiitd.ac.in

Address:  
Indraprastha Institute of Information Technology Delhi

---

# License

This project/documentation is intended for academic and research purposes only.
