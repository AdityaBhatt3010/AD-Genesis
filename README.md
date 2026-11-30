# AD Genesis
### Automated Active Directory Provisioning & Workstation Administration

> Generate identities. Provision the domain. Assign privileges. Manage endpoints.

AD Genesis is a PowerShell-based Active Directory automation project designed to generate domain users and security groups, provision them within an existing Active Directory environment, assign group memberships, and manage local Administrator access across multiple domain-joined Windows workstations. It also supports configuring designated Kerberoastable service accounts through Service Principal Name (SPN) registration and removal.

Built around a JSON-driven workflow, AD Genesis uses a central Management Client (MC) to orchestrate operations across a Domain Controller (DC) and multiple Workstations (WS).

![](AD/6/Cover.png) <br/>

---

## Overview

AD Genesis automates two major stages of Active Directory lab management:

### 1. Configuration Generation — `randomDomain.ps1`

Generates randomized:

- Active Directory users.
- Security group names.
- User passwords.
- Group membership assignments.
- Local administrator assignments across multiple workstations.

The generated configuration is exported as a JSON file, separating data generation from actual AD provisioning.

**Note:** `randomDomain.ps1` does not generate or configure Kerberoastable service accounts. These accounts are manually defined in the JSON configuration.

### 2. Active Directory Provisioning — `genAD.ps1`

Consumes the generated JSON and performs the provisioning operations:

- Creates Active Directory security groups.
- Creates enabled domain user accounts.
- Assigns users to their designated AD groups.
- Adds selected domain users to local Administrators groups on specified workstations.
- Registers Service Principal Names (SPNs) for designated Kerberoastable service accounts.
- Supports removal of generated users, groups, SPNs, and workstation memberships through Undo mode.

All provisioning operations are initiated from the Management Client.

---

## Features

### `randomDomain.ps1` — Domain Configuration Generator

| Feature | Description |
|---|---|
| Random User Generation | Generates unique combinations of first and last names from supplied datasets. |
| Random Group Generation | Selects unique AD group names from the provided group dataset. |
| Password Assignment | Assigns a password to every generated user. |
| Group Assignment | Assigns each generated user to one randomly selected group. |
| Local Admin Selection | Randomly selects a configurable number of users for local administrator privileges. |
| Multi-Workstation Support | Assigns selected users to multiple workstation hostnames. |
| JSON Export | Exports the generated domain configuration to JSON. |
| Input Validation | Validates counts, data availability, and workstation requirements. |
| Output Directory Creation | Automatically creates the output directory when required. |

### `genAD.ps1` — Active Directory Provisioning Engine

| Feature | Description |
|---|---|
| Domain Discovery | Retrieves domain information from Active Directory. |
| DC Selection | Supports specifying a Domain Controller. |
| AD Group Creation | Creates Global Security groups. |
| AD User Creation | Creates enabled domain user accounts. |
| Username Generation | Generates usernames using the first character of the first name followed by the last name for regular users. |
| Kerberoastable Username Handling | Uses the complete configured account name as the username for designated Kerberoastable service accounts. |
| Group Membership | Adds users to their configured AD groups. |
| Local Administrator Assignment | Adds domain users to the local Administrators group on specified workstations. |
| Remote Execution | Uses PowerShell Remoting to perform workstation operations directly from MC. |
| Credential Support | Accepts optional workstation credentials. |
| Kerberoastable Service Accounts | Supports configuring designated service accounts through optional JSON-based configuration. |
| SPN Registration | Registers the configured Service Principal Name against the corresponding service account. |
| SPN Removal | Removes the configured SPN during service-account deprovisioning. |
| Undo Mode | Removes generated users, groups, SPNs, and configured local administrator memberships. |
| Managed Object Identification | Uses a description marker to identify objects created by the script. |

---

## Kerberoasting Support

AD Genesis introduces support for configuring Kerberoastable service accounts through JSON-driven SPN management.

Kerberoasting is an Active Directory attack technique that involves requesting Kerberos service tickets (TGS) for accounts associated with Service Principal Names (SPNs). These tickets can subsequently be extracted and subjected to offline password-cracking attempts.

