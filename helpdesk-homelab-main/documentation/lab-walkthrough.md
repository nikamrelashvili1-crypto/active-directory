# Help Desk Ticketing Homelab — Setup Guide

## Overview

This project picks up where the Active Directory Homelab left off. Now that the AD environment is set up, we're adding the help desk side of things — creating tickets, troubleshooting real issues, resolving them, and documenting the work. That's the actual day-to-day job of a help desk tech.

The ticketing system we're using is Spiceworks, which runs in your browser on your host machine. The fixes themselves happen inside the VMs using Active Directory — just like in a real job.

**Here's how the workflow goes:** You open two browser tabs on your host machine. In one tab you act as the end user reporting a problem through the Spiceworks user portal. In the other tab you're the technician receiving and working the ticket. When you need to actually fix something — unlock an account, reset a password, fix a shared folder — you switch into the Windows Server VM and do it in Active Directory. Then you come back to Spiceworks and close out the ticket. It sounds like a lot of switching around, but that's exactly how it works in real help desk environments.

---

## What We'll Practice

- Opening, updating, and closing tickets in a real help desk system
- Unlocking accounts and resetting passwords in Active Directory
- Fixing shared folder access by managing group membership
- Basic DNS and network troubleshooting
- Verifying domain communication between your VMs
- Writing up your work in Markdown ticket documentation
- Getting comfortable with the kind of IT support tasks you'll see on day one of a help desk job

---

## How the Lab Is Set Up

### The Two Sides of This Lab

| Side | What's Running | What It's For |
|------|---------------|---------------|
| **Host Machine** | Spiceworks in the browser (2 tabs) | Submitting and managing tickets |
| **VMs in VirtualBox** | Windows Server (AD + DNS) + Windows 11 Client | Doing the actual fixes in Active Directory |

Everything stays separate on purpose. Your ticketing system never touches the systems you're supporting — that's exactly how it works at real companies too.

---

## Lab Tools at a Glance

| Tool | Where It Runs | What You Use It For |
|------|--------------|-------------------|
| Windows Server VM | VirtualBox | Domain Controller — Active Directory and DNS live here |
| Windows 11 Client VM | VirtualBox | The "employee's computer" joined to the domain |
| Spiceworks (Technician View) | Browser Tab 1 on host | Where you manage and resolve tickets |
| Spiceworks (User Portal) | Browser Tab 2 on host | Where you submit tickets as a pretend end user |

---

## Step 0 — Before You Start

⏱ *About 15–30 minutes*

### What This Step Is About

Before touching Spiceworks, make sure your Active Directory environment is still in good shape. This lab builds directly on top of it, so if AD isn't working right, nothing else will either.

### Your VMs Need to Have

- VirtualBox installed and running on your host machine
- Windows Server VM set up as a Domain Controller
- Active Directory Domain Services installed and working
- DNS pointing to the Domain Controller
- At least one Windows 11 VM that's joined to the domain
- A few test users and groups already created in AD
- Domain login working — you should be able to log in as a domain user on the Windows 11 VM

### Your Host Machine Needs

- A free Spiceworks Cloud Help Desk account (sign up at spiceworks.com)
- Chrome or Edge browser — either works fine

### Why This Lab Matters

This lab is built around the stuff entry-level help desk techs deal with constantly — locked accounts, forgotten passwords, folder access problems, and basic network issues. By the time we're done, you'll have actually worked through those scenarios from start to finish, including documenting everything.

### Screenshots

![Windows Start Menu](../screenshots/spiceworks-setup/01-windows-start-menu.png)
*Windows Start menu — lab environment is up and running*

![System About — Homelab Domain](../screenshots/spiceworks-setup/02-system-about-homelab-domain.png)
*System > About showing the machine is joined to homelab.local*

![Server Manager Dashboard](../screenshots/spiceworks-setup/03-server-manager-dashboard.png)
*Server Manager showing AD DS and DNS roles are installed*

---

## Step 1 — Make Sure Your Lab Still Works

⏱ *About 15–20 minutes*

### What This Step Is About

