# Active Directory on Azure

Built a Windows Server 2025 Active Directory domain in Azure with department OUs, role-based security groups and Group Policy, then joined a client machine and verified that the policy is enforced.

## 🎬 Watch Me Build This Lab!

<!-- Replace with your Loom thumbnail and video link -->
[![Watch the video](LINK_TO_YOUR_THUMBNAIL_IMAGE)](LINK_TO_YOUR_LOOM_VIDEO)

---

## The Business Problem

Every organization has to control **who can access what**. Without a central system, IT sets up accounts machine by machine, people keep access they no longer need, employees who leave can still get in, and security settings vary from computer to computer.

*In a 500-person company, offboarding one employee by hand can mean touching dozens of systems. Miss one, and they still have access.*

**Active Directory fixes this:** one account per person, access granted through groups, security policies pushed from one place, and offboarding in one step.

**Why it matters:** identity is the front door. Leftover and stolen accounts are a top way attackers get in, and manual management doesn't scale. Cloud identity (Microsoft Entra ID) is built on the same ideas.

## Architecture

<img width="1200" height="840" alt="lab1-ad-architecture" src="https://github.com/user-attachments/assets/dee322d3-bbd7-4f18-808c-075eb0c9cc03" />


## Lab Environment

- **Platform:** Microsoft Azure
- **Domain controller (DC01):** Windows Server 2025 Datacenter, Standard_D2als_v7 (2 vCPU / 4 GB)
- **Client (WS01):** Windows VM in the same VNet as DC01
- **Networking:** the VNet's DNS server is set to DC01's **private IP**, so the client can find the domain
- **Domain:** `lab.local` (NetBIOS name `LAB`)

---

## Step 1: Install the AD software and Group Policy Management Console

Installs Active Directory Domain Services and the Group Policy Management Console on DC01. This adds the role. The domain is created in Step 2.

```powershell
Install-WindowsFeature -Name AD-Domain-Services, GPMC -IncludeManagementTools
```

Check:

```powershell
Get-WindowsFeature AD-Domain-Services, GPMC
```

<img width="1259" height="962" alt="01 - AD IAM - Step 1-eddfe752e49f4501ba50b1e153d9e9d8" src="https://github.com/user-attachments/assets/46bfd78e-3358-478e-96cf-20fa5f3cf014" />


## Step 2: Promote the server to a domain controller

Creates the `lab.local` forest and domain, installs DNS, and makes DC01 the domain's identity server. The server restarts automatically.

> ⚠️ Replace `YourDSRMPassword!` with your own password before running. Never screenshot or commit a real password.

```powershell
Import-Module ADDSDeployment
Install-ADDSForest -DomainName 'lab.local' -DomainNetBiosName 'LAB' -InstallDns:$true -SafeModeAdministratorPassword (ConvertTo-SecureString 'YourDSRMPassword!' -AsPlainText -Force) -Force:$true
```

<img width="1117" height="766" alt="Active Directory Installation Restart Prompt in Windows PowerShell ISE-de07244b80894af59f6441d39eca1d4c" src="https://github.com/user-attachments/assets/0594dec6-4a1d-4775-aa20-0e4c1ab75ec6" />


## Step 3: Build the organizational unit (OU) structure

OUs organize the directory by department. Group Policy can be linked to an OU so everything inside it gets the same rules.

```powershell
New-ADOrganizationalUnit -Name "IT" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Finance" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "HR" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Sales" -Path "DC=lab,DC=local"
New-ADOrganizationalUnit -Name "Workstations" -Path "DC=lab,DC=local"
```

Check:

```powershell
Get-ADOrganizationalUnit -Filter * | Select-Object Name, DistinguishedName
```

<img width="1164" height="799" alt="Windows PowerShell ISE and Active Directory Users and Computers Interface-9a2f122e31ed4bb681114a53cd79bc88" src="https://github.com/user-attachments/assets/7fd7d72e-4931-4fdb-bdb7-18fb422f3498" />


## Step 4: Create the security groups

Access is granted to groups, not individual people (role-based access control). Adding or removing someone from a group grants or removes all of that role's access.

```powershell
New-ADGroup -Name "IT_Admins" -GroupScope Global -GroupCategory Security -Path "OU=IT,DC=lab,DC=local"
New-ADGroup -Name "Finance_Users" -GroupScope Global -GroupCategory Security -Path "OU=Finance,DC=lab,DC=local"
New-ADGroup -Name "HR_Users" -GroupScope Global -GroupCategory Security -Path "OU=HR,DC=lab,DC=local"
New-ADGroup -Name "Sales_Users" -GroupScope Global -GroupCategory Security -Path "OU=Sales,DC=lab,DC=local"
```

<img width="1155" height="800" alt="Active Directory Group Management with PowerShell ISE and Management Console-e93fbbca6f2c4888844d6e432a8f8016" src="https://github.com/user-attachments/assets/c4ed4f52-b1bd-4f3a-9152-b8e4ffd2c8f4" />


## Step 5: Create the user accounts

Creates one account per employee (`firstname.lastname`), places each in their department's OU, and adds them to their department's group.

> ⚠️ Replace `Welcome@2026!` with your own password before running. **Run this entire block together, not line by line.** The `$password` line must run first.

