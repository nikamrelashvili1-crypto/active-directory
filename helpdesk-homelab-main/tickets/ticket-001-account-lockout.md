# Ticket 001 — User Account Locked Out

## Issue
End user Josh Smith reported being unable to log into his workstation. He stated his account appeared to be locked.

## Symptoms
- User could not log in at the Windows 11 Client VM
- Login screen displayed a message indicating the account was locked out

## Environment
- AD Environment: Windows Server VM / Windows 11 Client VM (VirtualBox)
- Ticketing: Spiceworks Cloud Help Desk (host OS)
- Tools: Active Directory, Windows PowerShell

## Troubleshooting Steps
1. Received ticket from John Smith via the Spiceworks user portal

![Ticket submitted via user portal](../screenshots/IT-001/01-ticket-account-lockout-jsmith.png)

2. Set ticket status to Open in Spiceworks

![Ticket set to In Progress](../screenshots/IT-001/03-virtualbox-jsmith-lockout-error.png)

3. Opened Windows PowerShell as Administrator on the Windows Server VM
4. Ran the following command to confirm the lockout:
   Get-ADUser -Identity [josh.smith] -Properties LockedOut
5. Confirmed LockedOut status returned as True

![LockedOut True - PowerShell output](../screenshots/IT-001/04-powershell-jsmith-lockedout-true.png)

## Root Cause
The user exceeded the domain account lockout threshold of 3 consecutive failed login attempts, triggering an automatic lockout per the Default Domain Password Policy configured in Group Policy.

## Resolution
Ran the following command in PowerShell on the Windows Server VM to unlock the account:
   Unlock-ADAccount -Identity [josh.smith]
Confirmed the account was unlocked by rerunning Get-ADUser and verifying LockedOut returned as False.
Returned to Spiceworks and updated the ticket status to Closed.

![LockedOut False - Account unlocked](../screenshots/IT-001/05-ad-jsmith-unlock-account-checkbox.png)

## Verification
User was able to log in successfully on the Windows 11 Client VM after the account was unlocked.

![Ticket marked Resolved in Spiceworks](../screenshots/IT-001/06-ad-jsmith-account-unlocked.png)

## Tools Used
- Windows PowerShell (Windows Server VM)
- Active Directory Users and Computers
- Spiceworks Cloud Help Desk

## What I Learned
Practiced identifying and resolving account lockouts using PowerShell AD cmdlets. Gained an understanding of how the domain lockout policy automatically locks accounts after repeated failed login attempts and how to verify and resolve the lockout as a help desk technician.
