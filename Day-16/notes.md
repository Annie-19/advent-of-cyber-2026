# Day 16 – SSH and Brute-Force Attacks

## Overview

Day 16 of TryHackMe Advent of Cyber 2026 focused on Secure Shell (SSH), authentication methods and brute-force attacks.

The challenge introduced how attackers can target SSH services using password-guessing techniques and how security analysts can investigate suspicious authentication activity through Linux log files.

## What I Learned

### 1. Secure Shell (SSH)

SSH is a protocol used to securely access and manage remote systems over a network. It encrypts communication between the client and server.

A basic SSH connection uses:

```bash
ssh username@server_ip
```

### 2. SSH Authentication

I explored two common SSH authentication methods:

- **Password authentication:** Uses an account password to verify a user's identity.
- **SSH key authentication:** Uses a public and private cryptographic key pair.

SSH key authentication provides an alternative to password-based access, but private keys must be protected.

### 3. Brute-Force Attacks

A brute-force attack involves repeatedly attempting different passwords until the correct credentials are discovered.

Some indicators of this activity include:

- Repeated failed login attempts.
- Multiple attempts against one account.
- Login attempts from suspicious IP addresses.
- Successful authentication following several failures.

### 4. Hydra

I learned about Hydra, a tool used to test network authentication services during authorized security assessments.

Example command structure:

```bash
hydra -l username -P passwords.txt ssh://server_ip
```

### 5. Linux Authentication Logs

A major part of the practical investigation involved examining SSH authentication records.

The room used:

```bash
/var/log/auth.log.1
```

Commands used to investigate authentication activity:

```bash
sudo grep "Failed password" /var/log/auth.log.1
```

```bash
sudo grep "Accepted password" /var/log/auth.log.1
```

These commands help distinguish unsuccessful authentication attempts from successful password logins.

## Investigation Approach

During an SSH brute-force investigation, it is important to:

1. Identify repeated failed login attempts.
2. Determine which accounts were targeted.
3. Identify suspicious source IP addresses.
4. Examine authentication timestamps.
5. Look for successful logins following failed attempts.
6. Establish whether unauthorized access may have occurred.

## Defensive Measures

Some ways to reduce SSH brute-force risks include:

- Using strong, unique passwords.
- Configuring SSH key authentication.
- Disabling password authentication where appropriate.
- Restricting access to SSH services.
- Implementing rate limiting or tools such as Fail2ban.
- Regularly monitoring authentication logs.

## Key Takeaway

This room helped me understand that securing a remote connection is not enough on its own. Authentication must also be properly protected.

As someone learning cybersecurity and SOC operations, I found the log investigation especially useful because it demonstrated how authentication records can reveal suspicious activity and help analysts reconstruct a possible attack.

**Day 16 completed.**
