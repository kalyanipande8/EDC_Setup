# eCRF Domain Specification: Vital Signs (VS)

## Domain Overview
**Domain Name:** Vital Signs  
**Domain Code:** VS  
**Repeating:** Yes  
**Visit:** All Visits

## Data Fields

| Field Label | Variable Name | Data Type | Length | Codelist / Format | Mandatory | Logic / Notes |
|-------------|---------------|-----------|--------|-------------------|-----------|---------------|
| Visit Date | VSDTC | Date | | DD-MMM-YYYY | Yes | |
| Height | HEIGHT | Number | 5,1 | | No | Collected at Screening only. Unit: cm |
| Weight | WEIGHT | Number | 5,1 | | Yes | Unit: kg |
| BMI | BMI | Number | 4,1 | | No | Auto-calculated: Weight / (Height/100)^2 |
| Systolic Blood Pressure | SYSBP | Number | 3 | | Yes | Unit: mmHg |
| Diastolic Blood Pressure | DIABP | Number | 3 | | Yes | Unit: mmHg |
| Heart Rate | HR | Number | 3 | | Yes | Unit: bpm |
| Temperature | TEMP | Number | 4,1 | | Yes | Unit: C |
| Position | VSPOS | Text | | (1) Supine, (2) Standing, (3) Sitting | Yes | |
| Clinical Significance | VSCLIN | Text | | (Y) Yes, (N) No | No | Required if value is out of range |
