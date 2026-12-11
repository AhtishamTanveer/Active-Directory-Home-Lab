# Active Directory Home Lab (Windows Server 2022)

A small Active Directory lab built in VirtualBox to practise domain setup, user and group management, Group Policy, file share permissions and security auditing. Includes a troubleshooting case where failed-logon events were missing from the Security log.

## Lab environment

| Item | Details |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Domain controller | `DC01`, Windows Server 2022 Standard (Desktop Experience), 2 GB RAM, 2 vCPU |
| Client | `CL01`, Windows 10 Pro, 2 GB RAM, 2 vCPU |
| Domain | `lab.local` (NetBIOS `LAB`) |
| Network | DC01: NAT adapter (internet) + Internal Network `ADLAB` (192.168.10.10/24). CL01: Internal Network `ADLAB` (192.168.10.20/24), DNS 192.168.10.10 |

## What was built

1. Installed the AD DS and DNS roles and promoted DC01 to a domain controller (new forest `lab.local`)
2. Created OUs (`IT`, `HR`, `Finance`), users and security groups (`IT-Staff`, `HR-Staff`, `Finance-Staff`)
3. Joined CL01 to the domain and verified login with a domain account
4. Created a GPO that blocks Control Panel for users in the IT OU
5. Created a shared folder `\\DC01\IT` with NTFS permissions limited to `IT-Staff`
6. Enabled advanced audit policies on the domain controller and verified failed-logon events

## Walkthrough

### Step 01: AD DS and DNS roles installed
![Step 01](screenshots/01-ad-ds-and-dns-roles-installed.png)

### Step 02: OU, user and security group structure
![Step 02](screenshots/02-ou-user-and-group-structure.png)

### Step 03: Client static IP and DNS
The client uses the domain controller as its DNS server, which is required for domain join.

![Step 03](screenshots/03-client-static-ip-and-dns.png)

### Step 04: Domain login verified
![Step 04](screenshots/04-domain-user-login-verified.png)

### Step 05: Group Policy (Control Panel blocked for IT OU)
![Step 05](screenshots/05-gpo-block-control-panel.png)

## Security auditing and troubleshooting

### Step 06: Audit policy, Account Management
![Step 06](screenshots/06-audit-policy-account-management.png)

### Step 07: Audit policy, Account Logon (initial state)
Kerberos Authentication Service was still "Not Configured".

![Step 07](screenshots/07-audit-policy-account-logon-initial.png)

### Step 08: Baseline event (4776)
Successful credential validation events were appearing, but no failed-logon events.

![Step 08](screenshots/08-event-4776-baseline.png)

### Step 09: Root cause found with auditpol
`auditpol` showed **No Auditing** for Kerberos Authentication Service, which is the subcategory that produces Event 4771.

![Step 09](screenshots/09-auditpol-check-kerberos-gap.png)

### Step 10: Fix applied
Enabled Success and Failure for Kerberos Authentication Service and Kerberos Service Ticket Operations in the Default Domain Controllers Policy.

![Step 10](screenshots/10-fix-kerberos-auditing-enabled.png)

### Step 11: Failed logon detected (Event 4771)
After entering a wrong password on the client, the DC logged Event 4771 (Kerberos pre-authentication failed) for the account.

![Step 11](screenshots/11-event-4771-failed-logon-detected.png)

## Key events used

| Event ID | Meaning |
|---|---|
| 4624 | Successful logon |
| 4771 | Kerberos pre-authentication failed (wrong password) |
| 4776 | NTLM credential validation |

## Notes

- Lab only. Credentials used in the lab are not reused anywhere else.
- Planned next: account lockout policy, and forwarding DC logs to a SIEM.
