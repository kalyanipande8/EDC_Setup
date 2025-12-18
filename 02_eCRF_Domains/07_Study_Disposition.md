# eCRF Domain Specification: Study Disposition (DS)

## Domain Overview
**Domain Name:** Study Disposition  
**Domain Code:** DS  
**Repeating:** No  
**Visit:** End of Study

## Data Fields

| Field Label | Variable Name | Data Type | Length | Codelist / Format | Mandatory | Logic / Notes |
|-------------|---------------|-----------|--------|-------------------|-----------|---------------|
| Date of Completion/Discontinuation | DSSTDTC | Date | | DD-MMM-YYYY | Yes | |
| Did Subject Complete Study? | DSCOMP | Text | 1 | (Y) Yes, (N) No | Yes | |
| Primary Reason for Discontinuation | DSREAS | Text | | (1) Adverse Event, (2) Lack of Efficacy, (3) Physician Decision, (4) Protocol Violation, (5) Withdrawal by Subject, (6) Lost to Follow-up, (7) Death, (8) Other | No | Required if DSCOMP = No |
| Specify Other | DSREASSP | Text | 200 | | No | Required if DSREAS = Other |
