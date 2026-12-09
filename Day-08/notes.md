# Day 08 – Web Enumeration with Gobuster

## Overview
Day 8 of TryHackMe Advent of Cyber 2026 introduced me to web enumeration and directory brute-forcing using Gobuster.

I explored how attackers can discover hidden directories, administrative login pages and exposed configuration files on a web server.

## What I learned

- What web enumeration is and why it matters.
- The difference between dictionary attacks and pure brute-force attacks.
- How wordlists help identify hidden directories and files.
- How to use Gobuster for directory and file enumeration.
- How to interpret HTTP status codes (200, 301, 403 and 404).
- Why exposed configuration files can create serious security risks.

## Tools Used
- Gobuster
- Linux terminal
- DIRB common wordlist
- Web browser

## Practical Activities

1. Accessed the Gazette website.
2. Used Gobuster to enumerate directories.
3. Discovered the `/admin` directory.
4. Ran another enumeration scan using the `-x env` flag.
5. Identified an exposed `config.env` file.
6. Examined how exposed credentials could compromise an administrative panel.

## Security Takeaways

This exercise demonstrated that hiding an administrative URL does not make it secure.

Organizations should protect administrative pages with authentication, prevent sensitive configuration files from being publicly accessible and monitor suspicious enumeration attempts.

## Personal Reflection

Day 8 helped me understand how web enumeration works in practice. I also gained experience using Gobuster and interpreting its output.

One important lesson I took away is that information unintentionally exposed on a web server can provide attackers with an opportunity to compromise an application.

**Status:** Completed ✅

#TryHackMe #AdventOfCyber2026 #Cybersecurity #WebEnumeration #Gobuster
