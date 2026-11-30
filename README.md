# 802.1X Secure Network Access Lab: FreeRADIUS + Active Directory

A virtualised enterprise-style lab where users authenticate with 802.1X (PEAP-MSCHAPv2) through **FreeRADIUS** against **Active Directory** (Windows Server 2022). The RADIUS server reads each user's AD group and returns a **VLAN assignment** (staff, students, guests). DHCP and DNS are provided by Windows Server.

## Skills demonstrated

- Active Directory design: domain, OUs, security groups, service account
- Windows Server DNS and DHCP (one scope per VLAN)
- FreeRADIUS on Linux joined to AD (Samba/Winbind, Kerberos, `ntlm_auth`)
- LDAP group lookup and group-based dynamic VLAN assignment
- 802.1X authenticator and supplicant testing (hostapd, wpa_supplicant, eapol_test)
- Troubleshooting with debug logs (`freeradius -X`, `hostapd -dd`, `ldapsearch`, `tcpdump`)

## Topology

```mermaid
flowchart LR
    C[Client<br/>wpa_supplicant<br/>veth-cl] -- EAPOL --> S[SW01<br/>hostapd authenticator<br/>10.0.99.1]
    S -- RADIUS 1812 --> R[RAD01<br/>FreeRADIUS + Winbind<br/>10.0.99.10]
    R -- LDAP / NTLM --> D[DC01<br/>AD DS, DNS, DHCP<br/>10.0.99.5]
```

All VMs run in VirtualBox on an internal network (`labnet`). A NAT adapter on each VM is used only for package installs.

| Host | OS | Role | IP |
|---|---|---|---|
| DC01 | Windows Server 2022 | AD DS, DNS, DHCP | 10.0.99.5 |
| RAD01 | Ubuntu Server | FreeRADIUS, domain member | 10.0.99.10 |
| SW01 | Ubuntu Server | hostapd (802.1X authenticator, virtual switch) | 10.0.99.1 |

## VLAN and identity plan

Domain: `lab.local` (NetBIOS `LAB`)

| VLAN | Purpose | Subnet | AD group | Test user |
|---|---|---|---|---|
| 10 | Staff | 10.0.10.0/24 | VLAN-Staff | alice |
| 20 | Students | 10.0.20.0/24 | VLAN-Students | bob |
| 30 | Guests (default) | 10.0.30.0/24 | VLAN-Guests | gina |
| 99 | Management | 10.0.99.0/24 | n/a | n/a |

DHCP scopes exist for VLANs 10, 20 and 30. Guests receive a public DNS server only, not the AD DNS.

## How it works

1. The supplicant starts PEAP-MSCHAPv2 with the authenticator (SW01).
2. SW01 relays the EAP exchange to FreeRADIUS over RADIUS (UDP 1812).
3. FreeRADIUS validates the password with `ntlm_auth` (Winbind, joined to AD).
4. Inside the PEAP tunnel, the `ldap` module reads the user's AD group.
5. `inner-tunnel` `post-auth` sets `Tunnel-Type`, `Tunnel-Medium-Type` and `Tunnel-Private-Group-Id` based on the group.
6. `use_tunneled_reply = yes` copies those attributes to the outer Access-Accept.

## Key configuration

**`mschap` module** uses `ntlm_auth` against the `LAB` domain.

**`inner-tunnel`, `post-auth`:**

```
if (LDAP-Group == "VLAN-Staff") {
    update reply {
        Tunnel-Type := VLAN
        Tunnel-Medium-Type := IEEE-802
        Tunnel-Private-Group-Id := "10"
    }
}
elsif (LDAP-Group == "VLAN-Students") {
    update reply { ... Tunnel-Private-Group-Id := "20" }
}
else {
    update reply { ... Tunnel-Private-Group-Id := "30" }
}
```

**LDAP module:** binds as a low-privilege service account using its UPN (`svc-radius-ldap@lab.local`).

**`clients.conf`:** SW01 registered with a shared secret and `require_message_authenticator = yes`.

**hostapd (SW01):** wired driver, `ieee8021x=1`, RADIUS server 10.0.99.10:1812.

> Secrets and passwords are omitted. Use your own values.

## Results

| Test | Result |
|---|---|
| `ldapsearch` for alice returns `memberOf: CN=VLAN-Staff` | Pass |
| `radtest` with correct / wrong password | Access-Accept / Access-Reject |
| `eapol_test` PEAP login for alice, bob, gina | SUCCESS |
| VLAN attribute values via `eapol_test` | alice 10, bob 20, gina 30 |
| Full chain through hostapd on SW01: bob | VLAN 20 |
| Full chain through hostapd on SW01: gina | VLAN 30 |
| Full chain through hostapd on SW01: alice | Authorized (VLAN value: add log line) |

Screenshots (add yours to `/screenshots`):

- `screenshots/ad-users-groups.png`
- `screenshots/ldapsearch-memberof.png`
- `screenshots/radtest-accept-reject.png`
- `screenshots/eapol-test-vlan-values.png`
- `screenshots/hostapd-authorized.png`
- `screenshots/dhcp-scopes.png`

## Limitations

- The hostapd `wired` driver receives the VLAN attribute but does not move a port into a VLAN. A real managed switch would enforce it.
- DHCP scopes are configured but not exercised, because that needs a router or switch with DHCP relay.
- Certificates are the FreeRADIUS self-signed defaults. Production would use a CA-issued server certificate (AD CS).

## Troubleshooting log

| Problem | Cause | Fix |
|---|---|---|
| Domain controller registered two IPs in DNS | NAT adapter registered itself | Disabled DNS registration on the NAT adapter, restricted DNS listen address |
| `apt update` failed | Stale `cdrom.sources` entry | Moved the file out of `sources.list.d` |
| `wbinfo -t` / `ntlm_auth` returned `WINBIND_NOT_AVAILABLE` | User not in `winbindd_priv` group | Added the user to the group |
| Access-Reject with `ldap` fail | LDAP module had no bind credentials | Added `identity` and `password` |
| No VLAN attribute in Access-Accept | `use_tunneled_reply = no` | Set to `yes` |
| FreeRADIUS would not start, hostapd got no reply | DC01 was frozen, LDAP bind timed out | Restarted DC01 before RAD01 |
| Supplicant frames never reached hostapd | Bridge forwarded frames out of the port instead of in | Pointed hostapd at a veth pair |

## Possible extensions

- Per-VLAN ACLs (guests internet only)
- MAB fallback for non-802.1X devices
- EAP-TLS with AD CS certificates
- Real managed switch or MikroTik to enforce VLANs and relay DHCP
- Ship RADIUS accounting logs to a syslog/ELK server
- Compare with Windows NPS

## Start order

Start **DC01** first and wait about 2 minutes, then **RAD01**, then **SW01**.
