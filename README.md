 <div align="center">

# Inventory Lab Assets

A practical cybersecurity lab project focused on asset inventory development, structured CSV data analysis, and data validation. Includes asset-to-service mapping, a consolidated asset register, validation testing, and documented evidence using Linux command-line tools.

<p align="center">
  <img src="https://img.shields.io/badge/Project-Asset%20Inventory-404040?style=flat-square&labelColor=C00000" />
  <img src="https://img.shields.io/badge/Role-Cybersecurity%20Intern-0070C0?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Environment-Kali%20Linux-E87500?style=flat-square&labelColor=000000&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Tools-Linux%20CLI-404040?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Data%20Format-CSV-238F89?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-Asset%20Inventory-C00000?style=flat-square&labelColor=000000" />
  <img src="https://img.shields.io/badge/Focus-Data%20Validation-238F89?style=flat-square&labelColor=000000" />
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

## ⚙️ Practical Implementation

This section documents the practical activities performed to analyze the supplied datasets, identify lab assets, develop the asset register, and validate the resulting inventory using Linux command-line tools.

The implementation follows a structured workflow, from understanding the source data to producing and validating the final asset register.

## 📂Step 1: Input Datasets and Workflow

The project uses three supplied CSV files, each supporting a specific stage of the asset inventory and validation process.

| Dataset | Role | Purpose / Workflow |
|---|---|---|
| `practice-data.csv` | Primary input | Provides 24 practice records for asset identification and inventory development. |
| `data-dictionary.csv` | Reference | Defines field meanings and guides data interpretation. |
| `validation-template.csv` | Testing template | Records validation cases, expected results, observed results, and evidence. |

##  📖Step 2: Data Dictionary Analysis

The data dictionary defines the six fields contained in the practice dataset and provides examples to guide data interpretation.

| Field | Example | Description |
|---|---|---|
| `event_id` | `EVENT-0001` | Synthetic identifier; preserve as text. |
| `asset` | `LAB-02` | Fictional asset reference. |
| `service` | `Installation` | Fictional service value. |
| `severity` | `low` | Fictional severity value. |
| `event_type` | `access_denied` | Fictional event type. |
| `decision` | `allow` | Fictional decision value. |

<img width="1366" height="622" alt="DD" src="https://github.com/user-attachments/assets/efd8b94f-0aad-4a67-8067-58ff170d6e39" />

## 🔍Step 3: Initial Data Analysis

The working dataset was examined using basic Linux command-line utilities to identify asset references and their associated services.

### Analysis Activities

- Identified distinct asset references using `awk` and `sort -u`.
- Examined unique service values.
- Checked asset-to-service relationships.
- Verified the available dataset fields and checked for ownership information.

<img width="1264" height="551" alt="Data-prac analysis of assest and service" src="https://github.com/user-attachments/assets/84aa3d06-4869-4933-992d-3e6850fe8c5b" />

## 📋Step 4: Asset Register Development

The asset register was developed by consolidating the identified asset references and their associated services from the practice dataset.

### Inventory Summary

| Asset | Associated Services | Owner |
|---|---|---|
| LAB-01 | Consultation; Installation | Not specified |
| LAB-02 | Consultation; Installation; Repair | Not specified |
| LAB-03 | Installation; Repair | Not specified |

<img width="1366" height="622" alt="asset relation" src="https://github.com/user-attachments/assets/75a71cf5-d6a7-4ad0-a057-13049c8ed206" />

## 🧪 Step 5: Empty Input Validation (T02)

An empty test file was created using `touch` to simulate an input containing no data.

```bash
touch empty-input-test.csv
```

The file was checked using the following command:

```bash
if [ -s empty-input-test.csv ]; then
    echo "FAIL: Input is not empty"
else
    echo "PASS: Empty input detected"
fi

```
<img width="1366" height="622" alt="Empty-code-T02" src="https://github.com/user-attachments/assets/e20f4da0-61d1-4ec2-a35c-d7d128838b44" />

## 🧪 Step 6: Constraint Violation Validation (T03)

A separate test file was created using `nano` to simulate a record with a missing asset identifier.

```bash
nano constraint-test.csv
```

The following test data was entered:

```csv
Asset,Associated Services,Owner
,Installation,Not specified
```

The file was checked using `awk`:

```bash
awk -F',' 'NR>1 && $1=="" {
    print "FAIL: Missing asset identifier at record", NR
}' constraint-test.csv
```

## 🧪Step 7: Data Validation and Testing

Three validation cases were executed to assess the asset register's completeness and its ability to detect invalid input.

- T01 – Normal Input: Used the existing asset-register.csv to check for missing required fields.
- T02 – Empty Input: Created empty-input-test.csv using touch to simulate an empty file and test empty-input detection.
- T03 – Constraint Violation: Created constraint-test.csv using nano and inserted a record with a missing asset identifier to test whether invalid data could be detected.

| Test ID | Test Case | Expected Result | Observed Result | Status | Evidence |
|---|---|---|---|---|---|
| T01 | Normal input | Complete records | No incomplete asset records | PASS | `asset-register.csv` |
| T02 | Missing or empty input | Empty input detected | Empty input detected | PASS | `empty-input-test.csv` |
| T03 | Constraint violation | Missing asset identifier detected | Missing asset identifier detected | PASS | `constraint-test.csv` |

<img width="1132" height="423" alt="Validation" src="https://github.com/user-attachments/assets/bbbf1f3b-e72d-4ef8-b6dd-a386e14cc76f" />

## 🐞 Problems Encountered & Solutions

During the project, attention was given to maintaining data integrity and avoiding modifications to the original datasets.

**Solution:** Original CSV files were preserved in `Data/Input`, while working copies, the asset register, and validation test files were maintained in `Data/Output`.

# 💡 What I Learned

Through this project, I gained practical experience in structured data analysis and asset inventory development.

The key concepts I learned include:

### 1. CSV Data Analysis
Using Linux command-line tools such as `awk`, `sort`, `uniq`, and `cut` to inspect and analyze structured datasets.

### 2. Asset Identification
Identifying unique fictional lab assets and determining their associated services from the supplied records.

### 3. Asset Register Development
Consolidating identified assets and their associated services into a structured asset register while documenting unavailable ownership information.

### 4. Data Validation
Creating separate test files to assess normal input, empty input, and constraint violations.

### 5. Data Integrity
Preserving original datasets and using working copies for analysis and testing.

### 6. Technical Documentation
Recording assumptions, procedures, validation results, and supporting evidence to make the work clear and reproducible.

## 🔐 Security & Ethical Use

This project used fictional datasets within a controlled learning environment. No production systems, real organizational assets, or unauthorized data were involved.

## 🔗 Tools & Resources

- **Kali Linux:** https://www.kali.org/
- **GNU Awk:** https://www.gnu.org/software/gawk/

## 👤 Author

**Amon Alex**  
Cybersecurity Student | Electronics & Telecommunications

**LinkedIn:** [Amon Alex](https://www.linkedin.com/in/amon-lowasa-60877a42a/)


## **📌 Project Information**

**Program:** Cybersecurity Internship at SWYNEX Technologies | **Week:** 01 | **Task:** Inventory Lab Assets | **Repository:** GitHub



