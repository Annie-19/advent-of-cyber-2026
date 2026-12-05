# Day 1 – Windows Security Investigation 🔍

**Platform:** TryHackMe  
**Event:** Advent of Cyber 2026  
**Topic:** Windows Security  
**Status:** Completed ✅

## 1. Challenge Objective

The objective was to investigate a suspicious user account that had logged into a Windows machine.

I needed to examine the system, investigate login activity, identify the unwanted account and take action to secure the machine.

## 2. Tools Used

- **Windows Event Viewer:** To investigate security events and login activity.
- **Local Users and Groups:** To inspect user accounts and manage them.

## 3. Practical Investigation

During this challenge, I performed the following activities:

1. Selected the appropriate device for the investigation.
2. Opened Windows Event Viewer.
3. Examined Windows security logs to investigate user activity.
4. Identified important event IDs associated with account creation and successful logins.
5. Opened Local Users and Groups.
6. Investigated the available user accounts.
7. Identified and disabled the unwanted user account.

## 4. Important Windows Event IDs

| Event ID | Description |
|---|---|
| 4720 | A user account was created. |
| 4624 | An account successfully logged on. |

These events are useful when investigating account creation and successful authentication activity.

## 5. Key Lessons Learned

- How to navigate Windows Event Viewer.
- How to investigate Windows security logs.
- How to interpret Event IDs 4720 and 4624.
- How to inspect local user accounts.
- How to disable an unwanted user account.

## 6. Personal Reflection

This was a practical introduction to Windows security investigation.

I learned that Windows keeps useful records of activities happening on a system. By examining these logs, I could investigate user activity and identify suspicious accounts.

It was exciting to go beyond theory and actually investigate a Windows machine.

**Day 1 successfully completed! 💜**

---

*Part of my TryHackMe Advent of Cyber 2026 learning journey.*

