# Getting Started

Agency for Healthcare Research and Quality (AHRQ) Quality Indicators (QI) software is updated annually to reflect changes in the AHRQ QI technical specifications. New software versions and updated technical specifications are released simultaneously.

Routine annual updates include new:

* Fiscal year International Classification of Diseases, 10th Edition, Clinical Modification and Procedure Coding System (ICD-10-CM/PCS) codes
* CMS Medicare Severity Diagnosis-Related Groups (MS-DRGs) and Major Diagnostic Category (MDC) definitions
* Healthcare Cost and Utilization Project (HCUP) Clinical Classifications Software Refined (CCSR) for Diagnoses and Procedures, Elixhauser Comorbidity Software Refined for ICD-10-CM, and Procedure Classes Refined for ICD-10-PCS (PClassR)
* U.S. Census-based population estimates
* Risk-adjustment parameters

This repository contains the most up to date version of the AHRQ SAS QI Software.

---

## Computer Software Requirements

AHRQ's SAS QI software is designed as a personal computer-based, single-user application. It has been tested with SAS Version 9.4 (installed in 64-bit native mode) on 64-bit machines running Microsoft® Windows. To use SAS QI, users must have access to commercially available SAS software, including Base SAS, SAS/STAT, and SAS/ACCESS modules.

---

## Data Requirements

The AHRQ QI software is intended to be used with administrative billing and/or claims ICD-10-CM/PCS coded data that cover an entire patient population (e.g., all discharges from a hospital in a year).

The input data must be in a SAS-formatted dataset. Depending on the AHRQ QI software module and the purpose of calculating the estimates of the indicator, the dataset should include some or all of the following information:

* Patient characteristics (age, sex, race, county of residence)
* ICD-10-CM coded principal and secondary diagnoses
* Indicators of whether the diagnoses were present on admission
* ICD-10-PCS primary and secondary procedures
* Dates for each procedure
* Associated classifications of diagnoses and procedures (MS-DRGs and MDCs)
* Admission source/point of origin
* Admission type
* Length of stay
* Primary and secondary payers
* Discharge disposition
* Discharge quarter and year
* Unique identifiers for the record and the hospital

**Chapter 3: Data Elements and Coding Conventions** of the [SAS QI Software Instructions and Data Dictionary](https://qualityindicators.ahrq.gov/Downloads/Software/SAS/V2024/Software_Inst_SASQI_v2024.0.1_September_2024.pdf) provides a description of select data elements and coding conventions and **Appendix F: Input Variables** provides a full list of required data fields and formats for input data files.

---

## AHRQ SAS QI Software

The AHRQ SAS QI software includes six modules of indicators. The SAS programs are organized into AHRQ QI modules, and **each SAS program must be executed through the *CONTROL* file** by setting the appropriate flags.

The SAS program file names contain **three** descriptive components separated by
underscores in the format *XXI_TYPE_PURPOSE*.sas.

1. *XXI* indicates the module for the program as follows:
    * PQI = Prevention Quality Indicators,
    * IQI = Inpatient Quality Indicators,
    * PSI = Patient Safety Indicators,
    * PDI = Pediatric Quality Indicators,
    * PQE = Prevention Quality Indicator in an Emergency Department Setting, and
    * MHI = Maternal Health Indicators.
1. *TYPE* describes the type of indicators the program produces. One of three types will be designated:
    * AREA to indicate that area-level indicators are produced,
    * HOSP to indicate that hospital-level indicators are produced, or
    * ALL to indicate that the program is used for both area-level and hospital-level indicators.
1. *PURPOSE* indicates the purpose of the program. Examples of the final component of the name include:
    * FORMATS, which creates a format library;
    * MEASURES, which creates the numerator and denominator of the measures;
    * OBSERVED, which creates observed rates; and
    * RISKADJ, which creates risk-adjusted and sometimes smoothed rates.

Processing steps, variable naming conventions, and files included in the software package are described in **Chapter 2: Quick Reference** of the [SAS QI Software Instructions and Data Dictionary](https://qualityindicators.ahrq.gov/Downloads/Software/SAS/V2024/Software_Inst_SASQI_v2024.0.1_September_2024.pdf). Detailed SAS program descriptions, including steps to modify and save command statements in SAS programs, are included in **Chapter 5: SAS Program Descriptions**.
