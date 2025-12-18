# eCRF Domain Specification: Demographics (DM)

## Domain Overview
**Domain Name:** Demographics  
**Domain Code:** DM  
**Repeating:** No  
**Visit:** Screening

## Data Fields

| Field Label | Variable Name | Data Type | Length | Codelist / Format | Mandatory | Logic / Notes |
|-------------|---------------|-----------|--------|-------------------|-----------|---------------|
| Subject ID | SUBJID | Text | 10 | | Yes | System generated or manually entered per study convention |
| Date of Birth | BRTHDTC | Date | | DD-MMM-YYYY | Yes | |
| Sex | SEX | Text | 1 | (M) Male, (F) Female, (U) Unknown | Yes | |
| Race | RACE | Text | | (1) White, (2) Black or African American, (3) Asian, (4) American Indian or Alaska Native, (5) Native Hawaiian or Other Pacific Islander, (6) Other | Yes | If Other, specify in RACESP |
| Race (Specify) | RACESP | Text | 50 | | No | Enabled only if Race = Other |
| Ethnicity | ETHNIC | Text | | (1) Hispanic or Latino, (2) Not Hispanic or Latino | Yes | |
| Date of Informed Consent | RFICDTC | Date | | DD-MMM-YYYY | Yes | Must be <= Screening Date |
