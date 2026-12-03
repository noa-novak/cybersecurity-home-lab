# Workstation Security Policy

> **Status:** Group Policy application verified; end-to-end idle-lock behaviour still needs a practical test.\
> **Domain:** `lab.local`\
> **GPO:** `GPO-WorkStationSecurity`

## 1. Objective

Configure a centrally managed workstation security policy through Active Directory Group Policy. The intended outcome is to require users to authenticate when returning to an unattended workstation after the configured inactivity period.

## 2. Lab environment

  Component             Configuration
  --------------------- ---------------------------
  Domain                `lab.local`
  Domain controller     `WIN-SRV01.lab.local`
  Client                Windows 11
  Test user             Sarah Weber
  Test user's OU        `HR`
  Group Policy Object   `GPO-WorkStationSecurity`

## 3. Group Policy configuration

**Policy path**

`User Configuration → Policies → Administrative Templates → Control Panel → Personalization`

  Policy setting                      Configured state
  ----------------------------------- --------------------------------------
  Enable screen saver                 Enabled
  Password protect the screen saver   Enabled
  Screen saver timeout                Enabled --- 600 seconds (10 minutes)

![Screen saver policy settings](../evidence/02-gpo-screen-saver-configuration.png)

## 4. GPO scope and linking

`GPO-WorkStationSecurity` was linked to the `lab.local` domain root. This allows it to apply to users in the domain's OU hierarchy, subject to normal Group Policy processing, inheritance, and filtering.

The test account Sarah Weber is located in:

`CN=Sarah Weber,OU=HR,DC=lab,DC=local`

![GPO linked to lab.local](../evidence/01-gpo-linked-to-domain.png.png)

## 5. Validation

### 5.1 Refresh Group Policy

Run on the Windows 11 domain-joined client:

``` powershell
gpupdate /force
```

**Observed result:** Computer Policy and User Policy updates completed successfully in Sarah Weber's session.

![Successful Group Policy refresh](../evidence/03-gpupdate-success.png)

Additional screenshot showing the Computer Policy refresh:

![Computer Policy refresh](../evidence/03-gpupdate-computer-policy.png)

### 5.2 Verify the applied user policy

Run:

``` powershell
gpresult /r /scope user
```

**Observed result:** `GPO-WorkStationSecurity` appeared under **Applied Group Policy Objects** for `LAB\sarah.weber`.

The output identified Sarah's distinguished name as:

`CN=Sarah Weber,OU=HR,DC=lab,DC=local`

![gpresult showing the applied GPO](../evidence/04-gpresult-applied-policy.png)

### 5.3 Verify client screen-lock settings

Open the Screen Saver Settings dialog:

`Win + R → control desk.cpl,,@screensaver`

The client settings window showed a 10-minute wait period and the option to display the logon screen on resume selected.

![Windows screen saver settings](../evidence/05-windows-screen-lock-settings.png)

**Verification limitation:** The screenshot shows the configured timeout and resume option, but the screen saver selection itself displays "(None)". An actual idle-time lock and re-authentication test has not yet been captured. End-to-end lock behaviour is therefore not yet marked as fully verified.

## 6. Troubleshooting notes

During initial testing, Sarah Weber did not receive the intended GPO because her account was in the `HR` OU while the GPO was initially linked only to the `IT` OU.

The `gpresult` output showed Sarah's distinguished name under `OU=HR` and did not list the custom GPO as applied. The GPO was subsequently linked at the `lab.local` domain root.

After refreshing Group Policy, both Computer Policy and User Policy updated successfully. A subsequent `gpresult /r /scope user` confirmed that `GPO-WorkStationSecurity` was applied to Sarah.

Useful diagnostic commands:

``` powershell
whoami
echo $env:LOGONSERVER
nltest /dsgetdc:lab.local
gpupdate /force
gpresult /r /scope user
```

## 7. Outcome and next steps

**Completed**

-   Created `GPO-WorkStationSecurity`.
-   Configured the three screen saver policy settings.
-   Linked the GPO at the domain root.
-   Successfully refreshed Computer and User Group Policy for Sarah.
-   Confirmed the GPO appears in Sarah's applied user policies.
-   Captured the client screen saver settings.

**Still to do**

1.  Perform and capture an actual idle-time lock and resume-authentication test.
2.  Review whether the earlier link to the `IT` OU should be removed, leaving the domain-level link as the intended scope.
3.  Review the final GPO scope and filtering as the lab grows.

------------------------------------------------------------------------

*This documentation reflects the configuration and evidence captured so far. End-to-end idle lock behaviour is not marked as verified until the final practical test is completed.*
