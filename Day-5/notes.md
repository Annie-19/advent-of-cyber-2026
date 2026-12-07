# Day 5: Nothing Was Stolen – Introduction to OSINT

## Overview
Day 5 of TryHackMe Advent of Cyber 2026 introduced me to Open Source Intelligence (OSINT).

I learned how attackers can gather information about individuals and organisations using publicly available sources without necessarily hacking into their systems.

## What I Learned

- **OSINT:** Collecting intelligence from publicly available information.
- **Website reconnaissance:** Identifying useful information from public websites.
- **robots.txt:** Understanding how websites communicate pages they do not want search engines to index.
- **Metadata:** Learning that documents can contain information about their creators, software and creation dates.
- **Username enumeration:** Discovering how usernames can be used to find publicly available accounts and information.
- **Social engineering:** Understanding how gathered information can make phishing attacks more convincing.

## Tools Used

- Firefox
- TryHackMe AttackBox
- ExifTool

## Practical Activities

1. Explored the Wareville Gazette website and examined its Our Team page.
2. Checked the website's `robots.txt` file and discovered an unlinked page.
3. Downloaded an annual report in PDF format.
4. Used ExifTool to inspect the PDF metadata and identify information about its author.
5. Searched for the discovered username on the Gazette website to connect publicly available information.

## Key Takeaways

- Publicly available information can be valuable to attackers.
- `robots.txt` does not provide access control or security.
- Documents can expose sensitive information through their metadata.
- Reusing usernames across platforms can make it easier to connect someone's online identities.
- Organisations should review the information they publish publicly.

## Personal Reflection

This room helped me understand that cybersecurity is not only about detecting technical attacks. It is also about understanding how information can be collected and misused.

One important lesson I took away is that even information we consider harmless can become valuable when combined with other publicly available details.

**Room:** Nothing Was Stolen  
**Platform:** TryHackMe Advent of Cyber 2026
