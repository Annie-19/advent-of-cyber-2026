# Advent of Cyber 2026 – Day 21: Linux Privilege Escalation

## 1. Introduction

Day 21 of Advent of Cyber 2026 focused on Linux privilege escalation, exploring how an attacker who already has access to a Linux machine as an ordinary user can exploit security weaknesses to obtain root privileges.

The investigation followed McSkidy's attempt to regain control of Techo's relay machine, `techo-relay`, where an attacker had established access through a low-privilege account called `bandit-hunter`.

Although obtaining an initial foothold is an important step in an attack, it does not automatically give an attacker complete control of a system. Additional privileges may be required to access restricted files, modify system configurations, or execute administrative operations.

The challenge demonstrated how a vulnerability in a trusted Linux utility, `sudo`, could allow an ordinary user to escalate privileges to root without having permission to execute commands through the normal sudoers policy.

The vulnerability explored was **CVE-2025-32463**, commonly associated with the `sudo` chroot option.

## 2. Learning Objectives

By completing this room, I explored the following concepts:

- Understanding Linux privilege escalation.
- Differentiating between vertical and horizontal privilege escalation.
- Understanding Linux root privileges and UID 0.
- Identifying SUID permissions in Linux.
- Understanding how trusted system utilities can introduce security weaknesses.
- Learning about PwnKit (CVE-2021-4034).
- Learning about Baron Samedit (CVE-2021-3156).
- Enumerating Linux users and their permissions.
- Identifying vulnerable sudo versions.
- Understanding CVE-2025-32463.
- Understanding how the `--chroot` option was abused.
- Executing a privilege escalation exploit in a controlled lab.
- Verifying successful privilege escalation.

## 3. Understanding Privilege Escalation

Privilege escalation occurs when a user or process obtains permissions beyond those originally assigned to it.

Linux uses different permission levels to control access to system resources. Ordinary users have limited permissions, while the root account has administrative privileges over the entire system.

An attacker who gains access to an ordinary account may attempt to identify weaknesses that allow them to obtain higher privileges.

### 3.1 Vertical Privilege Escalation

Vertical privilege escalation occurs when an attacker moves from a lower-privileged account to a higher-privileged account.

For example:

- Initial access: `bandit-hunter`
- Target access: `root`

This was the main objective of the Day 21 investigation.

### 3.2 Horizontal Privilege Escalation

Horizontal privilege escalation occurs when an attacker moves from one account to another account with approximately the same privilege level.

For example, an attacker with access to one ordinary user account may exploit a weakness to access another ordinary user's files or resources.

The important distinction is that horizontal escalation changes the account being accessed, while vertical escalation increases the level of privileges.

## 4. Understanding the Linux Root Account

The root account is the most privileged account in a Linux operating system.

It has User ID 0 (UID 0) and can perform administrative operations such as:

- Reading and modifying protected system files.
- Installing and removing software.
- Creating and deleting user accounts.
- Changing file permissions and ownership.
- Managing system services.
- Accessing resources restricted to ordinary users.

During the investigation, root access was the ultimate objective because it would give McSkidy the permissions needed to regain control of Techo's relay machine.

A successful root shell can be identified using:

```bash
id
```

An output containing:

```text
uid=0(root) gid=0(root)
```

confirms that the current user has root privileges.

## 5. The SUID Mechanism

SUID stands for Set User ID.

It is a special Linux file permission that allows an executable program to run with the privileges of the file's owner rather than those of the user who launched it.

This feature is useful for legitimate system operations.

For example, the Linux password utility needs elevated privileges to update protected password-related files.

We can inspect its permissions using:

```bash
ls -l /usr/bin/passwd
```

Example output:

```text
-rwsr-xr-x 1 root root 68208 Mar 23 2024 /usr/bin/passwd
```

The lowercase `s` in the owner's execute position indicates that the SUID bit is enabled.

### Understanding the SUID permission

- `r`: Read permission.
- `w`: Write permission.
- `x`: Execute permission.
- `s`: SUID is enabled and the executable permission is set.
- `S`: SUID is enabled, but the owner's execute permission is not set.

A capital `S` therefore indicates that the executable permission is missing in that position.

### Security implications

SUID is not automatically dangerous. However, a poorly configured SUID executable or one containing an exploitable vulnerability can become a privilege escalation pathway.

