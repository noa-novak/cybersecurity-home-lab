# Workstation Security Policy

> **Status:** Implemented; policy application verified. End-to-end
> idle-lock behaviour is pending a practical test.\
> **Domain:** `lab.local`\
> **GPO:** `GPO-WorkStationSecurity`

## 1. Objective

Configure a centrally managed workstation screen-lock policy through
Active Directory Group Policy. The intended security outcome is to
require users to authenticate when returning to an unattended
workstation after the configured inactivity period.

The GPO is linked at the domain level so it can apply to users in the
domain's organizational units, subject to normal Group Policy
processing, inheritance, and filtering.

## 2. Lab environment

  Component                 Configuration
  ------------------------- ---------------------------
  Domain                    `lab.local`
  Domain controller         `WIN-SRV01.lab.local`
  Server operating system   Windows Server 2025
  Client operating system   Windows 11
  Test user                 Sarah Weber
  Test user's OU            `HR`
  Group Policy Object       `GPO-WorkStationSecurity`

## 3. Group Policy configuration

**Policy path**

`User Configuration → Policies → Administrative Templates → Control Panel → Personalization`

  Policy setting                      Configured state
  ----------------------------------- --------------------------------------
  Enable screen saver                 Enabled
  Password protect the screen saver   Enabled
  Screen saver timeout                Enabled --- 600 seconds (10 minutes)

The Windows client displays a 10-minute wait period and has the option
to display the logon screen on resume selected. These controls are
greyed out in the client settings window, consistent with the settings
being managed by policy.

> **Verification note:** The client settings screenshot shows the screen
> saver selection as "(None)". The configured policy values and their
> application are documented below, but an actual idle-time lock/resume
> test has not yet been captured. Complete that test before claiming the
> end-to-end lock behaviour has been fully verified.

## 4. GPO scope and linking

`GPO-WorkStationSecurity` was linked to the `lab.local` domain root.

This makes the GPO available for processing by users in the domain's OU
hierarchy, unless another Group Policy condition prevents application
(for example, security filtering, blocked inheritance, or a conflicting
policy).

The test account, Sarah Weber, is located in:

`CN=Sarah Weber,OU=HR,DC=lab,DC=local`

The GPO was successfully listed as an applied user Group Policy Object
for Sarah.

## 5. Validation and test results

### 5.1 Refresh Group Policy

Run on the Windows 11 domain-joined client:

``` powershell
gpupdate /force
```

**Observed result:** Both Computer Policy and User Policy updates
completed successfully while signed in as Sarah Weber.

### 5.2 Verify the applied user policy

Run:

``` powershell
gpresult /r /scope user
```

**Observed result:** `GPO-WorkStationSecurity` appeared under **Applied
Group Policy Objects** for `LAB\sarah.weber`.

The output also identified Sarah's distinguished name as:

`CN=Sarah Weber,OU=HR,DC=lab,DC=local`

### 5.3 Verify client screen-lock settings

Open the Screen Saver Settings dialog:

`Win + R → control desk.cpl,,@screensaver`

**Observed result:** - Wait time displayed as 10 minutes. - "On resume,
display logon screen" was checked. - The relevant controls were greyed
out.

The actual idle-time lock and re-authentication behaviour remains to be
tested and captured.

## 6. Evidence

Store the screenshots in:

`01-active-directory/evidence/group-policy/`

  -----------------------------------------------------------------------------
  Filename                                  What it demonstrates
  ----------------------------------------- -----------------------------------
../evidence/01-gpo-linked-to-domain.png.png            `GPO-WorkStationSecurity` linked to
                                            the `lab.local` domain root
../evidence/02-gpo-screen-saver-configuration.png  The three configured screen saver
                                            policy settings
../evidence/03-gpupdate-success.png              Successful Computer Policy and User
                                            Policy refresh under Sarah's
                                            session

../evidence/03-gpupdate-computer-policy.png         `GPO-WorkStationSecurity` listed as
                                            an applied user GPO for Sarah

../evidence/04-gpresult-applied-policy.png    Client displays the 10-minute
                                            timeout and selected
                                            logon-screen-on-resume option
  -----------------------------------------------------------------------------

Planned additional evidence:

  ---------------------------------------------------------------------------
  Filename                    What it should          Status
                              demonstrate             
  --------------------------- ----------------------- -----------------------
../evidence/05-windows-screen-lock-settings.png   Workstation locks after Not yet captured
                              the inactivity period   
                              and requires            
                              authentication to       
                              resume                  

  ---------------------------------------------------------------------------

## 7. Troubleshooting notes

During initial testing, Sarah Weber did not receive the GPO because her
account was in the `HR` OU while the GPO was initially linked only to
the `IT` OU.

The `gpresult` output showed Sarah's distinguished name under `OU=HR`
and no applicable custom GPO. The GPO was subsequently linked at the
`lab.local` domain root.

After refreshing Group Policy, both Computer Policy and User Policy
updated successfully. A subsequent `gpresult /r /scope user` confirmed
that `GPO-WorkStationSecurity` was applied to Sarah.

Useful diagnostic commands:

``` powershell
whoami
echo $env:LOGONSERVER
nltest /dsgetdc:lab.local
gpupdate /force
gpresult /r /scope user
```

## 8. Outcome and next steps

**Completed** - Created `GPO-WorkStationSecurity`. - Configured the
three screen saver policy settings. - Linked the GPO at the domain
root. - Successfully refreshed Computer and User Group Policy for
Sarah. - Confirmed the GPO appears in Sarah's applied user policies. -
Confirmed the client displays the configured 10-minute timeout and
selected logon-screen option.

**Still to do** 1. Perform and capture an actual idle-time lock and
resume-authentication test. 2. Review whether the earlier link to the
`IT` OU should be removed, leaving the domain-level link as the single
intended scope. 3. Review the final GPO scope and filtering as the lab
grows.

------------------------------------------------------------------------

*This documentation reflects the configuration and test evidence
captured so far. End-to-end idle lock behaviour is not marked as
verified until the final practical test is completed.*
