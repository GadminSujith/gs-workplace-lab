# Windows Autopilot Registration App

## About the Project

I originally developed this solution in 2021 to simplify Windows Autopilot registration in a large international IT environment.

The application allows IT support and logistics teams to register newly purchased Windows laptops directly from the Windows Out-of-Box Experience (OOBE).

The solution uses PowerShell, Microsoft Entra ID, Azure Logic Apps and Microsoft Graph API. No additional PowerShell modules are required on the laptop.

## Why I Built This Solution

In large international companies, laptops are often purchased from different manufacturers and local resellers.

Not all resellers offer Windows Autopilot registration services. It can also be difficult to find a single global procurement partner who can provide this service in every country.

I wanted to build a common solution that works independently of the manufacturer or reseller.

The idea was to make Windows Autopilot registration a simple part of the IT procurement process. When a new laptop arrives, the local IT or logistics team can register the device before handing it over to the employee.

I originally introduced this solution in 2021, and it has continued to support the device provisioning process since then.

## Solution Overview

The solution has two main components:

- **PowerShell GUI Application:** Collects device information, authenticates the user and submits the registration request.
- **Azure Logic Apps:** Processes the request, registers the device in Windows Autopilot, checks the deployment profile status and sends notifications.

## Key Features

- Runs directly from Windows OOBE.
- No additional PowerShell modules required on the laptop.
- User-friendly graphical interface using Windows Forms.
- Windows device prerequisite checks.
- Country and department selection.
- Microsoft Entra ID authentication.
- Automatic hardware hash collection.
- Hardware and system information collection.
- Country-based Autopilot group tagging.
- Automated Windows Autopilot registration.
- Device registration status monitoring.
- Deployment profile assignment monitoring.
- Automated email notifications.
- Registration error handling.
- System time synchronization and device restart prompt.

## How It Works

1. The IT supporter starts the application on a new Windows laptop during OOBE.
2. The application checks the device prerequisites.
3. The supporter selects the country and department.
4. The supporter signs in using a corporate work or school account.
5. The application collects the hardware hash and other device information.
6. The collected information is sent to Azure Logic Apps as a JSON payload through HTTPS.
7. Azure Logic Apps registers the device in Windows Autopilot using Microsoft Graph API.
8. The backend checks the registration status and waits for the deployment profile assignment.
9. The supporter receives an email with the registration result.
10. After successful registration and profile assignment, the laptop is ready for the next stage of employee provisioning.

## Device Information

The application collects the following information using native Windows technologies:

- Hardware hash
- Serial number
- Manufacturer
- Device model
- System SKU
- BIOS information
- Windows edition
- Windows build number
- Windows activation information
- Country and department
- Signed-in supporter information

The country is used as the Windows Autopilot group tag. The department information is also included in the JSON payload and can be used for future automation.

## Authentication and Security

The application uses Microsoft Entra ID for user authentication.

The purpose of the authentication is to identify the person who is registering the device.

The client application requires only the Microsoft Graph delegated permission `User.Read`. It does not require administrative permissions to register devices in Windows Autopilot.

The current application uses OAuth 2.0 authorization code flow with PKCE. No client secret is required for the PowerShell application.

The Azure Logic Apps backend uses a system-assigned managed identity to communicate with Microsoft Graph.

This separates user authentication from administrative device registration activities.

### Conditional Access

The application runs during Windows OOBE, before the device is enrolled and managed by Microsoft Intune.

Conditional Access policies that require a compliant or managed device may prevent the user from signing in.

The organization must review its Conditional Access policies and configure a suitable, limited exception where required.

### Backend Security

The current Logic Apps HTTP endpoint uses a signed URL to receive registration requests.

The PowerShell application identifies the signed-in user, but the backend does not independently validate the user's access token.

The configured backend URL must be protected and must not be shared publicly.

## Azure Logic Apps Backend

The Azure Logic Apps workflow is responsible for:

- Receiving the JSON payload from the PowerShell application.
- Validating the required device information.
- Importing the device into Windows Autopilot.
- Monitoring the device import status.
- Checking the deployment profile assignment.
- Handling registration errors and pending requests.
- Sending email notifications to the supporter.

The deployment profiles and group assignments must already be configured in Microsoft Intune.

