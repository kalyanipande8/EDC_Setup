# eCRF Domain Specification: Adverse Events (AE)

## Domain Overview
**Domain Name:** Adverse Events  
**Domain Code:** AE  
**Repeating:** Yes  
**Visit:** Unscheduled / All Visits

## Data Fields

| Field Label | Variable Name | Data Type | Length | Codelist / Format | Mandatory | Logic / Notes |
|-------------|---------------|-----------|--------|-------------------|-----------|---------------|
| AE Term | AETERM | Text | 200 | | Yes | Verbatim term |
| Start Date | AESTDTC | Date | | DD-MMM-YYYY | Yes | |
| Ongoing? | AEENRTPT | Text | 1 | (Y) Yes, (N) No | Yes | |
| End Date | AEENDTC | Date | | DD-MMM-YYYY | No | Required if Ongoing = No |
| Severity | AESEV | Text | | (1) Mild, (2) Moderate, (3) Severe | Yes | |
| Relationship to Study Drug | AEREL | Text | | (1) Not Related, (2) Unlikely Related, (3) Possibly Related, (4) Related | Yes | |
| Action Taken with Study Drug | AEACN | Text | | (1) Dose Not Changed, (2) Dose Reduced, (3) Drug Interrupted, (4) Drug Withdrawn | Yes | |
| Outcome | AEOUT | Text | | (1) Recovered/Resolved, (2) Recovering/Resolving, (3) Not Recovered/Not Resolved, (4) Fatal, (5) Unknown | Yes | |
| Serious AE? | AESER | Text | 1 | (Y) Yes, (N) No | Yes | If Yes, complete SAE form |