```powershell
$password = ConvertTo-SecureString "Welcome@2026!" -AsPlainText -Force
New-ADUser -Name "alice.chen" -GivenName "Alice" -Surname "Chen" `
-SamAccountName "alice.chen" -UserPrincipalName "alice.chen@lab.local" `
-Path "OU=IT,DC=lab,DC=local" -AccountPassword $password -Enabled $true
New-ADUser -Name "bob.patel" -GivenName "Bob" -Surname "Patel" `
-SamAccountName "bob.patel" -UserPrincipalName "bob.patel@lab.local" `
-Path "OU=Finance,DC=lab,DC=local" -AccountPassword $password -Enabled $true
New-ADUser -Name "carol.jones" -GivenName "Carol" -Surname "Jones" `
-SamAccountName "carol.jones" -UserPrincipalName "carol.jones@lab.local" `
-Path "OU=HR,DC=lab,DC=local" -AccountPassword $password -Enabled $true
New-ADUser -Name "david.smith" -GivenName "David" -Surname "Smith" `
-SamAccountName "david.smith" -UserPrincipalName "david.smith@lab.local" `
-Path "OU=Sales,DC=lab,DC=local" -AccountPassword $password -Enabled $true
Add-ADGroupMember -Identity "IT_Admins" -Members "alice.chen"
Add-ADGroupMember -Identity "Finance_Users" -Members "bob.patel"
Add-ADGroupMember -Identity "HR_Users" -Members "carol.jones"
Add-ADGroupMember -Identity "Sales_Users" -Members "david.smith"
```

> The backtick (`` ` ``) at the end of a line means "this command continues on the next line." It must be the last character on the line.

<img width="1153" height="787" alt="Windows PowerShell ISE and Active Directory Management Interface-4ae4a140c84e474e96fbea64972b7d8b" src="https://github.com/user-attachments/assets/7c512344-daec-42b9-be1c-bc959772f984" />


## Step 6: Create the Group Policy Object (GPO)

In **Group Policy Management**, created **IT Security Policy** and linked it to the **IT** OU (right-click IT → *Create a GPO in this domain, and link it here* → right-click the GPO → *Edit*).

| Policy path | Setting | Value |
|---|---|---|
| Computer Config → Windows Settings → Security Settings → Account Policies → Password Policy | Minimum password length | 12 |
| Computer Config → Windows Settings → Security Settings → Account Policies → Password Policy | Password must meet complexity requirements | Enabled |
| Computer Config → Windows Settings → Security Settings → Local Policies → Security Options | Interactive logon: Machine inactivity limit | 900 seconds |
| Computer Config → Administrative Templates → System → Removable Storage Access | All Removable Storage classes: Deny all access | Enabled |

<img width="1203" height="765" alt="Windows Group Policy Management Editor Password Settings-51cd968664744983ad0bf9dd8595d900" src="https://github.com/user-attachments/assets/1e08a3c3-31a5-4e5a-9929-85d4654b603d" />


## Step 7: Join the workstation to the domain

Joins the workstation to `lab.local` and places it directly in the **IT** OU so the IT Security Policy applies.

> Run on the **workstation**. Replace `adminn` with your domain admin username, and enter its password when prompted.

```powershell
Add-Computer -DomainName "lab.local" -OUPath "OU=IT,DC=lab,DC=local" -Credential "LAB\adminn" -Restart
```

The workstation restarts to finish the join. Check on **DC01** that it landed in the IT OU:

```powershell
Get-ADComputer -Filter * -SearchBase "OU=IT,DC=lab,DC=local" | Select-Object Name, DistinguishedName
```

<img width="1101" height="732" alt="Windows PowerShell ISE console with command output-fea4a77a51974a93bee840530de7d63e" src="https://github.com/user-attachments/assets/af65f5ad-f94c-4dee-923f-3ed3dff80238" />


## Step 8: Allow IT_Admins to RDP into the workstation

On Azure, RDP is the only way to log in, and Windows only allows admins to RDP by default. Granting access to the **group** (not one user) means anyone added to IT_Admins can log in.

> Run on the **workstation**.

```powershell
Add-LocalGroupMember -Group "Remote Desktop Users" -Member "LAB\IT_Admins"
```

Check:

```powershell
Get-LocalGroupMember -Group "Remote Desktop Users"
```

<img width="1524" height="766" alt="Windows PowerShell ISE Console Window-3fac782078164d67a5a100f7efdbaee0" src="https://github.com/user-attachments/assets/3a3f4233-2a05-4d76-9ab5-7fbb0fffad27" />


## Step 9: Verify the GPO

1. Sign out, then RDP into the workstation as **`LAB\alice.chen`**.
2. Leave the session idle → it locks after 15 minutes.

<img width="1025" height="677" alt="Computer Login Screen-c606ea7c86df49a5b9f2452b310a87ad" src="https://github.com/user-attachments/assets/d2431186-0add-4bac-bf82-4f849e90b8ac" />


**Troubleshooting:** if the session doesn't lock, the policy may not have reached the workstation yet. Run `gpupdate /force` on the workstation to reapply Group Policy right away, then test again. If it still doesn't lock, restart the workstation and retest.

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| Workstation couldn't join the domain: "domain controller could not be contacted" | The VNet's DNS pointed at the DC's **public** IP, but machines inside Azure reach each other over **private** IPs | Set the VNet's DNS server to the DC's private IP and restarted the workstation |
| A domain user couldn't RDP into the workstation | Windows only allows administrators to RDP by default | Added `LAB\IT_Admins` to the workstation's Remote Desktop Users group |

## What I Learned

- **Copying commands from documents can break them.** A command split across two lines made PowerShell ask for a password that was already in the script. Now I check commands in an editor before running them.
- **DNS is the foundation of AD.** Clients find the domain controller through DNS, so pointing the VNet at the DC's private IP is what made the join work.
- **Access goes to groups, not people.** Granting RDP to IT_Admins instead of alice means anyone added to the group gets access automatically.