AD Genesis allows designated users to be configured as Kerberoastable service accounts by specifying an optional `kerberoastable` property in the JSON configuration.

Unlike regular domain users, these service accounts use their complete configured name as their username rather than the standard first-initial + surname convention.

### 1. JSON Configuration

The following example configures an FTP service account:

```json
{
    "domain": "Adi.com",
    "users": [
        {
            "name": "ftp svc",
            "password": "qwerty",
            "kerberoastable": {
                "spn": "ftp"
            }
        }
    ]
}
```

The `kerberoastable` property is optional and contains the SPN service class to be registered for the designated account.

![](AD/6/15.png)

### 2. Username Generation

AD Genesis uses two different username-generation approaches depending on the user configuration.

**Regular domain users**

For normal users, the username is generated using the first character of the first name followed by the complete last name.

Example:

| Full Name | Generated Username |
|---|---|
| Benjamin Wright | `bwright` |
| Aditya Young | `ayoung` |
| Olivia King | `oking` |

**Kerberoastable service accounts**

For users containing the `kerberoastable` property, the username is set to the complete configured name.

Example:

| Configured Name | Username |
|---|---|
| ftp svc | `ftp svc` |
| http svc | `http svc` |

This distinction is intentional. Dedicated service accounts do not follow the regular domain-user naming convention.

### 3. SPN Registration

During user provisioning, AD Genesis checks whether the user configuration contains the `kerberoastable` property.

If present:

1. The complete configured name is used as the username.
2. The specified SPN service class is retrieved from the JSON configuration.
3. The SPN is registered against the corresponding AD user account.

The SPN follows this format:

```text
<SPN>/<username>.<DNSDomain>
```

For the FTP service account:

```text
ftp/ftp svc.Adi.com
```

The registration is performed using Windows `setspn` functionality.

Example:

```powershell
setspn -S "ftp/ftp svc.Adi.com" "Adi\ftp svc"
```

The `-S` parameter checks for duplicate SPNs before registration.

**Actual provisioning output:**

```text
Created AD user: ftp svc

Registering ServicePrincipalNames for CN=ftp svc,CN=Users,DC=Adi,DC=com
    ftp/ftp svc.Adi.com

Updated object
```

### 4. SPN Verification

Verify the registered SPNs on the Domain Controller:

```powershell
setspn -L "ftp svc"
```

Alternatively, query Active Directory:

```powershell
Get-ADUser -Identity "ftp svc" -Properties ServicePrincipalName |
Select-Object -ExpandProperty ServicePrincipalName
```

Expected output:

```text
ftp/ftp svc.Adi.com
```

### 5. Kerberoasting Demonstration

Once the SPN is registered, the configured service account can be used in an isolated lab to demonstrate Kerberoasting.

For example, using Impacket:

```bash
GetUserSPNs.py Adi.com/username -dc-ip DC_IP -request
```

The resulting Kerberos service ticket can be saved and subjected to offline password-cracking demonstrations in the authorized lab environment.

**Note:** SPN registration makes an account associated with a Kerberos service principal. Kerberoastability does not automatically imply that the account's password can be recovered.

### 6. SPN Removal

During Undo operations, AD Genesis checks whether the user was configured as Kerberoastable.

If present, the associated SPN is removed before the corresponding AD user account is deleted.

Example:

```powershell
setspn -D "ftp/ftp svc.Adi.com" "Adi\ftp svc"
```

This ensures that service-account SPN configuration is also handled during deprovisioning.

**Important:** Kerberoastable service accounts are manually configured in `AD_Schema.json`. `randomDomain.ps1` does not generate, modify, or manage the Kerberoasting configuration.

---

## Architecture

The Management Client acts as the central orchestration point.

