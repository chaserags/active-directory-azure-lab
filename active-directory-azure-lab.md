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

<img width="1200" height="840" alt="Architecture diagram" src="https://github.com/user-attachments/assets/39864eb1-1c79-44ea-baa2-ef80c69484e4" />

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

<img width="1122" height="766" alt="AD DS and GPMC installed" src="https://github.com/user-attachments/assets/68f7684c-5667-4403-85e3-4e5172eb8008" />

## Step 2: Promote the server to a domain controller

Creates the `lab.local` forest and domain, installs DNS, and makes DC01 the domain's identity server. The server restarts automatically.

> ⚠️ Replace `YourDSRMPassword!` with your own password before running. Never screenshot or commit a real password.

```powershell
Import-Module ADDSDeployment
Install-ADDSForest -DomainName 'lab.local' -DomainNetBiosName 'LAB' -InstallDns:$true -SafeModeAdministratorPassword (ConvertTo-SecureString 'YourDSRMPassword!' -AsPlainText -Force) -Force:$true
```

<img width="1117" height="766" alt="Domain controller promotion" src="https://github.com/user-attachments/assets/a81e3e62-ed65-41d8-bbf3-cd5395584a85" />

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

<img width="1164" height="799" alt="OU structure" src="https://github.com/user-attachments/assets/b9ee9f8d-cffc-412c-8229-d6589350c82a" />

## Step 4: Create the security groups

Access is granted to groups, not individual people (role-based access control). Adding or removing someone from a group grants or removes all of that role's access.

```powershell
New-ADGroup -Name "IT_Admins" -GroupScope Global -GroupCategory Security -Path "OU=IT,DC=lab,DC=local"
New-ADGroup -Name "Finance_Users" -GroupScope Global -GroupCategory Security -Path "OU=Finance,DC=lab,DC=local"
New-ADGroup -Name "HR_Users" -GroupScope Global -GroupCategory Security -Path "OU=HR,DC=lab,DC=local"
New-ADGroup -Name "Sales_Users" -GroupScope Global -GroupCategory Security -Path "OU=Sales,DC=lab,DC=local"
```

<img width="1155" height="800" alt="Security groups" src="https://github.com/user-attachments/assets/94af20c3-7af7-41a7-ac5c-55fe18545501" />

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

<img width="1153" height="787" alt="User accounts and group membership" src="https://github.com/user-attachments/assets/a3e65807-437c-49a7-91cd-2dd4fb538ebe" />

## Step 6: Create the Group Policy Object (GPO)

In **Group Policy Management**, created **IT Security Policy** and linked it to the **IT** OU (right-click IT → *Create a GPO in this domain, and link it here* → right-click the GPO → *Edit*).

| Policy path | Setting | Value |
|---|---|---|
| Computer Config → Windows Settings → Security Settings → Account Policies → Password Policy | Minimum password length | 12 |
| Computer Config → Windows Settings → Security Settings → Account Policies → Password Policy | Password must meet complexity requirements | Enabled |
| Computer Config → Windows Settings → Security Settings → Local Policies → Security Options | Interactive logon: Machine inactivity limit | 900 seconds |
| Computer Config → Administrative Templates → System → Removable Storage Access | All Removable Storage classes: Deny all access | Enabled |

<img width="1203" height="765" alt="IT Security Policy settings" src="https://github.com/user-attachments/assets/35c74c86-a1f2-4aaa-80b8-ddd194290195" />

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

<img width="1101" height="732" alt="Workstation in the IT OU" src="https://github.com/user-attachments/assets/89c471cb-73d0-4dca-9978-1901adf26738" />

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

<img width="1524" height="766" alt="IT_Admins in Remote Desktop Users" src="https://github.com/user-attachments/assets/645f1e81-654e-48ad-9b10-94ecf0ebc0ce" />

## Step 9: Verify the GPO

1. Sign out, then RDP into the workstation as **`LAB\alice.chen`**.
2. Leave the session idle → it locks after 15 minutes.

<img width="1025" height="677" alt="Session locked by GPO" src="https://github.com/user-attachments/assets/a1ca25bc-ed20-45b2-a77c-9e4ef97714ab" />

**Troubleshooting:** if the session doesn't lock, the policy may not have reached the workstation yet. Run `gpupdate /force` on the workstation to reapply Group Policy right away, then test again. If it still doesn't lock, restart the workstation and retest.

---

## Troubleshooting

| Problem | Cause | Fix |
|---|---|---|
| A domain user couldn't RDP into the workstation | Windows only allows administrators to RDP by default | Added `LAB\IT_Admins` to the workstation's Remote Desktop Users group |

## What I Learned

- **Copying commands from documents can break them.** A command split across two lines made PowerShell ask for a password that was already in the script. Now I check commands in an editor before running them.
- **DNS is the foundation of AD.** Clients find the domain controller through DNS, so pointing the VNet at the DC's private IP is what made the join work.
- **Access goes to groups, not people.** Granting RDP to IT_Admins instead of alice means anyone added to the group gets access automatically.