Before you start creating tickets and simulating issues, double-check that everything from your Active Directory lab is still working. Both VMs need to be running and talking to each other. It only takes a few minutes and saves a lot of headaches later.

### Quick Checks to Run

- Windows Server VM is running in VirtualBox
- Windows 11 Client VM is running in VirtualBox
- The Windows 11 machine is still joined to the domain
- You can log in with a domain user account on the Windows 11 VM
- No weird errors on startup or login

### Screenshots

![AD OU Structure](../screenshots/spiceworks-setup/21-dual-vm-running.png)

*Both VMs running at the same time in VirtualBox*

---

## Step 2 — Check Your Users and Groups in Active Directory

⏱ *About 15–20 minutes*

### What This Step Is About

Take a look at the users and security groups you'll be working with throughout this lab. These are the accounts you'll be locking out, resetting passwords for, and managing folder access on. If any of them are missing, now is the time to add them.

### Users You'll Need

- Josh Smith
- Sarah Davis
- Michael Brown

### Security Groups You'll Need

- HR Shared Folder Access
- IT Support
- Sales Team

### Screenshots

![AD Employees OU Users](../screenshots/spiceworks-setup/05-ad-employees-ou-users.png)

*Active Directory Users and Computers — Employees OU showing your test users*

![AD OU Structure](../screenshots/spiceworks-setup/04-ad-ou-structure.png)

*OU structure showing your security groups*

---

## Step 3 — Confirm the Network Is Working

⏱ *About 15–20 minutes*

### What This Step Is About

Before we start breaking things on purpose (which is kind of the whole point), make sure the Windows 11 client can actually talk to the Domain Controller. Run a couple of quick commands inside the VM to confirm everything looks good.

### What You're Checking For

- The Windows 11 VM has an IP address
- DNS is pointing to the Domain Controller
- The client can reach the Domain Controller over the network
- Domain credentials work for logging in

### Open Command Prompt inside your Windows 11 VM and Do The Following:

**Check your IP address and DNS:**

**Ping the Domain Controller to confirm connectivity:**

> **Heads up:** Run these commands inside the Windows 11 VM, not on your host machine. The VMs are on their own internal VirtualBox network — that's what keeps them isolated from everything else.

### Screenshots

![Client ipconfig](../screenshots/IT-002/03-sarahdavis-ipconfig.png)
*`ipconfig` output inside the Windows 11 VM — look for an IP address and the DC's IP as the DNS server*

![Client Ping DC](../screenshots/IT-002/05-sarahdavis-ping-dc-success.png)
*Ping to the Domain Controller from inside the VM — all four packets should come back*

---

## Step 4 — Set Up Spiceworks

⏱ *About 20–30 minutes*

### Why Spiceworks?

Spiceworks is used in real small businesses, schools, and MSPs. It's free, it runs in your browser, and it looks and feels like what you'd actually use on day one of a help desk job. That's why it's in this lab.

### Getting Started

1. Go to spiceworks.com and create a free account
2. When it asks what product you want, choose **Spiceworks Cloud Help Desk** — no installation needed
3. Once you're logged in, click the ticket icon in the left sidebar to get to the Help Desk
4. Spend a few minutes clicking around — find the technician view (where you manage tickets) and the user portal link (where end users submit tickets). You'll be using both.
5. Go to Settings (gear icon on the left) to check out your help desk name, categories, and priorities — you'll review those properly in Step 5

> **One thing to know:** Spiceworks doesn't have a separate "project" or "admin user" setup like Jira does. Since you created the account, you're automatically the admin and the only technician. You can update your help desk name and other basics under Settings > General Settings.

### Screenshots

![Spiceworks Dashboard](../screenshots/spiceworks-setup/10-spiceworks-dashboard.png)
*Spiceworks dashboard — this is the main overview page you'll see when you log in*

![Spiceworks Open Tickets](../screenshots/spiceworks-setup/11-spiceworks-open-tickets.png)
*The ticket queue — this is where you'll work your tickets as the technician*

![Spiceworks User Portal Settings](../screenshots/spiceworks-setup/12-spiceworks-user-portal-settings.png)
*Settings page — this is where you configure your help desk name, portal, and other options*

