## Vulnerable Application

This module targets Windows Active Directory domains running at the Windows 2025 functional level. The vulnerability
arises from improper handling of Delegated Managed Service Account (dMSA) accounts, allowing attackers to manipulate
their attributes and security descriptors.

- **Target Environment**: Windows Active Directory domain at the Windows 2025 functional level.
- **Privileges**: The user must have sufficient permissions to create and modify dMSA accounts.
- **LDAP Access**: The module requires LDAP connectivity to the domain controller.

## Setup 
- Download the Windows Server 2025 .iso`
- Install a new Windows Server 2025 instance. 
- Rename the computer to `DC1` and hardcode the IP address.

- **Default**: `Administrator`
- **Required**: Yes

### `DC_FQDM`- Promote the server to a domain controller for a new forest (e.g., `msf.local`).
- Set the domain functional level to Windows Server 2025.
- Once the domain controller is set up, create create a `KdsRootKey` with an effective time at least 10 hours in the past:
```powershell
PS C:\Users\Administrator> Add-KdsRootKey -EffectiveTime (Get-Date).AddHours(-10)

Guid
----
6d0d01bb-f6e6-0f0c-7ec8-d65d2cbca174
```
- Verify the key has been created and the `EffectiveTime` is in the past successfully with the following command:
```
PS C:\Users\Administrator> Get-KdsRootKey


AttributeOfWrongFormat :
KeyValue               : {117, 226, 79, 104...}
EffectiveTime          : 11/17/2025 7:46:20 AM
CreationTime           : 11/17/2025 5:46:20 PM
IsFormatValid          : True
DomainController       : CN=DC5,OU=Domain Controllers,DC=msf,DC=test
ServerConfiguration    : Microsoft.KeyDistributionService.Cmdlets.KdsServerConfiguration
KeyId                  : 6d0d01bb-f6e6-0f0c-7ec8-d65d2cbca174
VersionNumber          : 1
```
- Create an Organizational Unit (OU) to contain the dMSA accounts:
```powershell
New-ADOrganizationalUnit -Name "dMSA_Accounts" -Path "DC=msf,DC=local"
```
- Give full control to the user that will be used to run the Metasploit module on the `dMSA_Accounts` OU:
```powershell
dsacls "OU=dMSA_Accounts,DC=msf,DC=local" /G msf\msfuser:GA
```

## Options

### `DMSA_ACCOUNT_NAME`
- **Description**: The name of the dMSA account to be created.
- **Required**: Yes

### `ACCOUNT_TO_IMPERSONATE`
- **Description**: The name of the account to impersonate using the dMSA.
- **Description**: The fully qualified domain name (FQDN) of the domain controller.
- **Required**: Yes