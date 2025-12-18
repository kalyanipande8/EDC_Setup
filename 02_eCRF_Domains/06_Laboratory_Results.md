# eCRF Domain Specification: Laboratory Results (LB)

## Domain Overview
**Domain Name:** Laboratory Results  
**Domain Code:** LB  
**Repeating:** Yes  
**Visit:** All Visits

## Data Fields

| Field Label | Variable Name | Data Type | Length | Codelist / Format | Mandatory | Logic / Notes |
|-------------|---------------|-----------|--------|-------------------|-----------|---------------|
| Sample Date | LBDTC | Date | | DD-MMM-YYYY | Yes | |
| Test Name | LBTEST | Text | | (HGB, HCT, WBC, PLT, GLUC, CREAT, ALT, AST, etc.) | Yes | Pre-populated list |
| Result | LBORRES | Number | 10,3 | | Yes | |
| Unit | LBORRESU | Text | | (g/dL, %, 10^9/L, mg/dL, U/L, etc.) | Yes | |
| Clinical Significance | LBCLIN | Text | | (Y) Yes, (N) No | No | Required if result is out of range |
| Comment | LBCOMM | Text | 200 | | No | |
