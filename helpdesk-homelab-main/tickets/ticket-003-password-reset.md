# Ticket 003 — Password Reset Request

## Issue
End user Sally Doe reported that she is unable to log into her workstation. She stated she was unsure if her password had been changed over the weekend.

## Symptoms
- User could not log in at the Windows 11 Client VM
- User was unsure if her password had been changed or expired

## Environment
- AD Environment: Windows Server VM / Windows 11 Client VM (VirtualBox)
- Ticketing: Spiceworks Cloud Help Desk (host OS)
- Tools: Active Directory Users and Computers, Windows PowerShell

## Troubleshooting Steps
1. Received ticket from Sally Doe via the Spiceworks user portal

![Ticket submitted via user portal](../screenshots/IT-003/01-ticket-password-help-sallydoe.png)

2. Set ticket status to Open in Spiceworks
3. Opened Active Directory Users and Computers on the Windows Server VM
4. Located Sally Doe's account and checked the Account tab for password status and expiration
5. Confirmed the password needed to be reset

![Sally Doe account in Active Directory](../screenshots/IT-003/02-ad-sallydoe-force-password-change.png)

6. Right-clicked Sally Doe's account and selected Reset Password
7. Set a new temporary password and checked "User must change password at next logon"

![Password reset dialog in ADUC](../screenshots/IT-003/03-virtualbox-password-must-change-prompt.png)
![Password reset dialog in ADUC](../screenshots/IT-003/04-virtualbox-sallydoe-new-password-screen.png)

8. Communicated the temporary password to the user securely

## Root Cause
The user's password had either expired or been changed, preventing her from logging in. A password reset was required to restore access.

## Resolution
Reset Sally Doe's password in Active Directory Users and Computers on the Windows Server VM. Enabled the "User must change password at next logon" option so she would be prompted to set her own password on first login. Returned to Spiceworks and updated the ticket status to Closed.

## Verification
User was able to log in successfully on the Windows 11 Client VM using the temporary password and was prompted to set a new password.

![Successful login after password reset](../screenshots/IT-003/05-virtualbox-sallydoe-logged-in.png)

## Tools Used
- Active Directory Users and Computers (Windows Server VM)
- Windows PowerShell (Windows Server VM)
- Spiceworks Cloud Help Desk

## What I Learned
Practiced performing a password reset in Active Directory and learned the importance of enabling "User must change password at next logon" to ensure the user sets their own secure password. Also reinforced that vague user reports like "I cannot log in" can have multiple causes and require checking AD account status before taking action.
