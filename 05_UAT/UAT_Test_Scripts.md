# UAT Test Scripts

| Script ID | Scenario | Steps | Expected Result | Actual Result | Pass/Fail |
|-----------|----------|-------|-----------------|---------------|-----------|
| TS01 | Create Subject | 1. Log in as Investigator.<br>2. Navigate to "Add Subject".<br>3. Enter Subject ID "101-001".<br>4. Click Save. | Subject "101-001" is created and Screening Visit is available. | | |
| TS02 | DM - Age Check | 1. Open DM form for Subject 101-001.<br>2. Enter DOB such that age is 16.<br>3. Enter Screening Date.<br>4. Click Save. | Query fires: "Subject must be at least 18 years old." | | |
| TS03 | VS - BMI Calc | 1. Open VS form.<br>2. Enter Height = 180 cm.<br>3. Enter Weight = 80 kg.<br>4. Check BMI field. | BMI field auto-populates with 24.7. | | |
| TS04 | AE - Future Date | 1. Open AE form.<br>2. Enter Start Date = Tomorrow's Date.<br>3. Click Save. | Hard Stop: "AE Start Date cannot be in the future." | | |
| TS05 | DS - Completion | 1. Open DS form.<br>2. Select "No" for "Did Subject Complete?".<br>3. Leave "Reason" blank.<br>4. Click Save. | Hard Stop: "Please specify the primary reason for discontinuation." | | |