```text
                  MANAGEMENT CLIENT (MC)
              ┌──────────────────────────────┐
              │                              │
              │       randomDomain.ps1       │
              │           genAD.ps1          │
              │                              │
              │         domain.json          │
              │                              │
              └──────────────┬───────────────┘
                             │
                ┌────────────┴────────────┐
                │                        │
          AD PowerShell             PowerShell
             / RSAT                  Remoting
                │                        │
                ▼                        ▼
       ┌─────────────────┐       ┌─────────────────────┐
       │ DOMAIN          │       │    WORKSTATIONS     │
       │ CONTROLLER      │       │                     │
       │                 │       │  ┌─────┐ ┌─────┐    │
       │ AD Users        │       │  │ WS1 │ │ WS2 │    │
       │ AD Groups       │       │  └─────┘ └─────┘    │
       │ Memberships     │       │        ┌─────┐      │
       │ SPNs            │       │        │ WS3 │      │
       │                 │       │        └─────┘      │
       └─────────────────┘       └─────────────────────┘
```

### Machine Responsibilities

| Machine | Role | Responsibilities |
|---|---|---|
| MC | Management Client | Runs both scripts, stores JSON, initiates AD and workstation operations. |
| DC | Domain Controller | Hosts Active Directory, users, groups, and directory services. |
| WS1 | Workstation 1 | Domain-joined endpoint. |
| WS2 | Workstation 2 | Domain-joined endpoint. |
| WS3 | Workstation 3 | Domain-joined endpoint. |

### Communication Flow

AD Genesis uses two independent communication paths:

**MC → DC**

- Active Directory PowerShell module.
- RSAT.
- AD user and group operations.
- Domain discovery and validation.
- SPN registration and removal.

**MC → WS**

- PowerShell Remoting.
- Local Administrators group management.
- Remote execution on individual workstations.

The workstation operations are initiated directly from MC rather than being relayed through DC. This avoids relying on the MC → DC → WS second-hop credential delegation path.

---

## Project Structure

```text
AD-Genesis/
│
├── README.md
├── .gitignore
├── LICENSE
│
├── randomDomain.ps1
├── genAD.ps1
│
└── data/
    ├── group_names.txt
    ├── first_names.txt
    ├── last_names.txt
    └── passwords.txt
```

---

## Requirements

### Infrastructure

- Windows Server 2022 Domain Controller.
- Windows 11 Management Client.
- One or more Windows 11 workstations.
- VMware Workstation or another virtualization platform.
- Existing Active Directory domain: `Adi.com`.
- NetBIOS domain name: `Adi`.

### Management Client

- Windows PowerShell.
- Active Directory PowerShell module (RSAT).
- Network connectivity to the Domain Controller.
- Network connectivity to all target workstations.
- An account authorized to create and remove AD users and groups.
- An account authorized to manage local Administrators membership on target workstations.

### Domain Controller

- AD DS configured and operational.
- DNS functioning.
- Domain reachable from MC and all workstations.

### Workstations

- Joined to `Adi.com`.
- Unique Windows computer names.
- DNS configured to use the Domain Controller.
- PowerShell Remoting enabled.
- WinRM traffic permitted by firewall rules.
- Credentials with sufficient local administrative privileges.

---

## Lab Setup

The following setup assumes that Windows Server 2022 is already configured as the Domain Controller.

### 1. Domain Controller Configuration

The lab uses the following domain configuration:

| Setting | Value |
|---|---|
| DNS Domain | `Adi.com` |
| NetBIOS Domain | `Adi` |
| Example DC hostname | `DC1` |

Ensure that AD DS and DNS are operational before proceeding.

### 2. Management Client Configuration

Install the Active Directory RSAT tools on Windows 11.

Run PowerShell as Administrator:

```powershell
Get-WindowsCapability -Online | Where-Object Name -like 'RSAT*'
```

Install the Active Directory tools:

```powershell
Add-WindowsCapability -Online -Name Rsat.ActiveDirectory.DS-LDS.Tools~~~~0.0.1.0
```

Verify the installation:

```powershell
Import-Module ActiveDirectory
Get-Command Get-ADDomain
```

### 3. Workstation Preparation

Create separate Windows 11 VMs for WS1, WS2, and WS3.

#### VMware Cloning Recommendation

