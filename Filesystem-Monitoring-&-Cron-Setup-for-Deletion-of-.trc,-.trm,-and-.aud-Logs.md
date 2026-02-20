# Introduction

In Oracle environments, diagnostic and audit files are continuously generated. These include:

* .trc (Trace files)
* .trm (Trace metadata files)
* .aud (Audit files)

If not monitored and cleaned regularly, these files can:

* Fill up filesystem
* Cause database hang
* Stop archiver process
* Lead to production outage

Therefore, filesystem monitoring and automated cleanup using cron is a critical DBA responsibility.

# Location of Log Files

## Trace Files (.trc, .trm)

Trace files are stored under ADR (Automatic Diagnostic Repository):

ADR introduced in Oracle Database 11g

Typical location:

<img width="970" height="122" alt="image" src="https://github.com/user-attachments/assets/4a1ba29d-9cec-4a6c-bd61-9cdb3ee816b1" />

## Audit Files (.aud)

Traditional audit files location:

<img width="987" height="53" alt="image" src="https://github.com/user-attachments/assets/156c9109-ca1d-45ff-a464-7b65a0db0f91" />

Or check from database:

<img width="1050" height="342" alt="image" src="https://github.com/user-attachments/assets/c7b36161-f08d-4cb8-bdd5-a13d7898865e" />

# Filesystem Monitoring

## Check Filesystem Usage (Linux)

<img width="1016" height="358" alt="image" src="https://github.com/user-attachments/assets/6ef89bb3-bc11-42ac-a913-897a6fe51f92" />

To check specific mount point:

<img width="952" height="122" alt="image" src="https://github.com/user-attachments/assets/90b53b6f-2ddc-48d7-8312-f9ff7d5d0706" />

## Check Directory Size

<img width="938" height="95" alt="image" src="https://github.com/user-attachments/assets/993ccb67-06d5-4cba-ad55-85add7730edd" />

Check trace directory:

<img width="1035" height="97" alt="image" src="https://github.com/user-attachments/assets/de83bae0-ce32-4d35-8a42-38ef85686da7" />

## Find Large Files

<img width="1093" height="367" alt="image" src="https://github.com/user-attachments/assets/c1d33fad-53c5-4c03-9cc7-acd5352d6525" />

# Cleanup Strategy

Best practice:

* Keep last 7–15 days files
* Delete older than 15 or 30 days
* Never delete active files
* Take backup before large cleanup

# Script for Deleting Old .trc, .trm, .aud Files

Create cleanup script:

<img width="1035" height="96" alt="image" src="https://github.com/user-attachments/assets/e311b0fd-2706-4796-8039-53f4e9221834" />

## Script Content

<img width="1521" height="817" alt="image" src="https://github.com/user-attachments/assets/8f6dc20c-4126-4168-a091-898ee804a488" />

Make script executable:

<img width="1032" height="212" alt="image" src="https://github.com/user-attachments/assets/231d10e2-42b5-4658-9a36-3c7cd9e99a2d" />

# Testing the Script

Run manually:

<img width="1026" height="32" alt="image" src="https://github.com/user-attachments/assets/f3235804-62b3-4e7b-8633-12f3a95822be" />

Check log:

<img width="1021" height="308" alt="image" src="https://github.com/user-attachments/assets/f3586ac4-3867-4f3e-917b-82f11d073148" />

# Cron Setup for Automated Cleanup

Edit crontab for oracle user:

<img width="1035" height="32" alt="image" src="https://github.com/user-attachments/assets/e20f14fc-0172-4fe6-95da-a76e0add1dba" />

Run Daily at 2 AM

<img width="948" height="175" alt="image" src="https://github.com/user-attachments/assets/55036799-5fdf-4d91-adfe-3133d67775e6" />

<img width="962" height="71" alt="image" src="https://github.com/user-attachments/assets/e28ec5d9-fd4a-4adc-a955-7023989e0337" />

Run Every Sunday

<img width="937" height="181" alt="image" src="https://github.com/user-attachments/assets/196c52cc-58c1-4332-9688-49d7a95d2978" />

<img width="962" height="71" alt="image" src="https://github.com/user-attachments/assets/12992fa2-cf7d-478d-85ac-9dd9cf072bdd" />

