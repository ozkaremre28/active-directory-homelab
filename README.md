# Active Directory Home Lab — ozkarlab.local

A self-built Windows Server 2022 Active Directory domain with a domain-joined Windows 11 client, used to practise the day-to-day identity and Group Policy tasks that make up tier 1 IT support work: OU and group design, GPO scoping with security filtering, account administration, and structured troubleshooting.

The lab includes a full root-cause investigation of a user-side Group Policy failure that turned out to be a documented side effect of security update MS16-072. That write-up is in [Troubleshooting case study](#troubleshooting-case-study-user-side-gpo-not-applying).

---

## Environment

Host: Windows 11 workstation running Oracle VirtualBox 7.2. Both VMs sit on an isolated Host-Only network with no internet access and no gateway.

| Role | VM name | Hostname | OS | vCPU | RAM | Disk | IPv4 |
|---|---|---|---|---|---|---|---|
| Domain controller | WINDOWS-SERVER-Lab | DC01 | Windows Server 2022 (64-bit) | 2 | 2561 MB | 40 GB | 192.168.56.10 (static) |
| Domain-joined client | Win-CLIENT | DESKTOP-NFDL7AU | Windows 11 Enterprise (64-bit) | 2 | 4096 MB | 60 GB | 192.168.56.103 (DHCP) |

- Domain: `ozkarlab.local` (NetBIOS `OZKARLAB`)
- Network: `192.168.56.0/24`, VirtualBox Host-Only Adapter, Intel PRO/1000 MT Desktop NIC on both VMs
- DC01 holds the static address and provides DNS for the domain; Win-CLIENT receives its address from the VirtualBox Host-Only DHCP server
- Win-CLIENT runs with EFI, Secure Boot and TPM 2.0 enabled, matching a realistic Windows 11 corporate build

<!-- TODO: add screenshots/network-diagram.png and uncomment the line below -->
<!-- ![Network diagram](screenshots/network-diagram.png) -->

---

## Directory design

![OU structure](screenshots/aduc-ou-structure.png)

The directory is organised **geographically by OU** and **functionally by security group**:

- Three regional OUs — `North America`, `Europe`, `Asia` — each containing `Users`, `Computers` and `Servers` sub-OUs
- A separate `Groups` OU holding three global security groups: `IT-Admin`, `HR-Staff`, `Finance-Staff`
- Six user accounts distributed across the three departments

| User | Account | Department group |
|---|---|---|
| Adrian Muir | `amuir` | Finance-Staff |
| Jonny Bravo | `jbravo` | Finance-Staff |
| Jose Montes | `jmontes` | HR-Staff |
| Lester Lampa | `llampa` | HR-Staff |
| Carlo Villanueva | `cvillanueva` | IT-Admin |
| Emre Ozkaratay | `eozkaratay` | IT-Admin |

![HR-Staff group membership](screenshots/aduc-hr-staff-members.png)

### Why departments are groups, not OUs

Department could have been modelled as a second OU tier, but that produces a combinatorial mess: every region needs a copy of every department OU, and a user who relocates has to be moved *and* re-permissioned.

Modelling department as a security group and scoping policy with **GPO security filtering** means:

- Entitlements follow the person's role, not their desk location
- A user can be moved between regional OUs without any change to the policy that applies to them (verified, see [Verification](#verification-security-filtering))
- Adding a new region costs one OU tree, not one OU tree per department
- Delegation of regional administration stays possible at the OU level, independently of policy scoping

### Note on default containers

`Users` and `Computers` at the domain root are **containers**, not OUs, so no GPO can be linked to them. New computer objects land in `Computers` by default and receive no OU-scoped policy. In production this is addressed with `redircmp` to redirect the default computer container to a real OU.

---

## Group Policy

Two GPOs, both linked at the domain root.

| GPO | Side | Scope | Settings |
|---|---|---|---|
| Password Policy | Computer | All domain accounts | Minimum password length 8, complexity enabled, maximum password age 60 days |
| HR Restrictions | User | Security-filtered to `HR-Staff` | Prohibit access to Control Panel and PC settings |

![GPO scope and security filtering](screenshots/gpo-scope-security-filtering.png)

Linking at the domain root and scoping by group, rather than linking to individual OUs, is what makes the design location-independent. `HR Restrictions` reaches every HR user in every region through a single link.

![GPO status and version](screenshots/gpo-details-status-enabled.png)

---

## Verification: security filtering

Security filtering was verified with a matched pair — one account the policy targets and one it deliberately excludes. Testing only the positive case proves half the design.

| Account | Group | Expected | Result |
|---|---|---|---|
| `llampa` | HR-Staff | HR Restrictions applies, Control Panel blocked | Confirmed |
| `amuir` | Finance-Staff | No user GPO applies, Control Panel opens | Confirmed |

### Positive case — llampa (HR-Staff)

`gpresult /r` lists HR Restrictions under Applied Group Policy Objects:

![gpresult for llampa](screenshots/gpresult-llampa-hr-applied.png)

The HTML report resolves the setting to its winning GPO, showing the policy name, state and source in one view:

![Winning GPO for the Control Panel setting](screenshots/gpo-setting-winning-gpo-hr-restrictions.png)

Attempting to open Control Panel produces the expected restriction:

![Control Panel blocked for HR-Staff](screenshots/control-panel-blocked-hr-staff.png)

Full report: [`docs/gpresult-report-llampa.html`](docs/gpresult-report-llampa.html)

### Negative control — amuir (Finance-Staff)

The same report for a non-targeted user shows a healthy policy cycle with no user GPOs applied and no settings defined, which is the correct outcome:

![gpresult HTML report for amuir](screenshots/gpresult-html-report-amuir.png)

Control Panel opens normally:

![Control Panel allowed for Finance-Staff](screenshots/control-panel-allowed-finance-staff.png)

Full report: [`docs/gpresult-report-amuir.html`](docs/gpresult-report-amuir.html)

---

## Troubleshooting case study: user-side GPO not applying

### Symptom

After the client was joined to the domain, computer-side policy applied correctly but `gpresult /r` reported `N/A` for every field in the USER SETTINGS block — CN, last applied time, site and applied GPOs — for every account tested, across multiple security groups.

### What made it difficult

Two independent faults were producing one combined symptom, and the first one masked the second.

### Fault 1 — the measurement was wrong

`gpresult /r` reports RSoP for the security context of the token it runs under. Run from an **elevated** command prompt, it reports on the elevating administrator account rather than the logged-on user. That account had never logged on interactively, so every user field legitimately returned `N/A`.

This also explained a diagnostic dead end: the Group Policy Operational log showed computer-side fetches (Event 5126, `IsMachine=true`) every cycle but never the corresponding user-side entry, because the account being inspected had never run a user policy cycle at all.

Rebuilding the client VM from scratch reproduced the symptom identically, which ruled out local corruption and pointed at something constant across both machines — in this case, the testing method.

Running `gpresult /r` **non-elevated** as `amuir` returned a fully healthy user-side cycle: correct CN, a current timestamp, and DC01 as the source.

![Non-elevated gpresult for amuir](screenshots/gpresult-amuir-no-user-gpo.png)

**Lesson:** validate the instrument before concluding the system is broken.

### Fault 2 — MS16-072 / KB3163622

With visibility restored, a real defect surfaced. `llampa` was confirmed in `HR-Staff` and had a healthy policy cycle, but `HR Restrictions` appeared in neither the applied list *nor* the filtered-out list. It was absent entirely, rather than reporting Access Denied.

Checking the GPO's Delegation tab showed why: the GPO carried permissions for the admin groups, `SYSTEM`, `ENTERPRISE DOMAIN CONTROLLERS`, and `HR-Staff` — and nothing else.

![GPO delegation before the fix](screenshots/gpo-delegation-before-fix.png)

Since security update MS16-072 (June 2016), **user** GPOs are retrieved using the **computer's** security context rather than the user's, to force Kerberos authentication and prevent man-in-the-middle attacks. Removing `Authenticated Users` from Security Filtering — the normal step when scoping a GPO to a specific group — also strips the Read permission that computer accounts inherited through it. The client could no longer read the GPO, so it was never enumerated for the user and vanished silently from the results.

This also explains why a clean client rebuild changed nothing: the cause lived on the GPO object in AD, not on the workstation.

### Fix

Added `Domain Computers` with **Read** only — not Apply group policy — on the GPO's Delegation tab. Security Filtering was left untouched, so the policy still applies only to `HR-Staff`; the computer account merely gained permission to read the object on the user's behalf.

![GPO delegation after the fix](screenshots/gpo-delegation-after-fix.png)

### Verification

`llampa` immediately began receiving `HR Restrictions`, and the Control Panel restriction took effect. `amuir` continued to receive nothing, confirming the fix restored retrieval without weakening the filtering. Both results are documented in [Verification](#verification-security-filtering) above.

**Reference:** [Deploying Group Policy Security Update MS16-072 / KB3163622](https://learn.microsoft.com/en-us/archive/blogs/askds/deploying-group-policy-security-update-ms16-072-kb3163622)

---

## Administrative tasks performed

Day-to-day service desk operations practised against the domain:

- Password reset via ADUC and verification of the new credentials at the client logon screen, across all three department groups
- Account lockout triggered by repeated failed logons, then unlocked via ADUC and verified
- Account disable and re-enable, simulating an offboarding and reinstatement workflow
- Domain join of a Windows 11 client, including secure channel and DNS/LDAP discovery verification
- GPO creation, linking, scoping and security filtering
- RSoP analysis using `gpresult /r` and `gpresult /h`, and the Group Policy Operational event log

---

## Planned extensions

- Group membership change test: remove a user from `HR-Staff` and confirm the policy stops applying after a new logon token is issued
- OU relocation test: move a user between regional OUs and confirm group-scoped policy is unaffected
- Security log review for Event IDs 4625 (failed logon), 4740 (account lockout) and 4724 (password reset)
- Network topology diagram
- Forwarding Windows security events into a SIEM for detection engineering practice

---

## Skills demonstrated

- Active Directory Domain Services: forest and domain deployment, DNS, domain join
- OU and security group design, and the trade-offs between the two as policy scoping mechanisms
- Group Policy: creation, linking, precedence, security filtering, computer vs user configuration
- RSoP analysis and Group Policy diagnostics (`gpresult`, GPMC, Group Policy Operational log)
- Account administration: password resets, lockouts, enable/disable, group membership
- Structured troubleshooting: isolating variables, ruling out causes methodically, and identifying a documented product behaviour as root cause
- Virtualisation and isolated lab networking with VirtualBox
