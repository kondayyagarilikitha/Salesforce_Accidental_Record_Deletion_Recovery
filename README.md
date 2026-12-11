# Accidental Record Deletion Recovery

## Project Overview

Accidental Record Deletion Recovery is a Salesforce CRM project designed to prevent permanent data loss caused by accidental Account deletion.

The project implements a Soft Delete mechanism and a Manager Account Recovery process using Salesforce Screen Flows, custom fields, custom permissions and permission sets.

## Objectives

- Prevent permanent loss of important Account records.
- Allow authorized managers to recover soft-deleted Accounts.
- Maintain a history of deletion and recovery activities.
- Implement permission-based access restrictions.
- Track deletion and recovery details for accountability.

## Technologies Used

- Salesforce CRM
- Salesforce Flow Builder
- Salesforce Custom Objects
- Salesforce Custom Fields
- Custom Permissions
- Permission Sets
- Salesforce Lightning Experience

## Key Features

### 1. Account Soft Delete Flow
Allows users with the required access to soft-delete an Account by changing its Record Status to Soft Deleted.

### 2. Manager Account Recovery Flow
Allows authorized managers to recover eligible soft-deleted Accounts and restore their status to Active.

### 3. Record Recovery History
Maintains a separate history record for every successful soft deletion and recovery operation.

### 4. Role-Based Access Control
Uses a Custom Permission and Permission Set to restrict recovery functionality to authorized managers.

### 5. Recovery Tracking
Tracks deletion details, recovery details and the number of successful recovery operations.

## Project Structure


Accidental-Record-Deletion-Recovery/
│

├── Documentation/

├── Screenshots/

│   ├── A-Data-Model/

│   ├── B-Account-Actions/

│   ├── C-Security/

│   ├── D-Flows/

│   ├── Testing/

│   └── Record-Recovery-History/

│
├── Salesforce-Metadata/

└── README.md


## Testing

The project was tested for:

- Account Soft Deletion
- Deletion History Creation
- Repeated Soft Deletion
- Account Recovery
- Recovery History Creation
- Recovery Count Update
- Recovery Eligibility
- Recovery Cancellation
- Soft Deletion After Recovery
- Manager and Non-Manager Access Restrictions

## Project Outcome

The project demonstrates how Salesforce declarative automation, record tracking and permission-based security can be combined to reduce accidental data loss and support controlled Account recovery.

## Documentation

Refer to the Documentation folder for the detailed project report and the Screenshots folder for implementation and testing evidence.
