# Patient Assistant System

An AI-powered patient assistance workflow built with **UiPath Studio
Web, UiPath AI Agents, UiPath Apps, and UiPath Maestro BPMN**. The
solution collects basic patient and symptom information, creates a
structured summary, assesses symptom severity using a supplied reference
dataset, supports doctor review, and generates an email response.

## Overview

The Patient Assistant System is designed to support an organized
patient-intake and triage workflow. It uses multiple AI agents and a
UiPath application, coordinated through a Maestro BPMN process.

The workflow is intended to assist with information organization and
escalation. It does **not** provide a medical diagnosis or replace
assessment by a qualified healthcare professional.

## Main Features

-   Patient information and symptom intake.
-   AI-generated summary of the information provided.
-   Symptom severity assessment using the configured patient symptom
    reference dataset.
-   Recommended next-action output based on the matched reference
    information.
-   Doctor approval/review application.
-   Automated patient email generation and sending.
-   Workflow orchestration using UiPath Maestro BPMN.

## Patient Information Collected

The process definition includes these input fields:

-   Name
-   Age
-   Gender
-   Email
-   Symptoms
-   Symptoms duration

## Workflow

1.  **Patient Intake:** The process receives the patient's details and
    reported symptoms.
2.  **Query Assistant Agent:** Organizes the supplied patient
    information into a concise summary, including reported symptoms,
    duration, a neutral observation, and a medical disclaimer.
3.  **Severity Analysis Agent:** Compares the reported symptoms with the
    configured Excel symptom reference dataset and returns a severity
    level and action. The configured output levels are Low, Medium,
    High, Critical, or Unknown.
4.  **Doctor Approval App:** Provides a human review/approval step in
    the workflow.
5.  **Email Generation Agent:** Creates a patient email body using the
    supplied patient details, severity, and action.
6.  **Send Email:** Sends the generated email through the configured
    email integration.

## Project Components

  -----------------------------------------------------------------------
  Component                           Purpose
  ----------------------------------- -----------------------------------
  Maestro BPMN                        Orchestrates the end-to-end
                                      workflow

  Query Assistant Agent               Creates a factual
                                      patient-information and symptom
                                      summary

  Severity Analysis Agent             Assesses severity against the
                                      configured symptom reference
                                      dataset

  Doctor Approval App                 Supports doctor review and
                                      approval/rejection

  Email Generation Agent              Generates the patient email body

  SendEmail                           Handles email sending
  -----------------------------------------------------------------------

## Technology Stack

-   **Automation:** UiPath Studio Web
-   **AI Agents:** UiPath AI Agents
-   **Workflow orchestration:** UiPath Maestro BPMN
-   **Human review application:** UiPath Apps
-   **Reference data:** Excel symptom severity dataset
-   **Communication:** Configured email integration

## Getting Started

1.  Download or clone this repository.
2.  Locate the exported UiPath solution file (`.uis`), if included.
3.  Open UiPath Studio Web using an account with access to the required
    UiPath services.
4.  Import the solution using the supported UiPath solution import
    workflow.
5.  Review the Maestro process and each included project.
6.  Configure the required connections, permissions, email integration,
    and symptom reference dataset.
7.  Test the workflow with sample, non-sensitive data.
8.  Verify the doctor review and email steps before using the workflow.

The exact setup may depend on your UiPath environment, connected
services, and permissions.

## Repository Contents

The uploaded solution export contains these main project areas:

``` text
Patient-Assistant-System/
├── Maestro BPMN/
├── Query_Assistant_Agent/
├── Severity_Analysis_Agent/
├── Doctor Approval App/
├── Email_Generation_Agent/
├── SendEmail/
├── resources/
├── userProfile/
├── SolutionStorage.json
└── Patient_Assistant_System.uis
```

Folder and file names may differ slightly depending on how the solution
is exported or uploaded.

## Important Notes

-   The severity assessment depends on the accuracy and completeness of
    the configured reference dataset.
-   The system is an educational/automation project, not a clinically
    validated diagnostic tool.
-   A qualified healthcare professional should make medical decisions.
-   Do not upload real patient records, passwords, API keys, access
    tokens, or private email credentials to a public GitHub repository.
-   Before publishing the exported solution, review connection files and
    configuration data and remove personal account identifiers or
    sensitive information. Keep credentials in secure UiPath assets or
    connections instead of source files.

## Future Enhancements

-   Add secure integration with hospital or clinic systems.
-   Add patient request tracking and status updates.
-   Expand and maintain the symptom reference dataset with qualified
    clinical oversight.
-   Add reporting and workflow analytics.
-   Add additional notification channels for approved escalation
    workflows.

## Contributors

Add the names of all project team members here.

## License

This project is developed for educational purposes. Add an appropriate
open-source license if you intend to permit reuse or distribution.