The workflow monitors the profile assignment. It does not create deployment profiles or Intune groups.

## Notifications and Error Handling

The supporter receives an email based on the result of the registration.

The workflow handles different situations, including:

- Successful device registration and profile assignment.
- Device registration failure.
- Pending device registration.
- Pending deployment profile assignment.
- Missing device information.
- Microsoft Graph API errors.

If a device is already registered in another organization, the registration error can help the supporter investigate the issue and take the required action.

A successful submission from the PowerShell application does not mean that the device is ready. The supporter should wait for the final confirmation from the backend.

## Requirements

### Windows Device

- Windows PowerShell 5.1
- Supported Windows 11 Pro, Enterprise or Education edition
- Administrator access
- Internet connection
- Secure Boot
- Available web browser

No additional PowerShell modules are required on the Windows device.

### Microsoft Cloud Environment

- Microsoft Entra ID
- Microsoft Intune
- Windows Autopilot
- Azure subscription
- Azure Logic Apps
- Microsoft Graph API
- Office 365 Outlook connection for email notifications

## Configuration

### Microsoft Entra App Registration

Create a single-tenant application registration in Microsoft Entra ID.

Configure the application as a mobile and desktop application with the following redirect URI:

`http://localhost`

Add the following Microsoft Graph delegated permission:

`User.Read`

Copy the Application (Client) ID and Directory (Tenant) ID.

Update the following configuration values in the PowerShell script:

- `TenantId`
- `ClientId`
- `BackendUrl`

### Azure Logic Apps

Create an Azure Logic App using the Consumption plan.

Import the provided `workflow.json` file and enable the system-assigned managed identity.

Grant the following Microsoft Graph application permission to the managed identity:

`DeviceManagementServiceConfig.ReadWrite.All`

Configure the Office 365 Outlook connection and update the notification email settings.

Copy the HTTP POST URL from the Logic Apps request trigger and configure it in the PowerShell application.

### Microsoft Intune

Configure the required Windows Autopilot deployment profiles and device groups.

The country-based group tags can be used in dynamic device group rules to support location-based deployment profile assignments.

## Running the Application

The application can be launched directly during Windows OOBE.

Open the command prompt using `Shift + F10` and start the PowerShell script from its saved location.

Example:

`powershell.exe -NoProfile -STA -File "E:\AutopilotRegistration.ps1"`

The drive letter may be different depending on the device.

Complete the prerequisite checks, select the country and department, sign in with your corporate account and submit the device information.

Wait for the backend confirmation before handing the device over to the employee.

## Application Distribution

The PowerShell application can also be packaged as an executable file and distributed through an organization's approved software distribution process.

For example, the application can be hosted in Azure Blob Storage and downloaded through a launcher.

The organization is responsible for protecting the download location, verifying the application and managing the required security approvals.

Packaging the script as an executable does not protect the configuration values from inspection.

## Repository Structure

| File | Description |
|---|---|
| AutopilotRegistration.ps1 | PowerShell GUI application |
| workflow.json | Azure Logic Apps backend workflow |
| README.md | Project documentation |

## Technologies Used

- Windows Autopilot
- Microsoft Intune
- Microsoft Entra ID
- PowerShell
- .NET Windows Forms
- CIM/WMI
- Azure Logic Apps
- Microsoft Graph API
- Azure Managed Identity
- OAuth 2.0 and PKCE
- REST API
- JSON
- Microsoft 365

## Business Benefits

- Common device registration process across global locations.
- Independent of laptop manufacturers and resellers.
- Less manual work for IT support teams.
- No direct Intune administrative access required for local supporters.
- Better control over device registration and deployment readiness.
- Easy integration into the IT procurement process.
- Centralized cloud automation.

## Project Status

I originally developed this solution in 2021 based on a real business requirement in an international enterprise environment.

This repository contains a version of the solution that can be configured and adapted to different Microsoft Intune environments.

Please review the configuration and test the solution in your own environment before using it in production.

## About Me

I am an IT professional with a strong interest in Modern Workplace Engineering, Cloud Automation, Identity and Access Management and Endpoint Security.

I enjoy finding solutions to business problems and reducing manual work through automation.

This project is one example of how I use different technologies together to solve practical IT challenges.
