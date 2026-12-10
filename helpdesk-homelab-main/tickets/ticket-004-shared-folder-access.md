# Ticket 004 — Shared Folder Access Denied

## Issue
End user Michael Brown reported that he is getting an access denied error when trying to open the HR shared folder.

## Symptoms
- User receives an "Access Denied" error when attempting to open the HR shared folder via \\GA-DC-01\HR
- User can log into the domain successfully but cannot access the shared resource

## Environment
- AD Environment: Windows Server VM / Windows 11 Client VM (VirtualBox)
- Ticketing: Spiceworks Cloud Help Desk (host OS)
- Tools: Active Directory Users and Computers

## Troubleshooting Steps
1. Received ticket from Michael Brown via the Spiceworks user portal

![Ticket submitted via user portal](../screenshots/IT-004/01-ticket-hr-folder-access-michaelbrown.png)

2. Set ticket status to Open in Spiceworks

3. Attempted to access \\GA-DC-01\HR on the Windows 11 Client VM to confirm the access denied error

![Access denied error on the Windows 11 Client VM](../screenshots/IT-004/05-file-explorer-network-access-denied.png)

4. Opened Active Directory Users and Computers on the Windows Server VM
5. Located Michael Brown's account and reviewed his group memberships under the Member Of tab
6. Confirmed that Michael Brown was not a member of the HR Shared Folder Access security group

![Michael Brown group membership in ADUC - missing HR group](../screenshots/IT-004/03-ad-michaelbrown-member-of-domain-users-only.png)

7. Added Michael Brown to the HR Shared Folder Access security group

![Michael Brown added to HR Shared Folder Access group](../screenshots/IT-004/08-ad-michaelbrown-hr-group-added.png)

8. Instructed the user to log off and log back on to refresh his security token
9. After logging back on, verified that Michael Brown could now access the HR shared folder

![HR shared folder accessible after fix](../screenshots/IT-004/06-file-explorer-dc01-shared-folders.png)
![HR shared folder accessible after fix](../screenshots/IT-004/07-file-explorer-hr-folder-empty.png)
## Root Cause
Michael Brown was not a member of the HR Shared Folder Access security group in Active Directory. Access to the shared folder is controlled by group membership. Additionally, the original HR Shared Folder Access object had been incorrectly created as the wrong object type rather than a Security Group, which prevented it from being used for folder permissions entirely. This was corrected by deleting the incorrect object and recreating it as a proper Security Group.

## Resolution
1. Deleted the incorrectly created HR Shared Folder Access object in ADUC
2. Recreated it as a proper Security Group (Group scope: Global, Group type: Security)
3. Added Michael Brown to the HR Shared Folder Access security group
4. Applied the group to the HR shared folder permissions on the Windows Server VM
5. Instructed the user to log off and log back on to receive an updated security token
6. Verified the user could access \\GA-DC-01\HR successfully after logging back on
7. Updated the ticket status to Closed in Spiceworks

![Ticket marked Resolved in Spiceworks](../screenshots/IT-004/10-ticket-hr-folder-access-closed.png)

## Verification
Michael Brown was able to open the HR shared folder successfully after being added to the correct security group and logging off and back on.

## Tools Used
- Active Directory Users and Computers (Windows Server VM)
- File Explorer — \\GA-DC-01\HR (Windows 11 Client VM)
- Spiceworks Cloud Help Desk

## What I Learned
Practiced resolving shared folder access issues by checking and correcting security group membership in Active Directory. Discovered that group membership changes do not take effect until the user logs off and logs back on, as Windows issues a security token at login that contains group memberships and does not update until a new session begins. Also learned to verify that AD groups are created as the correct object type (Security Group) before assigning them to folder permissions, as incorrectly created objects will never appear in the permissions dialog regardless of spelling or search settings.