1. Prepare a clean Windows 11 base VM.
2. Keep the base VM outside the domain.
3. Generalize the base image using Sysprep.
4. Shut down the base VM.
5. Clone it into separate workstation VMs.
6. Boot each clone.
7. Assign unique Windows hostnames.
8. Configure DNS to point to the Domain Controller.
9. Join each workstation to `Adi.com`.

Use a generalized, non-domain-joined base image to avoid cloning duplicate machine identities or domain membership state.

Rename each workstation from an elevated PowerShell session:

```powershell
Rename-Computer -NewName WS1 -Restart
```

![](AD/6/1.png)

Repeat on the other workstations using `WS2` and `WS3`.

### 4. DNS Configuration and Domain Join

Ensure each workstation uses the Domain Controller as its DNS server.

Verify DNS resolution:

```powershell
Resolve-DnsName DC1.Adi.com
```

```powershell
Get-DnsClientServerAddress
```

Now, set the Interface Index of Ethernet0 to the Server Address of DC's IP.

```powershell
Set-DnsClientServerAddress -InterfaceIndex 13 -ServerAddresses IP
```

Join the domain:

```powershell
Add-Computer -DomainName "Adi.com" -Credential (Get-Credential) -Restart
```

![](AD/6/2.png)

Verify domain membership:

```powershell
Get-CimInstance Win32_ComputerSystem | Select-Object Name, Domain, PartOfDomain
```

On the DC, verify that the workstations are registered:

```powershell
Get-ADComputer -Filter * | Select-Object Name, DNSHostName
```

![](AD/6/3.png)

### 5. Enable PowerShell Remoting

Run the following command in an elevated PowerShell session on each workstation:

```powershell
Enable-PSRemoting -Force
```

![](AD/6/4.png)

For any troubleshooting,

![](AD/6/6.png)

## Troubleshooting MC-to-Workstation Connectivity

### i. Configure DNS on Management Client (MC)

Initially, MC could not resolve the domain-joined machines using their FQDNs.

Configured the preferred DNS server to point to DC1:

```powershell
Set-DnsClientServerAddress -InterfaceAlias "Ethernet0" -ServerAddresses 192.168.136.131
```

Verified DNS resolution:

```powershell
Resolve-DnsName DC1.Adi.com
Resolve-DnsName WS1.Adi.com
Resolve-DnsName WS2.Adi.com
```

### ii. Enable ICMP Echo Requests

Ping requests from MC to WS1 and WS2 were timing out due to Windows Firewall rules.

Executed locally on both workstations using elevated PowerShell:

```powershell
Enable-NetFirewallRule -Name FPS-ICMP4-ERQ-In
```

Verified the firewall rule:

```powershell
Get-NetFirewallRule -Name FPS-ICMP4-ERQ-In |
Select-Object DisplayName, Enabled, Profile
```

### iii. Verify WinRM Connectivity

Checked whether MC could reach the WinRM HTTP listener on WS1:

```powershell
Test-NetConnection WS1.Adi.com -Port 5985
```

**Result:** `TcpTestSucceeded : True`

### iv. Verify ICMP Connectivity

Retested connectivity from MC:

```powershell
Test-Connection WS1.Adi.com -Count 1
```

**Result:** Successful ICMP response from WS1 (`192.168.136.132`).

### v. Final Connectivity Verification

The following checks were successfully established:

| Test | Result |
|---|---|
| MC → DC1 DNS resolution | Successful |
| MC → WS1 DNS resolution | Successful |
| MC → WS2 DNS resolution | Successful |
| MC → WS1 ICMP | Successful |
| MC → WS1 TCP 5985 (WinRM) | Successful |

**Next Step:** Verify actual remote PowerShell execution using `Invoke-Command` with Kerberos authentication.

```powershell
Invoke-Command -ComputerName WS1.Adi.com,WS2.Adi.com `
-Authentication Kerberos `
-ScriptBlock {
    $env:COMPUTERNAME
}
```

*Note: Successful DNS, ICMP and TCP connectivity do not independently guarantee successful WinRM authentication or remote execution.*

Test WinRM connectivity from MC:

