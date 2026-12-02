01 — Workstation Security Policy

1. Objective

The objective of this configuration is to centrally enforce workstation screen-lock security through Active Directory Group Policy.

This prevents unauthorized access to unattended workstations.

2. Environment

Domain Controller: Windows Server 2025

Client: Windows 11

Domain: LAB.LOCAL

Management Tool: Group Policy Management Console (GPMC)

GPO Name: GPO-Workstation-Security

Target User: Sarah Weber

3. Configuration

Created a new Group Policy Object named GPO-Workstation-Security.

Configured the following policies:

Location:

User Configuration → Policies → Administrative Templates → Control Panel → Personalization

Policy

Configuration

Enable screen saver

Enabled

Password protect the screen saver

Enabled

Screen saver timeout

600 seconds

4. Purpose of Each Setting

Enable screen saver: Allows the screen saver to activate.

Password protect the screen saver: Requires authentication when returning from the screen saver.

Screen saver timeout: Sets the inactivity period to 10 minutes.

5. Testing and Verification

Updated Group Policy on the Windows 11 client using:

gpupdate /force

Verified applied policies using:

gpresult /r

Additional verification was performed through Windows screen saver settings.

6. Expected Outcome

The domain user receives centrally managed screen-lock settings.

After 10 minutes of inactivity, the screen saver activates and requires authentication when the user returns.

7. Skills Demonstrated

Active Directory Group Policy Management

Centralized Windows workstation administration

Windows security configuration

Group Policy troubleshooting

PowerShell and command-line administration