If an attacker can manipulate a privileged SUID program into executing unintended commands, they may gain elevated privileges.

## 6. Examples of Linux Privilege Escalation Vulnerabilities

The room introduced two historical vulnerabilities involving trusted Linux utilities.

### 6.1 PwnKit – CVE-2021-4034

PwnKit is a local privilege escalation vulnerability affecting `pkexec`, a component of the polkit toolkit.

The vulnerability allowed an unprivileged local user to obtain root privileges by exploiting a flaw in how `pkexec` handled certain command-line arguments.

The vulnerability was particularly concerning because `pkexec` was commonly installed on Linux distributions.

### 6.2 Baron Samedit – CVE-2021-3156

Baron Samedit was a vulnerability affecting the `sudo` utility.

It involved a heap-based buffer overflow caused by improper handling of command-line arguments.

Under vulnerable conditions, a local attacker could exploit the weakness to obtain root privileges.

Both examples demonstrate an important security lesson:

Trusted system utilities are not automatically secure. Software vulnerabilities in privileged components can have serious consequences.

## 7. Understanding CVE-2025-32463

The main vulnerability investigated in Day 21 was CVE-2025-32463.

It affects certain versions of the Linux `sudo` utility.

The vulnerability involves improper handling of the `--chroot` option, also available through the short-form option `-R`.

A chroot operation changes the apparent root directory for a process, effectively making a specified directory appear to be the root of its filesystem.

### The vulnerability

The security issue involved the order in which sudo performed certain operations.

Before properly enforcing the sudoers policy, the vulnerable implementation could resolve paths within an attacker-controlled chroot environment.

This created an opportunity for an attacker to manipulate the environment and cause sudo to load an attacker-controlled shared library with elevated privileges.

The malicious library could then execute code with root privileges.

### Why this was dangerous

The attacker did not need to be authorized to execute commands through the normal sudoers configuration.

This meant that simply checking whether a user was permitted to run sudo commands was insufficient to protect an affected system.

The vulnerability demonstrated how a flaw in the internal processing of a privileged application could bypass an expected security boundary.

## 8. Enumeration Before Exploitation

One of the most important practical lessons from this room was the importance of enumeration.

Instead of immediately attempting an exploit, the investigation first collected information about the target system.

Enumeration helps identify:

- The current user.
- User and group memberships.
- Installed software versions.
- Available privileges.
- Potentially vulnerable system components.

### 8.1 Identifying the Current User

The following command was used:

```bash
id
```

The lab returned:

```text
uid=1001(bandit-hunter)
gid=1001(bandit-hunter)
groups=1001(bandit-hunter)
```

This confirmed that the current account was `bandit-hunter`, with UID 1001.

It also showed that the account did not belong to the sudo group.

### 8.2 Checking the Sudo Version

The next step was identifying the installed sudo version.

Command:

```bash
sudo --version
```

Lab output:

```text
Sudo version 1.9.15p5
```

This was a critical discovery because the installed version fell within the affected range for CVE-2025-32463.

### 8.3 Checking Sudo Permissions

The following command was used:

```bash
sudo -l
```

The lab returned:

```text
Sorry, user bandit-hunter may not run sudo on techo-relay.
```

This confirmed that the account was not authorized to execute commands through the normal sudoers policy.

However, the vulnerability meant that the absence of sudo permissions did not eliminate the privilege escalation risk.

## 9. Understanding the Exploit

The lab provided two files in the user's home directory:

- `library.c`
- `exploit.sh`

These files worked together to demonstrate the CVE-2025-32463 vulnerability.

### 9.1 library.c

This file contained the source code for a malicious shared library.

The library used a constructor function, which executes automatically when the shared object is loaded.

The code attempted to change the process's user and group identities to root using:

- `setreuid(0,0)`
- `setregid(0,0)`

It then launched a Bash shell.

### 9.2 exploit.sh

This was the script responsible for preparing and triggering the exploit.

Its general operations included:

1. Creating a temporary directory.
2. Preparing a fake root filesystem.
3. Copying the necessary group configuration.
4. Creating a manipulated `nsswitch.conf` file.
5. Compiling the malicious C source code into a shared library.
6. Triggering the vulnerable sudo behaviour through the chroot option.

The exploit demonstrated how a vulnerable privileged program could be manipulated into loading attacker-controlled code.

## 10. Executing the Exploit

