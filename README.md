# SailPoint IdentityIQ, Authoritative Source Configuration and Account Aggregation

![Architecture](screenshots/00_architecture_diagram.png)

## Overview

This project configures a CSV based HR source in SailPoint IdentityIQ as an authoritative identity source. It covers building a 13 attribute account schema, setting up account and manager correlation, running a full account aggregation, and verifying the resulting Identity Cubes against the original source data.

Northfield Logistics, the fictional company used in this lab, needed a way to bring new hire data from HR into IdentityIQ automatically instead of an administrator typing it in by hand. This project builds and tests that pipeline end to end.

**Platform used:** SailPoint IdentityIQ 8.3, self hosted on Apache Tomcat 9, Windows Server 2022, running in a personal VMware Workstation lab environment. SailPoint does not offer a public self serve trial or sandbox for its cloud platform, so this project was built on IdentityIQ, the self hosted product, using the same core identity governance concepts.

## Problem

New employee records need to flow into IdentityIQ from an authoritative HR source so that every identity in the system has accurate, structured data behind it. Without this, provisioning, correlation, and reporting all have to be done manually, which does not scale and introduces errors.

## Solution

1. Built a sample HR export as a CSV file, five fake employees, thirteen attributes each, including a manager reporting relationship and one inactive status to make the data realistic
2. Created a new Delimited File Application in IdentityIQ named Northfield HR Source, marked as authoritative
3. Configured the file connection, including file path, parsing type, and delimiter
4. Ran schema discovery to pull all thirteen columns automatically from the CSV header row
5. Set employeeID as the Identity Attribute and firstName as the Display Attribute
6. Built account correlation logic mapping employeeID to a dedicated Employee ID identity attribute, which required creating that attribute from scratch in Global Settings and wiring its source mapping back to the HR application
7. Configured manager correlation, mapping the manager column to link identities to their actual reporting manager inside IdentityIQ
8. Ran an Account Aggregation task and confirmed a successful result
9. Verified the resulting Identity Cubes, confirming all thirteen attributes populated correctly on each of the five test identities

## Screenshots

|File|What it shows|
|-|-|
|01_hr_source_csv_raw_data.png|The source CSV file, thirteen columns, five test employees|
|02_application_definition_basic_setup.png|New Application creation, type set to Delimited File, marked authoritative|
|03_file_connection_configuration.png|File path, parsing type, and delimiter settings|
|04_schema_discovery_thirteen_attributes.png|Full schema pulled automatically from the CSV header row|
|05_preview_five_test_records.png|Preview of all five employees reading correctly against the schema|
|06_correlation_attribute_mapping.png|Account correlation configuration, employeeID matched to a dedicated Employee ID identity attribute|
|07_account_aggregation_task_success.png|Completed aggregation task, five accounts scanned, five identities created|
|08_aggregation_error_troubleshooting.png|The actual error hit during setup, a file not found exception|
|09_troubleshooting_fix_confirmed.png|Clean Test Successful result after the fix|
|10_identity_cube_verified_complete.png|A fully populated Identity Cube showing all thirteen attributes for one test employee|

## Screenshot Gallery

![CSV raw data](screenshots/01_hr_source_csv_raw_data.png)
*The source CSV file, thirteen columns, five test employees*

![Application basic setup](screenshots/02_application_definition_basic_setup.png)
*New Application creation, type set to Delimited File, marked authoritative*

![File connection configuration](screenshots/03_file_connection_configuration.png)
*File path, parsing type, and delimiter settings*

![Schema discovery, thirteen attributes](screenshots/04_schema_discovery_thirteen_attributes.png)
*Full schema pulled automatically from the CSV header row*

![Preview, five test records](screenshots/05_preview_five_test_records.png)
*Preview of all five employees reading correctly against the schema*

![Correlation attribute mapping](screenshots/06_correlation_attribute_mapping.png)
*Account correlation configuration, employeeID matched to a dedicated Employee ID identity attribute*

![Account aggregation task success](screenshots/07_account_aggregation_task_success.png)
*Completed aggregation task, five accounts scanned, five identities created*

![Aggregation error, troubleshooting](screenshots/08_aggregation_error_troubleshooting.png)
*The actual error hit during setup, a file not found exception*

![Troubleshooting fix confirmed](screenshots/09_troubleshooting_fix_confirmed.png)
*Clean Test Successful result after the fix*

![Identity Cube verified complete](screenshots/10_identity_cube_verified_complete.png)
*A fully populated Identity Cube showing all thirteen attributes for one test employee*

## Troubleshooting

Real configuration problems came up during this build, and working through them ended up being the most valuable part of the project.

**File not found during schema discovery.** The application repeatedly returned an error saying it could not open the file stream for the CSV. Tracing this down came from checking the file directly on the server using the command line rather than trusting what File Explorer displayed. Windows had silently appended a hidden .txt extension onto the file during an earlier copy operation, so the actual file name did not match what the application was configured to look for. Renaming the file to match exactly, and turning on file extension visibility in Windows going forward, resolved it completely.

**Delimiter field rejected on save.** After fixing the file path, the connection test failed again, this time with a message saying the delimiter had to be specified as a literal character rather than a word. The delimiter field had been filled in with the word comma instead of an actual comma character. Replacing the word with the character fixed it in seconds, but it was a good reminder that configuration fields often expect the literal value, not a description of it.

**Missing identity attribute for correlation.** When setting up account correlation, the Identity Attribute dropdown did not contain any option that matched employeeID, only the handful of default identity attributes that ship with a base IdentityIQ install. Rather than settling for a loose match against an unrelated field, the fix was to create a proper custom identity attribute called Employee ID under Global Settings, then wire a source mapping back to the employeeID field on the Northfield HR Source application. This is the same kind of gap a real production rollout would run into, since IdentityIQ does not assume every organization wants to correlate on the same field out of the box.

Each of these was diagnosed by reading the actual error message closely, checking the underlying file system or configuration directly instead of guessing, and fixing the root cause rather than working around it.

## Impact

Configured SailPoint IdentityIQ authoritative source with custom 13 attribute schema and correlation rules, successfully aggregated 5 test identities with full attribute mapping from a CSV based HR export.

## What I learned

This project made the difference between an authoritative source and a managed source concrete instead of theoretical. Building the correlation rule by hand, including having to create a missing identity attribute from scratch, showed how much of IdentityIQ's identity model has to be deliberately configured rather than assumed. The three troubleshooting issues, a hidden file extension, a delimiter field expecting a literal character, and a missing identity attribute, were all small on their own, but tracing each one back to its actual cause instead of guessing is the habit that separates configuration work from real engineering.

## Resume Bullet

Configured SailPoint IdentityIQ authoritative HR source with a custom 13 attribute schema and correlation rules, aggregating 5 test identities with full attribute mapping from a CSV based HR export. Resolved a file not found exception during initial aggregation testing and confirmed a clean, successful run afterward.
