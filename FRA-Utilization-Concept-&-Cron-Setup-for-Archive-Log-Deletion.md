# Introduction to FRA

Fast Recovery Area (FRA) is a centralized storage location in Oracle Database used for recovery-related files.

FRA stores:

* Archive logs
* Flashback logs
* RMAN backups
* Control file autobackups
* Redo log copies

FRA helps manage recovery files automatically and simplifies backup and recovery operations.

# FRA Configuration

## Check FRA Location

<img width="992" height="127" alt="image" src="https://github.com/user-attachments/assets/6c575dda-90ff-4934-9cd7-3f06025da5dd" />

## Check FRA Size

<img width="1010" height="167" alt="image" src="https://github.com/user-attachments/assets/b8ef5f28-3ec1-494a-bb36-e93177c4e77d" />

## Configure FRA (if not configured)

<img width="977" height="220" alt="image" src="https://github.com/user-attachments/assets/a1227d17-fd7b-45af-9f34-a1131704745b" />

<img width="981" height="265" alt="image" src="https://github.com/user-attachments/assets/ea805eae-78c3-44f9-bfd4-c188e4379658" />

# FRA Utilization Monitoring

If FRA becomes full:

* Archiver process stops
* Database hangs
* ORA-19809 error occurs
* Database may stop accepting transactions

Hence monitoring FRA usage is critical.

## Check FRA Usage

<img width="1061" height="293" alt="image" src="https://github.com/user-attachments/assets/d0b12555-4a2f-487a-bcca-60081f5f6fbb" />

## Check Archive Log Usage Inside FRA

<img width="1026" height="441" alt="image" src="https://github.com/user-attachments/assets/6607c99e-9814-4c80-9d97-bbc76bd061a9" />

# Archive Log Deletion Concept

Archive logs must be deleted based on:

* Backup completion
* Retention policy
* Recovery requirements
* Data Guard configuration (if applicable)

Important rule:

Never delete archive logs manually without RMAN
Always use RMAN for safe deletion.

# RMAN Archive Log Deletion Commands

Connect to RMAN:

<img width="996" height="272" alt="image" src="https://github.com/user-attachments/assets/5b5f5f8a-e366-4aa4-8cf7-1638ec296e20" />

## Delete Archive Logs Older Than 7 Days

<img width="993" height="222" alt="image" src="https://github.com/user-attachments/assets/1a491898-8e12-4a46-85be-11cf7d4d9c2a" />

## Delete Archive Logs After Backup

<img width="970" height="197" alt="image" src="https://github.com/user-attachments/assets/aed5caa5-2adb-44b4-9396-ba211be8e49e" />

## Backup and Delete Input

<img width="1016" height="477" alt="image" src="https://github.com/user-attachments/assets/bbab405e-ac67-4766-be13-0465ee3836cd" />

It is becauase backup destination is probably set like this:

`CONFIGURE CHANNEL DEVICE TYPE DISK FORMAT '/backup/%U';`

So, need to create manual `/backup' directory

<img width="951" height="120" alt="image" src="https://github.com/user-attachments/assets/2783baf1-6755-4ea7-926d-91c42672cd07" />

<img width="938" height="723" alt="image" src="https://github.com/user-attachments/assets/df573b13-67bb-4cfa-8e5d-0f281acdc514" />

## Delete Expired Archive Logs

<img width="981" height="166" alt="image" src="https://github.com/user-attachments/assets/21a4de45-95ce-4dcf-a88b-8fb95d7c68be" />

<img width="965" height="225" alt="image" src="https://github.com/user-attachments/assets/20e3e5bf-e67c-4ac4-9cbf-adbee10f7de1" />

# FRA Retention Policy

Configure RMAN retention policy:

<img width="972" height="192" alt="image" src="https://github.com/user-attachments/assets/13efb2a3-c6e6-4d0a-a9e6-45c7db053bc0" />

Delete obsolete backups:

<img width="962" height="221" alt="image" src="https://github.com/user-attachments/assets/6f5e1c73-fcc7-4f9a-89f3-f15c068be5fb" />

This helps FRA auto-manage files.

# Shell Script for Archive Deletion

Create script:

<img width="963" height="47" alt="image" src="https://github.com/user-attachments/assets/da09e4ac-2e9e-4587-828e-a8c288ef7dd5" />

## Script Content

<img width="1023" height="528" alt="image" src="https://github.com/user-attachments/assets/4c401b68-210d-4ad9-8aca-8f55c335696e" />

Make executable:

<img width="962" height="237" alt="image" src="https://github.com/user-attachments/assets/9cee4b30-d2b6-4e0a-bcc6-3742a5f47a9b" />

# Cron Setup for Archive Deletion

Edit crontab:

<img width="947" height="48" alt="image" src="https://github.com/user-attachments/assets/a7c0e8a1-6b89-4ae6-a456-e25483113e44" />

## Run Daily at 1 AM

<img width="978" height="372" alt="image" src="https://github.com/user-attachments/assets/091e4a21-68ce-415b-a41f-c92831267310" />
<img width="975" height="72" alt="image" src="https://github.com/user-attachments/assets/74ba3fdf-3b6e-47eb-9fb5-44e7e57cfb0f" />

## Run Every 6 Hours

<img width="972" height="337" alt="image" src="https://github.com/user-attachments/assets/712a1976-10a2-4a12-a6ca-9d78a649cc09" />
<img width="975" height="72" alt="image" src="https://github.com/user-attachments/assets/3ed6046a-f5f0-4bb0-9c07-1a10a57ac2dd" />
