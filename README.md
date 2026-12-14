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

## 📂 Input Datasets and Their Purpose

The project uses three supplied CSV files. Each serves a distinct purpose in the asset inventory and validation workflow.

1. Practice Data (practice-data.csv)

The primary dataset containing 24 practice records. It provides the information to be examined and processed when identifying and documenting the supplied fictional lab assets.

Purpose:
- Provides the source records for asset inventory development.
- Supplies the fields required for data analysis.
- Serves as the foundation for the asset register.

2. Data Dictionary (data-dictionary.csv)

A reference file that explains the fields contained in the practice dataset, including their meanings and applicable definitions.

Purpose:
- Understand the meaning of each data field.
- Identify expected data formats and permitted values.
- Establish documented constraints before processing.
- Avoid incorrect interpretation of source records.

3. Validation Template (validation-template.csv)

A structured template for documenting data validation tests and their outcomes.

Purpose:

- Record individual validation test cases.
- Define expected results for each test.
- Document observed results and supporting evidence.
- Evaluate normal, missing-input, and invalid-input scenarios.

## Dataset Relationship and Workflow

| Dataset                   | Role             | Project Application                                |
| ------------------------- | ---------------- | -------------------------------------------------- |
| `practice-data.csv`       | Primary input    | Asset identification and inventory development     |
| `data-dictionary.csv`     | Reference input  | Field interpretation and constraint identification |
| `validation-template.csv` | Testing template | Validation documentation and evidence recording    |


## Data Preservation Strategy

To maintain data integrity and reproducibility, the supplied files are preserved in the `data/input/` directory. Separate working copies are maintained in `data/output/` for analysis and processing.

Original input files will remain unchanged throughout the exercise.

**Note:** The asset register is a project deliverable developed from the supplied information; it is not one of the original input datasets.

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

**Outcome:** These definitions will guide the inspection and validation of the practice dataset.




