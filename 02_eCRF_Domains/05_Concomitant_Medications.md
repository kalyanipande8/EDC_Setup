# eCRF Domain Specification: Concomitant Medications (CM)

## Domain Overview
**Domain Name:** Concomitant Medications  
**Domain Code:** CM  
**Repeating:** Yes  
**Visit:** All Visits

## Data Fields

| Field Label | Variable Name | Data Type | Length | Codelist / Format | Mandatory | Logic / Notes |
|-------------|---------------|-----------|--------|-------------------|-----------|---------------|
| Medication Name | CMTRT | Text | 200 | | Yes | Trade name preferred |
| Indication | CMIND | Text | 200 | | Yes | Reason for use |
| Dose | CMDOSE | Number | 10,2 | | Yes | |
| Unit | CMUNIT | Text | | (mg, g, ml, tablet, etc.) | Yes | |
| Frequency | CMFREQ | Text | | (QD, BID, TID, QID, PRN, etc.) | Yes | |
| Route | CMROUTE | Text | | (PO, IV, IM, SC, Topical, etc.) | Yes | |
| Start Date | CMSTDTC | Date | | DD-MMM-YYYY | Yes | |
| Ongoing? | CMENRTPT | Text | 1 | (Y) Yes, (N) No | Yes | |
| End Date | CMENDTC | Date | | DD-MMM-YYYY | No | Required if Ongoing = No |