---

## Step 5 — Review Ticket Categories and Workflow

⏱ *About 5–10 minutes*

### What This Step Is About

Unlike some other ticketing systems, Spiceworks comes with everything already set up out of the box — categories, priorities, and a ticket workflow. You don't need to configure anything here. Just take a few minutes to look through what's already there so you know what you're working with before you start creating tickets.

### Categories That Come Pre-Loaded

Go to Settings > Ticket Categories to see them. These work great for this lab:

- Access Request
- Service Request
- Incident
- Hardware
- Software
- Network
- Maintenance
- Other

### Priorities (Already Built In)

These show up automatically when creating or editing a ticket — no setup needed:

- Low
- Medium
- High

### Ticket Workflow (Already Built In)

Spiceworks uses a simple status flow. No setup required:

### Screenshots

![Spiceworks Ticket Categories](../screenshots/spiceworks-setup/13-spiceworks-ticket-categories.png)
*Settings > Ticket Categories — the default list that comes with Spiceworks*

---

## Step 7 — Work Through the Support Scenarios

⏱ *About 60–90 minutes*

### What This Step Is About

This is the main part of the lab. We will work through several real IT support scenarios from start to finish — submit the ticket as a user, pick it up as the technician, fix it in Active Directory, and close it out in Spiceworks. Each scenario will teach us something different.

### The Flow for Each Ticket If You Would Like To Try At Home:

1. Go to the Spiceworks user portal (Tab 2) and submit the ticket as the end user
2. Switch to the technician view (Tab 1) and open the ticket — set the status to Open
3. Switch into the Windows Server VM and make the fix in Active Directory
4. If you need to verify the fix worked, switch to the Windows 11 Client VM and test it
5. Go back to Spiceworks and mark the ticket Closed
6. Reset anything you changed before moving to the next scenario

### **All Tickets Worked Step-By-Step In The Tickets Folder**

### Screenshots

![Spiceworks Help Desk Portal](../screenshots/spiceworks-setup/16-spiceworks-help-desk-portal.png)
*The Spiceworks user portal — this is where you submit tickets as the "end user"*

![Ticket Submitted](../screenshots/spiceworks-setup/17-spiceworks-ticket-submitted-success.png)
*Confirmation page after a ticket is submitted successfully*

![5 Open Tickets](../screenshots/spiceworks-setup/18-spiceworks-5-open-tickets.png)
*The technician ticket queue showing all open tickets ready to be worked*

![GPO Default Domain Policy](../screenshots/spiceworks-setup/19-gpo-default-domain-policy.png)

*Group Policy Management — Default Domain Policy*

![gpupdate Force Success](../screenshots/spiceworks-setup/21-gpupdate-force-success.png)

*`gpupdate /force` confirming the Group Policy update was applied*

---

## What I Learned

By finishing this lab i've gotten hands-on with:

- Unlocking accounts and resetting passwords in Active Directory
- Troubleshooting shared folder access with group membership
- Basic DNS and network troubleshooting
- Forcing Group Policy updates with `gpupdate`
- Documenting your work clearly in Markdown
- Working a ticket from submission all the way through to resolution

---

## Final Thoughts

This lab was a good reminder that IT support isn't just about knowing the commands — it's about the process. Receiving a ticket, figuring out what's actually wrong, making the fix, and documenting it clearly. That loop is what help desk work really looks like.
A few things that stood out while building this:
Working across two environments (Spiceworks on the host and Active Directory in the VMs) felt awkward at first, but it clicked pretty quickly. That separation is intentional — and it's how real environments work. The ticketing system never touches the systems being supported.
The account lockout and password reset scenarios were the most straightforward. The Group Policy and shared folder scenarios took a bit more back-and-forth to verify, which honestly made them more useful to practice.
If I were to do this again, I'd set up a few more user accounts from the start so I had more variety in the ticket scenarios. I'd also take more in-progress screenshots during the actual fixes — not just the before and after.
The biggest takeaway for me was getting comfortable switching contexts quickly — user portal to technician view to Active Directory and back — without losing track of where I was in the ticket. That context-switching is something you just have to practice.
