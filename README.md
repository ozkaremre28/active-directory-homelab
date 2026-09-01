# Active Directory Home Lab — ozkarlab.local

A self-built Windows Server 2022 Active Directory domain with a domain-joined Windows 11 client, used to practise the day-to-day identity and Group Policy tasks that make up tier 1 IT support work: OU and group design, GPO scoping with security filtering, account administration, security log review, and structured troubleshooting.

The lab produced two genuine root-cause investigations, both of which came from confirming that a mechanism ran rather than confirming that it had the intended effect. Those are written up in [Troubleshooting case studies](#troubleshooting-case-studies).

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
- A user can be moved between regional OUs without any change to the policy that applies to them
- Adding a new region costs one OU tree, not one OU tree per department
- Delegation of regional administration stays possible at the OU level, independently of policy scoping

### Note on default containers

`Users` and `Computers` at the domain root are **containers**, not OUs, so no GPO can be linked to them. New computer objects land in `Computers` by default and receive no OU-scoped policy. In production this is addressed with `redircmp` to redirect the default computer container to a real OU.

---

## Group Policy

| GPO | Side | Scope | Settings |
|---|---|---|---|
| Default Domain Policy | Computer | Domain-wide, all accounts | Minimum password length 8, complexity enabled, maximum password age 60 days, account lockout threshold 5, lockout duration 30 minutes, reset counter 30 minutes |
| HR Restrictions | User | Linked at domain root, security-filtered to `HR-Staff` | Prohibit access to Control Panel and PC settings |

Two different scoping mechanisms are in use here, and the distinction is the most important thing this lab taught me.

**Account policies** — password and lockout rules for domain accounts — must live in the **highest-precedence GPO linked at the domain root**, which in practice means Default Domain Policy. They cannot be delegated to a separate custom GPO at the same container and expect to win. The reason why, and how I found out the hard way, is in [case study 2](#case-study-2-account-policies-in-the-wrong-gpo).

**Everything else** scopes normally. HR Restrictions is linked at the domain root and narrowed to a single security group by security filtering, which is what makes the design location-independent: one link reaches every HR user in every region.

![GPO scope and security filtering](screenshots/gpo-scope-security-filtering.png)

![GPO status and version](screenshots/gpo-details-status-enabled.png)

Effective domain account policy, confirmed with `net accounts` rather than assumed from the GPO editor:

![net accounts after fix](screenshots/net-accounts-after-fix.png)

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

## Account lifecycle and security log review

A full lockout lifecycle was generated deliberately and then traced through the Windows Security logs on both machines, because the events do not all live in the same place.

**Where each event lands.** When a domain user mistypes a password at a workstation, the **client** records 4625, because that is the machine where the logon was attempted. The **domain controller** records the directory operations: 4740 for the lockout, 4767 for the unlock, 4724 for the administrative password reset. Filtering the DC for 4625 returns nothing, which is correct behaviour rather than a broken lab.

### Client side — failed logon

Six deliberate wrong-password attempts against `jmontes` at the Win-CLIENT logon screen, until the lockout threshold tripped:

![Account lockout message on the client](screenshots/account-lockout-message-client.png)

![4625 events filtered on the client](screenshots/security-log-4625-client.png)

![Event 4625 detail](screenshots/event-4625-failed-logon.png)

The fields that matter on a 4625:

- **Logon Type 2** — interactive logon at the console. Type 3 is network, type 10 is RDP.
- **Account For Which Logon Failed** — `jmontes`, distinct from the Subject block, which shows the local process that reported the failure.
- **Status `0xC000006D` / Sub Status `0xC000006A`** — the Status is the generic "logon failure"; the Sub Status carries the real reason. `0xC000006A` is a bad password. `0xC0000064` would mean the account name does not exist, and `0xC0000234` means the account was already locked out.

### Domain controller side — lockout, unlock, reset

The lockout was confirmed from the directory rather than inferred from the logon screen, which throttles repeated attempts and makes it a poor place to judge account state:

![Search-ADAccount before and after unlock](screenshots/search-adaccount-lockedout-before-after.png)

The three directory events, in sequence, on DC01:

![Security log filtered on DC01](screenshots/security-log-filtered-dc01.png)

![Event 4740 account lockout](screenshots/event-4740-lockout.png)

On the 4740, the Subject is `DC01$` because the domain controller is what detects and records the lockout, not the user. The operationally important field is **Caller Computer Name**, which identifies the machine the failed attempts came from. In production that field is how repeated mystery lockouts get traced back to a stale cached credential on a phone, a mapped drive, or a scheduled task.

![Event 4767 account unlocked](screenshots/event-4767-account-unlocked.png)

![Event 4724 password reset](screenshots/event-4724-password-reset.png)

On the 4767 and 4724, the **Subject** and **Target Account** split is the accountability record: which administrator acted on which user, and when. That pairing is what an auditor reads.

Event 4771 (Kerberos pre-authentication failed) does not appear on DC01 because the Kerberos authentication auditing subcategory is not enabled in this environment. The client-side 4625 covers the failed authentication for the purposes of this lab.

---

## Troubleshooting case studies

Both problems in this lab came from the same underlying mistake: confirming that a mechanism ran, and treating that as proof that it had the intended effect.

### Case study 1: user policy silently not applying

**Symptom.** After the client was joined to the domain, computer-side policy applied correctly but `gpresult /r` reported `N/A` for every field in the USER SETTINGS block — CN, last applied time, site and applied GPOs — for every account tested, across multiple security groups.

**Fault 1 — the measurement was wrong.** `gpresult /r` reports RSoP for the security context of the token it runs under. Run from an **elevated** command prompt, it reports on the elevating administrator account rather than the logged-on user. That account had never logged on interactively, so every user field legitimately returned `N/A`.

This also explained a diagnostic dead end: the Group Policy Operational log showed computer-side fetches (Event 5126, `IsMachine=true`) every cycle but never the corresponding user-side entry, because the account being inspected had never run a user policy cycle at all.

Rebuilding the client VM from scratch reproduced the symptom identically, which ruled out local corruption and pointed at something constant across both machines — in this case, the testing method.

Running `gpresult /r` **non-elevated** as `amuir` returned a fully healthy user-side cycle: correct CN, a current timestamp, and DC01 as the source.

![Non-elevated gpresult for amuir](screenshots/gpresult-amuir-no-user-gpo.png)

**Fault 2 — MS16-072 / KB3163622.** With visibility restored, a real defect surfaced. `llampa` was confirmed in `HR-Staff` and had a healthy policy cycle, but `HR Restrictions` appeared in neither the applied list *nor* the filtered-out list. It was absent entirely, rather than reporting Access Denied.

The GPO's Delegation tab showed why: permissions for the admin groups, `SYSTEM`, `ENTERPRISE DOMAIN CONTROLLERS`, and `HR-Staff` — and nothing else.

![GPO delegation before the fix](screenshots/gpo-delegation-before-fix.png)

Since security update MS16-072 (June 2016), **user** GPOs are retrieved using the **computer's** security context rather than the user's, to force Kerberos authentication and prevent man-in-the-middle attacks. Removing `Authenticated Users` from Security Filtering — the normal step when scoping a GPO to a specific group — also strips the Read permission that computer accounts inherited through it. The client could no longer read the GPO, so it was never enumerated for the user and vanished silently from the results.

This also explains why a clean client rebuild changed nothing: the cause lived on the GPO object in AD, not on the workstation.

**Fix.** Added `Domain Computers` with **Read** only — not Apply group policy — on the GPO's Delegation tab. Security Filtering was left untouched, so the policy still applies only to `HR-Staff`; the computer account merely gained permission to read the object on the user's behalf.

![GPO delegation after the fix](screenshots/gpo-delegation-after-fix.png)

`llampa` immediately began receiving `HR Restrictions` and the Control Panel restriction took effect, while `amuir` continued to receive nothing.

**Reference:** [Deploying Group Policy Security Update MS16-072 / KB3163622](https://learn.microsoft.com/en-us/archive/blogs/askds/deploying-group-policy-security-update-ms16-072-kb3163622)

### Case study 2: account policies in the wrong GPO

**Symptom.** A custom GPO named "Password Policy", linked at the domain root, defined minimum password length 8, complexity enabled, maximum password age 60 days, and later an account lockout threshold of 5. `gpresult` showed the GPO applying on the client. Six deliberate wrong-password attempts against a domain account nevertheless failed to lock it.

![Lockout settings in the custom GPO](screenshots/gpo-account-lockout-policy.png)

**Root cause.** `net accounts` on the DC reported the effective domain policy, and it was not what the GPO said:

![net accounts before the fix](screenshots/net-accounts-before-fix.png)

Maximum password age 42, minimum length 7, lockout threshold Never. Those are the Default Domain Policy defaults. The custom GPO's account settings had never been in effect at any point.

Domain account policies — password *and* lockout — are only honoured from the **highest-precedence GPO linked at the domain root**. Default Domain Policy sat at link order 1 and the custom GPO at link order 2, so Default Domain Policy won every account-policy setting regardless of what the custom GPO defined.

The trap is that `gpresult` was not lying. The GPO genuinely was retrieved, processed and listed as applied. A GPO applying and a specific setting inside it winning are two different questions, and for account policies the second is decided by link order at the domain root.

**Fix.** Moved the password and account lockout policies into Default Domain Policy, verified the effective policy with `net accounts` rather than the GPO editor, then deleted the now-redundant custom GPO so there is a single authoritative source.

![net accounts after the fix](screenshots/net-accounts-after-fix.png)

The lockout threshold then worked on the first attempt, producing the events documented in [Account lifecycle and security log review](#account-lifecycle-and-security-log-review).

**Takeaway.** `gpresult` answers "was this GPO processed." `net accounts` answers "what is the domain actually enforcing." Only the second one is verification.

---

## Administrative tasks performed

Day-to-day service desk operations practised against the domain:

- Password reset via ADUC and verification of the new credentials at the client logon screen, across all three department groups
- Account lockout triggered by repeated failed logons, confirmed with `Search-ADAccount -LockedOut`, then unlocked via ADUC and verified
- Account disable and re-enable, simulating an offboarding and reinstatement workflow
- Domain join of a Windows 11 client, including secure channel and DNS/LDAP discovery verification
- GPO creation, linking, scoping, security filtering, delegation and deletion
- RSoP analysis using `gpresult /r` and `gpresult /h`, the Group Policy Operational event log, and `net accounts`
- Windows Security log review across both the client and the domain controller

---

## Planned extensions

- Group membership change test: remove a user from `HR-Staff` and confirm the policy stops applying after a new logon token is issued
- OU relocation test: move a user between regional OUs and confirm group-scoped policy is unaffected
- Enable Kerberos authentication auditing to capture 4771 alongside the client-side 4625
- Network topology diagram
- PowerShell script for bulk user creation from CSV into the correct OU and security group
- Forwarding Windows security events into a SIEM for detection engineering practice

---

## Skills demonstrated

- Active Directory Domain Services: forest and domain deployment, DNS, domain join
- OU and security group design, and the trade-offs between the two as policy scoping mechanisms
- Group Policy: creation, linking, precedence, security filtering, delegation, computer vs user configuration, and the special handling of domain account policies
- RSoP and effective-policy analysis (`gpresult`, `net accounts`, GPMC, Group Policy Operational log)
- Account administration: password resets, lockouts, enable/disable, group membership
- Windows Security event log analysis: 4625, 4740, 4767, 4724, including logon types and status/sub-status decoding
- Structured troubleshooting: isolating variables, ruling out causes methodically, and distinguishing a mechanism running from a setting taking effect
- Virtualisation and isolated lab networking with VirtualBox
