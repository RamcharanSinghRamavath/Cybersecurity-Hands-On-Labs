# Lab 01: Domain Controller Deployment

Run Python steps from the root folder of the extracted ZIP (the folder that contains Scripts/ and Sample_Data/). Run PowerShell steps from an elevated PowerShell session on a domain controller or RSAT-equipped client, unless a step says otherwise.
Use only your own systems or virtual machines. Take a snapshot before labs that change domain state (01, 02, 03).

## Objectives

- Plan the virtual machines, networking and naming needed for an isolated single-domain lab forest.
- Install the AD DS role and promote a server to the first domain controller of a new forest.
- Verify that the new domain controller is healthy before building anything on top of it.

## Prerequisites

Chapters 1-2 (architecture); comfort with Windows Server and Hyper-V/VMware/VirtualBox.

## Required tools

Server Manager or PowerShell (Install-WindowsFeature, Install-ADDSForest), dcdiag, repadmin.

## Environment

An isolated Active Directory lab: at least one Windows Server domain controller and one domain-joined Windows 10/11 client, built and snapshotted before you start (Lab 01/02 walk through building one). PowerShell steps in this lab were NOT executed against a real domain controller by the author (none was available in the authoring environment); each script was syntax-checked with PowerShell 7 on Linux (0 errors) and follows Microsoft Learn documentation for the cmdlets used. Verify output format against your own lab before relying on it.

## Steps

### Step 1. Design the lab: one isolated internal (host-only) network, one Windows Server VM for the DC and one Windows 10/11 VM for the client. Choose a lab-only DNS name you will never reuse on a real network, for example corp.lab.

### Step 2. Set a static IP and a matching computer name on the server VM, then install the AD DS role.

```powershell
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

### Step 3. Promote the server to the first domain controller of a brand-new forest.

```powershell
Install-ADDSForest -DomainName 'corp.lab' -DomainNetbiosName 'CORP' -InstallDns -SafeModeAdministratorPassword (Read-Host -AsSecureString)
```

Expected output (Illustrative example (hand-written to teach the output format; your lab's names, SIDs, dates and GUIDs will differ).):
```text
Validating environment and parameters...
...
A domain controller could not be contacted for domain 'corp.lab'. Operation will proceed.
...
```

### Step 4. After the mandatory reboot, verify directory services health.

```powershell
dcdiag /v
repadmin /replsummary
```

Expected output (Illustrative example (hand-written to teach the output format; your lab's names, SIDs, dates and GUIDs will differ).):
```text
Starting test: Connectivity
   ......................... CORP-DC1 passed test Connectivity
Starting test: Advertising
   ......................... CORP-DC1 passed test Advertising
...
```

### Step 5. Point the client VM's DNS at the new DC and join it to the domain.

```powershell
Add-Computer -DomainName 'corp.lab' -Credential (Get-Credential) -Restart
```

## Interpreting the results

A forest is created exactly once per lab; every later lab reuses this DC. dcdiag's PASS/FAIL list is the health baseline you will come back to whenever something later in the module behaves unexpectedly. repadmin /replsummary should show 0 failures even on a single-DC forest - it is still worth checking because it is the command you will run on multi-DC forests.

## Review questions

1. Why install DNS together with the first domain controller instead of afterwards?
2. What does -SafeModeAdministratorPassword protect, and when is it used?
3. Which dcdiag test would most directly tell you that Kerberos is broken on this DC?

Write your answers in `worksheet.md`.

## Troubleshooting

- Install-ADDSForest fails with 'A domain controller could not be contacted': expected on the very first run in a brand-new forest - this is informational, not an error, in this exact message. Any other failure should be read in full before retrying.
- Client cannot join the domain: confirm the client's DNS server is set to the DC's IP, not a public resolver.
- Give the lab VMs at least 2 vCPU/4 GB RAM (DC) and 2 GB RAM (client); AD DS promotion is slow on undersized VMs.

## Rollback / completion

Shut down and revert both VMs to a pre-domain snapshot if you want to repeat this lab from scratch; otherwise leave the forest running - Labs 02-12 build on it.

**Done when:** dcdiag reports all tests passed on the new DC, and the client VM shows CORP\ as its domain in System Properties.