```powershell
Test-WSMan WS1
Test-WSMan WS2
Test-WSMan WS3
```

![](AD/6/5.png)

Enable WinRM (in MC):

```powershell
Set-Service WinRM -StartupType Automatic
Start-Service WinRM
Get-Service WinRM
```

### Configure TrustedHosts

Configure TrustedHosts on WS1 and WS2:

```powershell
Set-Item WSMan:\localhost\Client\TrustedHosts -Value "DC1.Adi.com"
```

![](AD/6/10ILostCountLol.png)

### Establish a Remote Session with DC

To connect to the DC from MC:

```powershell
$cred = Get-Credential

$dc = New-PSSession -ComputerName 192.168.136.131 -Credential $cred

Enter-PSSession $dc
```

When prompted, enter the credentials in the domain format, e.g. `Adi\Administrator`.

### Test Remote Execution

Verify remote command execution across the workstations:

```powershell
Invoke-Command -ComputerName WS1,WS2,WS3 -ScriptBlock { $env:COMPUTERNAME }
```

### 6. Verify Network Connectivity

Run the following checks from MC:

```powershell
Test-Connection DC1
Test-Connection WS1
Test-Connection WS2
Test-Connection WS3
```

Verify Domain Controller discovery:

```powershell
nltest /dsgetdc:Adi.com
```

At this point, MC should be able to communicate with the DC and all target workstations.

---

## Script Parameters

### `randomDomain.ps1`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `OutputJSONFile` | String | Mandatory | Destination path for the generated JSON file. |
| `UserCount` | Integer | `5` | Number of users to generate. |
| `GroupCount` | Integer | `1` | Number of AD groups to generate. |
| `LocalAdminCount` | Integer | `0` | Number of users selected for local Administrator assignment. |
| `Workstations` | String Array | Empty | Workstation hostnames assigned to selected users. |

#### Example

```powershell
.\randomDomain.ps1 -OutputJSONFile .\output\domain.json -UserCount 10 -GroupCount 3 -LocalAdminCount 4 -Workstations WS1,WS2,WS3
```

This generates:

- 10 domain users.
- 3 AD groups.
- 4 randomly selected users for local Administrator assignment.
- Local Administrator assignments across WS1, WS2, and WS3 for the selected users.

### `genAD.ps1`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `JSONFile` | String | Mandatory | Path to the JSON configuration file. |
| `DCServer` | String | Optional | Domain Controller used for domain discovery. |
| `WorkstationCredential` | PSCredential | Optional | Credentials used for workstation remoting. |
| `Undo` | Switch | Off | Removes generated objects and workstation memberships. |

#### Examples

Standard provisioning:

```powershell
.\genAD.ps1 -JSONFile .\output\domain.json -DCServer DC1.Adi.com
```

With explicit workstation credentials:

```powershell
.\genAD.ps1 -JSONFile .\output\domain.json -DCServer DC1.Adi.com -WorkstationCredential (Get-Credential)
```

Undo:

```powershell
.\genAD.ps1 -JSONFile .\output\domain.json -DCServer DC1.Adi.com -Undo
```

---

## Usage

Run both scripts from the repository root on MC.

### Step 1 — Generate Domain Configuration

```powershell
.\randomDomain.ps1 -OutputJSONFile .\output\domain.json -UserCount 10 -GroupCount 3 -LocalAdminCount 4 -Workstations WS1,WS2,WS3
```

The script reads its input datasets from `data/` and generates the JSON configuration under `output/`.

![](AD/6/7.png) <br/>

**Note:** Since you're downloading the repository from GitHub, PowerShell might block script execution depending on your execution policy. Temporarily bypass it for the current session:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

### Step 2 — Inspect Generated JSON

```powershell
Get-Content .\output\domain.json
```

![](AD/6/8.png) <br/>

Review the generated users, groups, passwords, and workstation assignments before proceeding with provisioning.

If you want to configure Kerberoastable service accounts, add them manually to the JSON configuration. `randomDomain.ps1` does not generate these entries.

### Step 3 — Provisioning Through PowerShell Remoting