The practical stage involved running the provided exploit script while connected to Techo's relay machine as `bandit-hunter`.

The script was executed from the home directory:

```bash
cd ~
./exploit.sh
```

The resulting shell prompt changed from the ordinary user account to:

```text
root@techo-relay:/#
```

This indicated that the exploit had successfully obtained a root shell.

However, a changed prompt alone should never be treated as sufficient proof of successful privilege escalation.

## 11. Verifying Root Access

To confirm that the privilege escalation had worked, the `id` command was executed again.

```bash
id
```

The lab returned:

```text
uid=0(root) gid=0(root) groups=0(root),1001(bandit-hunter)
```

Comparing the results:

| Before exploitation | After exploitation |
|---|---|
| UID 1001 | UID 0 |
| bandit-hunter | root |
| Ordinary privileges | Root privileges |

The UID changing from 1001 to 0 confirmed successful privilege escalation.

## 12. Retrieving the Flag

With root privileges established, the next objective was accessing the protected flag file.

The following command was used:

```bash
cat /root/flag.txt
```

The file was located inside the root user's home directory.

This final step demonstrated the impact of successful privilege escalation: an account that previously lacked access to restricted system resources could now access files protected by root permissions.

## 13. Mitigation and Defensive Security

The room also highlighted measures that system administrators can implement to reduce the risk of local privilege escalation.

### 13.1 Patch Vulnerable Software

The sudo vulnerability was fixed in version `1.9.17p1`.

Administrators should update affected installations to a patched release supplied by their Linux distribution.

### 13.2 Apply the Principle of Least Privilege

Users should receive only the permissions necessary to perform their responsibilities.

Avoid granting unnecessary administrative privileges.

### 13.3 Audit SUID Executables

System administrators should periodically inspect SUID-enabled executables and verify that they are legitimate and properly maintained.

### 13.4 Monitor Privileged Activity

Security teams should monitor unexpected privileged process execution, suspicious shared-library loading and unusual administrative activity.

### 13.5 Maintain Secure Configurations

System configuration files and privileged utilities should be protected against unauthorized modification.

## 14. Key Commands and Their Purposes

| Command | Purpose |
|---|---|
| `id` | Displays user and group identities. |
| `ls -l` | Displays file permissions and ownership. |
| `sudo --version` | Displays the installed sudo version. |
| `sudo -l` | Lists commands a user may execute through sudo. |
| `sudo --help` | Displays sudo usage information. |
| `cd ~` | Navigates to the user's home directory. |
| `nano filename` | Opens a file in the Nano text editor. |
| `cat filename` | Displays file contents. |
| `./exploit.sh` | Executes the supplied lab script. |

## 15. Key Takeaways

Day 21 reinforced several important Linux security concepts:

1. Initial access does not automatically mean complete control of a machine.
2. Privilege escalation can be vertical or horizontal.
3. Root is identified by UID 0.
4. SUID allows programs to execute with their owner's privileges.
5. Privileged software can contain vulnerabilities that expose an entire system.
6. Enumeration should happen before exploitation.
7. A user not listed in sudoers can still be affected by a vulnerability in sudo itself.
8. CVE-2025-32463 demonstrates the dangers of improper security checks and path handling.
9. Patching and least privilege are important defensive measures.
10. Successful privilege escalation should always be verified.

## 16. Conclusion

Day 21 provided a practical introduction to Linux local privilege escalation.

Through the Techo relay box scenario, I explored how a seemingly ordinary Linux utility could become an entry point for an attacker to obtain administrative privileges.

The most valuable lesson was the importance of understanding the target before attempting exploitation.

By identifying the current user, checking permissions, inspecting software versions and understanding the underlying vulnerability, it became possible to identify the weakness responsible for the privilege escalation.

This exercise strengthened my understanding of Linux permissions, SUID binaries, sudo security and vulnerability exploitation.

**The main lesson: A foothold gives an attacker access to a system, but an overlooked privilege escalation vulnerability can give them control of it.**

---

**Training platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Day:** 21  
**Topic:** Linux Privilege Escalation  
**Primary vulnerability:** CVE-2025-32463  
**Tools and technologies:** Linux, Bash, sudo, SSH, C, SUID  
**Environment:** Controlled TryHackMe lab

*Disclaimer: All exploitation activities documented here were performed in an authorized educational lab environment.*
