# Data Validation Specifications (DVS) / Edit Checks

## Overview
This document lists the automated edit checks programmed into the EDC system to ensure data integrity.

## Summary
-   **Total Checks:** 150+
-   **Types:** Univariate, Multivariate, Cross-Form

## Edit Check List (Representative Sample)

| Check ID | Domain | Description | Logic | Message | Severity |
|----------|--------|-------------|-------|---------|----------|
| DM01 | DM | Age Check | If (Screening Date - Date of Birth) < 18 years | Subject must be at least 18 years old. | Query |
| DM02 | DM | Informed Consent Date | If RFICDTC > Screening Date | Informed Consent Date cannot be after Screening Date. | Query |
| VS01 | VS | BMI Calculation | If BMI is not null and BMI != Weight / (Height/100)^2 | BMI calculation does not match Weight and Height. Please verify. | Auto-Calc |
| VS02 | VS | Systolic BP Range | If SYSBP < 80 or SYSBP > 180 | Systolic BP is out of expected physiological range (80-180). Please verify. | Soft Warning |
| VS03 | VS | Diastolic BP Range | If DIABP < 50 or DIABP > 110 | Diastolic BP is out of expected physiological range (50-110). Please verify. | Soft Warning |
| AE01 | AE | AE Start Date | If AESTDTC > Current Date | AE Start Date cannot be in the future. | Hard Stop |
| AE02 | AE | AE End Date | If AEENDTC < AESTDTC | AE End Date cannot be before AE Start Date. | Hard Stop |
| AE03 | AE | Serious AE | If AESER = 'Y' and SAE Form not completed | Serious AE indicated. Please complete the SAE Supplement Form. | Query |
| CM01 | CM | CM Start Date | If CMSTDTC > Current Date | CM Start Date cannot be in the future. | Hard Stop |
| CM02 | CM | Indication Link | If CMIND is not found in MH or AE | Indication must match a Medical History condition or Adverse Event. | Query |
| LB01 | LB | Hemoglobin Range | If Sex = 'M' and HGB < 13.5 or HGB > 17.5 | Hemoglobin is out of normal range (13.5-17.5 g/dL). Please confirm clinical significance. | Query |
| LB02 | LB | Hemoglobin Range | If Sex = 'F' and HGB < 12.0 or HGB > 15.5 | Hemoglobin is out of normal range (12.0-15.5 g/dL). Please confirm clinical significance. | Query |
| DS01 | DS | Completion Date | If DSSTDTC < RFICDTC | Study Completion Date cannot be before Informed Consent Date. | Hard Stop |
| DS02 | DS | Reason for Discontinuation | If DSCOMP = 'N' and DSREAS is missing | Please specify the primary reason for discontinuation. | Hard Stop |