First, establish a remote session with the DC:

```powershell
$cred = Get-Credential

$dc = New-PSSession 192.168.136.131 -Credential $cred
```

Transfer the provisioning script and JSON configuration to the DC:

```powershell
Copy-Item .\genAD.ps1 -ToSession $dc C:\Windows\Tasks\

Copy-Item .\op.json -ToSession $dc C:\Windows\Tasks\
```

Enter the remote session and navigate to the destination directory:

```powershell
Enter-PSSession $dc

cd C:\Windows\Tasks\

ls
```

![](AD/6/9.png) <br/>

Set the execution policy and execute the provisioning script:

```powershell
Set-ExecutionPolicy RemoteSigned
.\genAD.ps1 .\ad_schema.json
```

**A small catch here!**

The command works when local Administrator assignments are not configured. However, when local Administrator assignments are included, I encountered the PowerShell Remoting **Second-Hop Issue**.

This happens because the DC needs to authenticate to another machine (WS) during remote execution. Credentials used for the initial MC → DC connection are not automatically delegated to the subsequent DC → WS connection.

**Current workaround:** Open the DC directly and execute the provisioning script locally:

```powershell
cd C:\Windows\Tasks\
.\genAD.ps1 .\ad_schema.json
```

This is the current working approach for the lab. I'll work on resolving the second-hop issue in a future update.

For now, it works!

As the famous saying goes, *"If it works, don't touch it."*

Feel free to fork the repository and contribute a better solution!

![](AD/6/11.png) <br/>

---

## JSON Structure

The generated configuration follows this general structure:

```json
{
    "domain": "Adi.com",
    "groups": [
        {
            "name": "IT"
        },
        {
            "name": "Finance"
        }
    ],
    "users": [
        {
            "name": "Benjamin Wright",
            "password": "ExamplePassword",
            "groups": [
                "IT"
            ],
            "local_admin": [
                "WS1",
                "WS2"
            ]
        },
        {
            "name": "John Doe",
            "password": "AnotherExample",
            "groups": [
                "Finance"
            ],
            "local_admin": []
        },
        {
            "name": "ftp svc",
            "password": "ExampleServicePassword",
            "groups": [],
            "local_admin": [],
            "kerberoastable": {
                "spn": "ftp"
            }
        }
    ]
}
```

This is an illustrative schema. Actual names, passwords, and group assignments are generated from the datasets in `data/`.

The `kerberoastable` property is manually added to designated service accounts. It is not generated by `randomDomain.ps1`.

### Understanding `local_admin`

| JSON value | Meaning |
|---|---|
| `["WS1"]` | User is a local Administrator on WS1. |
| `["WS1","WS2"]` | User is a local Administrator on WS1 and WS2. |
| `["WS1","WS2","WS3"]` | User is a local Administrator on all three workstations. |
| `[]` | User has no workstation local Administrator assignment. |

A local Administrator assignment is limited to the specified workstation and is not equivalent to Domain Admin membership.

### Understanding `kerberoastable`

| JSON configuration | Meaning |
|---|---|
| Property absent | Regular domain-user provisioning. |
| `"kerberoastable": {"spn": "ftp"}` | Uses the complete configured account name as the username and registers the FTP SPN. |
| `"kerberoastable": {"spn": "http"}` | Uses the complete configured account name as the username and registers the HTTP SPN. |

For example:

```json
{
    "name": "ftp svc",
    "password": "ExamplePassword",
    "kerberoastable": {
        "spn": "ftp"
    }
}
```

Results in:

```text
Username: ftp svc
SPN: ftp/ftp svc.Adi.com
```

This special handling ensures that designated service accounts retain their explicitly configured names rather than being converted into regular user naming conventions.

---

## Verification

### Verify AD Users

```powershell
Get-ADUser -Filter * -Server DC1.Adi.com | Select-Object Name, SamAccountName, Enabled
```

### Verify AD Groups

```powershell
Get-ADGroup -Filter * -Server DC1.Adi.com | Select-Object Name, GroupScope
```

### Verify Group Membership

Replace `IT` with one of the generated group names:

