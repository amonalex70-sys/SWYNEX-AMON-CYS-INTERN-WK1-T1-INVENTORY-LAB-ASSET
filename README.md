 <div align="center">

# Inventory Lab Assets

Structured CSV Data Analysis and Asset Inventory Development

<p align="center">
  <img src="https://img.shields.io/badge/Project-Asset%20Inventory-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Internship-Security%20Analyst-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Environment-Kali%20Linux-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Language-Python-3776AB?style=flat-square&labelColor=000000&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Library-Pandas-150458?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Data%20Format-CSV-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-Data%20Validation-C00000?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Platform-GitHub-404040?style=flat-square&labelColor=0070C0&logo=github&logoColor=white" />
  <img src="https://img.shields.io/badge/Organization-SWYNEX%20Technologies-404040?style=flat-square&labelColor=C00000" />
</p>

</div>

## 🛡️ Project Overview

This project focuses on inventorying fictional lab assets through structured data analysis and validation.

It involves examining supplied CSV datasets, interpreting data fields, identifying the available asset information, and developing a structured asset register.

The implementation uses Python-based data analysis within a Kali Linux environment, emphasizing data accuracy, validation, documentation, and reproducibility.

## 🎯 Project Objectives

The primary objectives of this project are to:

- Inspect and understand the supplied CSV datasets.
- Examine the data dictionary and interpret available fields.
- Identify and document supplied fictional assets and their owners.
- Develop a structured asset register from the source data.
- Implement data validation and test documented constraints.
- Evaluate normal, empty or missing, and invalid-input scenarios.
- Preserve original datasets and document processing changes.
- Maintain technical documentation and validation evidence.
  
## 🛡️ Project Purpose and Scope

This project provides practical experience in structured data handling and asset inventory development within a simulated cybersecurity audit environment.

The scope includes:

CSV dataset inspection and analysis.

- Data interpretation and field verification.
- Asset identification and inventory development.
- Data quality assessment.
- Input validation and error handling.
- Documentation of assumptions and processing decisions.
- Validation evidence and reproducible reporting.

**Security Notice**: This exercise uses fictional practice data. No real client systems, production environments, or unauthorized accounts are accessed.

## 📂 Input Datasets and Workflow

The project uses three supplied CSV files, each supporting a specific stage of the asset inventory and validation process.

| Dataset | Role | Purpose / Workflow |
|---|---|---|
| `practice-data.csv` | Primary input | Provides 24 practice records for asset identification and inventory development. |
| `data-dictionary.csv` | Reference | Defines field meanings and guides data interpretation. |
| `validation-template.csv` | Testing template | Records validation cases, expected results, observed results, and evidence. |

### Data Preservation

Original datasets are preserved in `data/input/`, while working copies are maintained in `data/output/` for analysis and processing.

**Note:** The asset register is a project deliverable developed from the supplied data, not an original input file.

## 📖 Data Dictionary Analysis

The data dictionary defines the six fields contained in the practice dataset and provides examples to guide data interpretation.

| Field | Example | Description |
|---|---|---|
| `event_id` | `EVENT-0001` | Synthetic identifier; preserve as text. |
| `asset` | `LAB-02` | Fictional asset reference. |
| `service` | `Installation` | Fictional service value. |
| `severity` | `low` | Fictional severity value. |
| `event_type` | `access_denied` | Fictional event type. |
| `decision` | `allow` | Fictional decision value. |

**Key Observation:** The dictionary defines six fields but does not include an explicit owner field. Asset ownership must therefore be verified from the supplied information rather than assumed.

<img width="672" height="163" alt="Data-dic-analysis" src="https://github.com/user-attachments/assets/783d64e6-a998-411f-af2c-bd11f64a14d3" />

## 🔍 Initial Data Analysis

The working dataset was examined using basic Linux command-line utilities to identify asset references and their associated services.

### Analysis Activities

- Identified distinct asset references using `awk` and `sort -u`.
- Examined unique service values.
- Checked asset-to-service relationships.
- Verified the available dataset fields and checked for ownership information.

**Observation**: The dataset contains six fields and does not include an explicit owner field. Ownership information must therefore be verified from other supplied task materials before completing the asset register.

<img width="1264" height="551" alt="Data-prac analysis of assest and service" src="https://github.com/user-attachments/assets/84aa3d06-4869-4933-992d-3e6850fe8c5b" />



