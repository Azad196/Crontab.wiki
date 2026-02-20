# Introduction

Backup is one of the most critical responsibilities of a DBA. A proper backup policy ensures:

* Data protection
* Disaster recovery readiness
* Business continuity
* Compliance requirements

In Oracle environments, backups are typically performed using Recovery Manager (RMAN), which provides block-level backup and recovery.

# Backup Policy Concept

A Backup Policy defines:

* Backup type
* Backup frequency
* Retention period
* Storage location
* Recovery objectives

# Types of Backups

## Full Database Backup

Backs up entire database including:

* Datafiles
* Control file
* SPFILE

RMAN command:

<img width="1036" height="258" alt="image" src="https://github.com/user-attachments/assets/d1dc88dd-8081-41bb-8b11-2e7bd05deaaa" />

<img width="1018" height="367" alt="image" src="https://github.com/user-attachments/assets/7d070ff7-63f0-4d97-99a0-268079e60ea2" />

## Incremental Backup

Backs up only changed blocks since last backup.

## Level 0 (Base Backup)

<img width="1013" height="315" alt="image" src="https://github.com/user-attachments/assets/bf731996-ce79-40e1-8e50-1c2b01bae416" />

## Level 1 (Changed Blocks)

<img width="1012" height="317" alt="image" src="https://github.com/user-attachments/assets/ac3bcf05-7a62-4579-9c05-5c1ca39f2b65" />

## Archive Log Backup

Required in ARCHIVELOG mode.

Check mode:

<img width="947" height="220" alt="image" src="https://github.com/user-attachments/assets/dfec46a5-0c29-42ec-8142-62b3834afcfe" />

Backup archive logs:

<img width="1068" height="698" alt="image" src="https://github.com/user-attachments/assets/bed6edb4-6b6a-4ba0-b857-fabf7fe3d16d" />

## Controlfile & SPFILE Backup

<img width="961" height="466" alt="image" src="https://github.com/user-attachments/assets/e89f8993-53b2-43de-9115-5fdecf22db45" />

<img width="805" height="462" alt="image" src="https://github.com/user-attachments/assets/daf96919-d9de-4e8e-b2b9-fe401bd6f2d4" />

Enable autobackup:

<img width="930" height="206" alt="image" src="https://github.com/user-attachments/assets/2fe28225-e110-4486-979e-b1f3b89e5480" />

# RMAN Configuration

Connect to RMAN:

<img width="977" height="212" alt="image" src="https://github.com/user-attachments/assets/599e5c13-8668-49ab-b986-8037da0e0587" />

## Configure Retention Policy

<img width="855" height="193" alt="image" src="https://github.com/user-attachments/assets/658f4ff5-8de3-4f9c-9eb4-61a42bf806f2" />

Or redundancy:

<img width="851" height="246" alt="image" src="https://github.com/user-attachments/assets/030caac7-eea3-41e2-a6c6-b20a2ff1ad2c" />

## Configure Backup Format

<img width="945" height="223" alt="image" src="https://github.com/user-attachments/assets/e16518d0-5f14-4ab1-bf77-ab08a58f299e" />

## Delete Obsolete Backups

<img width="980" height="692" alt="image" src="https://github.com/user-attachments/assets/bd0cbc62-1fad-486a-8735-47704acd04f7" />

# Backup Shell Script Creation

Create script:

<img width="1005" height="50" alt="image" src="https://github.com/user-attachments/assets/496f11d1-73a5-4cc0-a69a-21886ffabd42" />

## Full Backup Script

<img width="932" height="482" alt="image" src="https://github.com/user-attachments/assets/80fd0fa4-3b30-4490-b659-ea3963af9839" />

## Make executable:

<img width="968" height="191" alt="image" src="https://github.com/user-attachments/assets/58a9d418-7677-4109-a6dd-0e80698b2c31" />

# Incremental Backup Script

<img width="1013" height="473" alt="image" src="https://github.com/user-attachments/assets/f293ef5f-5dd2-4094-80f2-fc323b4ad754" />

## Make executable:

<img width="1003" height="218" alt="image" src="https://github.com/user-attachments/assets/036e7689-3ff2-4a19-969a-a238babac48e" />

# Cron Setup for Backup

Edit crontab:

<img width="881" height="45" alt="image" src="https://github.com/user-attachments/assets/9a639b8d-7c8c-495a-9b46-2c36fd563e3d" />

## Weekly Full Backup (Sunday 2 AM)

<img width="951" height="221" alt="image" src="https://github.com/user-attachments/assets/e23aabec-459d-4141-9200-86748258d870" />
<img width="871" height="71" alt="image" src="https://github.com/user-attachments/assets/53ce1833-a45c-4c1e-9ca0-48d83c338fa5" />

## Daily Incremental Backup (Mon–Sat 2 AM)

<img width="915" height="265" alt="image" src="https://github.com/user-attachments/assets/5d4548c1-540f-4c87-8f9c-5b886df9490e" />
<img width="871" height="71" alt="image" src="https://github.com/user-attachments/assets/bc26b72a-a212-4678-9681-5a62b0583e08" />

