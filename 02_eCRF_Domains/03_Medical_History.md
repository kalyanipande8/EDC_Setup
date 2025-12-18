# eCRF Domain Specification: Medical History (MH)

## Domain Overview
**Domain Name:** Medical History  
**Domain Code:** MH  
**Repeating:** Yes  
**Visit:** Screening

## Data Fields

| Field Label | Variable Name | Data Type | Length | Codelist / Format | Mandatory | Logic / Notes |
|-------------|---------------|-----------|--------|-------------------|-----------|---------------|
| Medical Condition | MHTERM | Text | 200 | | Yes | |
| Body System | MHBODSYS | Text | | [MedDRA SOC List] | Yes | |
| Start Date | MHSTDTC | Date | | DD-MMM-YYYY | Yes | Partial dates allowed |
| Ongoing? | MHENRTPT | Text | 1 | (Y) Yes, (N) No | Yes | |
| End Date | MHENDTC | Date | | DD-MMM-YYYY | No | Required if Ongoing = No |
| Condition Type | MHTYPE | Text | | (1) Surgical, (2) Medical, (3) Psychiatric | Yes | |
