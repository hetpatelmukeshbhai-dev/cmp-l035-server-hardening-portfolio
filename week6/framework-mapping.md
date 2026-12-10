# Framework Mapping Table

| Week | Decision | CIS Controls v8 IG1 | NIST CSF 2.0 | ISO 27001:2022 |
|------|----------|---------------------|--------------|----------------|
| 1 | Purged inetutils-telnetd after ss -tulpn showed port 23 listening | 4.8 Uninstall or disable unnecessary services | PR.PS-01 | A.8.9 Configuration management |
| 2 | Enforced key-only SSH, disabled root login, set AllowUsers | 5.2 Use unique passwords; 6.5 Require MFA for admin access | PR.AA-01, PR.AA-03 | A.8.5 Secure authentication |
| 3 | Configured pam_pwquality (minlen=12, complexity) and pam_faillock (5 attempts, 15 min lockout) | 5.2 Use unique passwords; 5.5 Establish and maintain an inventory of service accounts | PR.AA-01 | A.8.5 Secure authentication |
| 3 | Deployed TOTP MFA via google-authenticator on SSH | 6.3 Require MFA for externally-exposed applications; 6.5 Require MFA for admin access | PR.AA-02 | A.8.5 Secure authentication |
| 4 | Segmented network: NAT, host-only, intnet on separate adapters | 12.2 Establish and maintain a secure network architecture | PR.IR-01 | A.8.22 Segregation of networks |
| 4 | Applied static ARP entry after arpspoof attack demonstrated L2 risk | 13.4 Perform traffic filtering between network segments | DE.CM-01 | A.8.20 Networks security |
| 5 | Configured Nginx with TLS 1.2+, HSTS, CSP and X-Frame-Options | 3.10 Encrypt sensitive data in transit | PR.DS-02 | A.8.24 Use of cryptography |
| 7 | Deployed nftables default-drop input policy with explicit allow rules | 4.4 Implement and manage a firewall on servers; 4.5 Implement and manage a firewall on end-user devices | PR.IR-01 | A.8.20 Networks security |
| 8 | Hardened kernel sysctl: disabled source routing, ICMP redirects, enabled SYN cookies | 4.1 Establish and maintain a secure configuration process | PR.PS-01 | A.8.9 Configuration management |
| 8 | Enforced AppArmor profiles for confined process execution | 10.5 Enable anti-exploitation features | PR.PS-01 | A.8.9 Configuration management |
| 9 | Deployed WireGuard VPN tunnel for encrypted remote access over intnet | 3.10 Encrypt sensitive data in transit; 12.7 Ensure remote devices utilise a VPN | PR.DS-02 | A.8.24 Use of cryptography |

## Risk Acceptance Decisions

| Lynis Finding | Risk | Justification |
|---------------|------|---------------|
| No GRUB password [BOOT-5122] | Low | Physical access to the VirtualBox host is controlled; console access requires host login |
| No fail2ban [DEB-0880] | Accepted | pam_faillock provides equivalent account lockout (5 attempts, 15 min); SSH is key-only with TOTP |
| No file integrity tool [FINT-4350] | Low | Lab environment with single admin; AppArmor provides runtime confinement |
| No malware scanner [HRDN-7230] | Low | Isolated lab network; no untrusted software installed |
| Vulnerable packages [PKGS-7392] | Accepted | Lab VM runs on isolated network; production would require patching cadence |
| No auditd [ACCT-9628] | Accepted | Syslog and journal capture auth events; auditd adds overhead in a lab |