```powershell
Get-ADGroupMember -Identity IT -Server DC1.Adi.com
```

### Verify Local Administrators

Run from the MC session or DC:

```powershell
Invoke-Command -ComputerName WS1,WS2,WS3 -ScriptBlock { Write-Host "Machine: $env:COMPUTERNAME"; Get-LocalGroupMember -Group Administrators }
```

![](AD/6/12.png) <br/>

Check the output for the expected domain accounts, for example:

```text
Adi\jsmith
Adi\jdoe
```

### Verify Kerberoastable Service Accounts

Check the service account's username:

```powershell
Get-ADUser -Identity "ftp svc" -Properties SamAccountName
```

Verify its registered SPNs:

```powershell
setspn -L "ftp svc"
```

Alternatively:

```powershell
Get-ADUser -Identity "ftp svc" -Properties ServicePrincipalName |
Select-Object -ExpandProperty ServicePrincipalName
```

Expected SPN:

```text
ftp/ftp svc.Adi.com
```

### Test Local Administrator Access

Now, let's verify the assigned privileges by logging in with one of the accounts configured as a local Administrator.

For this test, we'll use `bwright`.

![](AD/6/13.png) <br/>

We can now open Terminal or PowerShell with elevated privileges on WS1 without any issues.

![](AD/6/14.png) <br/>

---

## Undo Operations

AD Genesis includes an Undo mode in `genAD.ps1`.

When executed with `-Undo`, the script:

1. Iterates through the users in the JSON configuration.
2. Checks whether each user exists.
3. Verifies that the user carries the script-generated description marker.
4. Removes configured local Administrator memberships from the specified workstations.
5. Checks whether the user has a `kerberoastable` configuration.
6. Removes the associated SPN for designated Kerberoastable service accounts.
7. Removes the generated AD user.
8. Iterates through the generated groups.
9. Removes groups carrying the script-generated description marker.

The management marker is:

```text
Created by genAD.ps1
```

This helps prevent accidental removal of unrelated AD objects.

### Cleanup Command

```powershell
.\genAD.ps1 -JSONFile .\output\domain.json -DCServer DC1.Adi.com -Undo
```

Keep the original JSON configuration until cleanup is complete.

For Kerberoastable service accounts, the original JSON configuration must retain the account name and SPN service class so that the corresponding SPN can be removed before deleting the account.

---

## Security Considerations

- Intended for isolated lab environments and controlled testing.
- Generated JSON contains passwords in plaintext.
- Do not commit generated JSON files to GitHub.
- Do not commit real passwords or sensitive credentials in the `data/` directory.
- Use lab-only credentials and restrict access to the lab network.
- Use least-privilege accounts wherever possible.
- Review workstation assignments before provisioning or cleanup.
- Do not run against production infrastructure without a separate security and operational review.
- Kerberoastable service accounts should use strong, unique passwords.
- Avoid using privileged accounts as service accounts.
- Review registered SPNs and service-account configurations regularly.

---

## Limitations

- Requires an existing, functioning AD domain.
- Requires sufficient unique entries in the input datasets for the requested counts.
- `randomDomain.ps1` reads `data/...` using relative paths; run it from the repository root.
- Generated usernames must be unique in the target domain.
- Undo relies on the original JSON configuration and the script-generated description marker.
- If a workstation is unavailable during cleanup, its local Administrator membership may require separate verification and removal.
- Undo does not restore pre-existing state outside the configured objects and memberships.
- Kerberoastable service accounts must be manually configured in the JSON file.
- `randomDomain.ps1` does not generate or modify Kerberoastable service-account configurations.
- Kerberoastable accounts use their complete configured name as their username, unlike regular domain users.
- SPN registration requires a valid SPN configuration and successful registration against the intended account.
- SPN cleanup depends on the original JSON configuration being available.

---

## Author

**Aditya Bhatt**

GitHub: [@AdityaBhatt3010](https://github.com/AdityaBhatt3010)

---

<div align="center">

**AD Genesis**

*Build the domain. Shape the identities. Control the endpoints.*

</div>

---
