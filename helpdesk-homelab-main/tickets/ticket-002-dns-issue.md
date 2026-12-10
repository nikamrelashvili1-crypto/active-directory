# Ticket 002 — DNS Issue / Cannot Connect to Network Resources

## Issue
End user Sarah Davis reported that she cannot connect to the internet or access any network drives from her workstation.

## Symptoms
- User cannot browse the internet
- User cannot access network drives
- No connectivity to shared resources on the domain

## Environment
- AD Environment: Windows Server VM / Windows 11 Client VM (VirtualBox)
- Ticketing: Spiceworks Cloud Help Desk (host OS)
- Tools: Windows PowerShell, Command Prompt

## Troubleshooting Steps
1. Received ticket from Sarah Davis via the Spiceworks user portal

![Ticket submitted via user portal](../screenshots/IT-002/01-ticket-network-issue-sarahdavis.png)

2. Set ticket status to Open in Spiceworks

3. Opened Command Prompt on the Windows 11 Client VM and ran ipconfig /all to check DNS settings

![ipconfig /all output showing DNS settings](../screenshots/IT-002/03-sarahdavis-ipconfig.png)

4. Identified that the DNS server was not pointing to the Domain Controller
5. Corrected the DNS server address in the network adapter settings to point to the Domain Controller IP
![Successful ping to Domain Controller](../screenshots/IT-002/04-sarahdavis-ipconfig-all.png)
7. Ran ping to the Domain Controller to confirm connectivity was restored

![Successful ping to Domain Controller](../screenshots/IT-002/05-sarahdavis-ping-dc-success.png)

7. Verified network drives were accessible after the DNS fix

## Root Cause
The DNS server address on the Windows 11 Client VM network adapter was incorrectly configured and was not pointing to the Domain Controller. Without the correct DNS server, the client could not resolve domain names, which prevented both internet access and access to network resources.

## Resolution
Updated the DNS server address in the Windows 11 Client VM network adapter settings to point to the Domain Controller IP address. Verified connectivity by running ipconfig /all to confirm the correct DNS server and pinging the Domain Controller successfully.
Returned to Spiceworks and updated the ticket status to Closed.

![Ticket marked Resolved in Spiceworks](../screenshots/IT-002/06-ticket-network-closed.png)

## Verification
After correcting the DNS settings, Sarah Davis was able to access network drives and connect to the internet successfully.

## Tools Used
- Command Prompt (Windows 11 Client VM)
- Network Adapter Settings (Windows 11 Client VM)
- Spiceworks Cloud Help Desk

## What I Learned
Practiced diagnosing and resolving DNS misconfigurations on a domain-joined workstation. Learned how incorrect DNS settings prevent a client from resolving domain names, which affects both internet connectivity and access to network resources. Reinforced the importance of verifying DNS configuration as a first step when troubleshooting connectivity issues.
