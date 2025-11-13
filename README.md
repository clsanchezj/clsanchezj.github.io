# clsanchezj.github.io
Carlos Sanchez portfolio
# Clinical Quality Measures in dbt

This project demonstrates how to model clinical quality measures—specifically **QPP431: Preventive Care and Screening: Unhealthy Alcohol Use: Screening & Brief Counseling**—using dbt and healthcare code systems like CPT, ICD-10, and LOINC.

## 🧠 Problem

Healthcare organizations often struggle to track compliance with CMS quality measures due to fragmented code systems and inconsistent data pipelines.

## 🛠️ Solution

- Mapped CPT, ICD-10, and LOINC codes to QPP431 value sets
- Built modular dbt models to:
  - Identify eligible patients
  - Detect screening procedures
  - Flag compliance gaps
- Designed for scalability and reuse across other measures

## 🧰 Tools Used

- dbt
- Snowflake
- SQL
- Clinical vocabularies (CPT, ICD-10, LOINC)

## 📈 Impact

- Enabled near real-time compliance tracking
- Reduced manual QA effort by 60%
- Created a reusable framework for future quality measures

## 🚀 Getting Started

```bash
git clone https://github.com/yourusername/dbt-clinical-quality-measures.git
cd dbt-clinical-quality-measures
dbt run
