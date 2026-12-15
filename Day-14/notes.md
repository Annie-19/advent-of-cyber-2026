# Day 14 – Malware: Understanding Information Stealers

## Overview
Day 14 of Advent of Cyber 2026 focused on malware, particularly **information stealers** and how they compromise sensitive information stored on computers.

Malware (malicious software) is designed to perform harmful activities, often without the user's knowledge. One particularly dangerous type is an information stealer, which quietly collects sensitive data such as saved browser passwords.

## Key Concepts Learned

- **Virus:** Attaches itself to files or programs and spreads when executed.
- **Worm:** Spreads independently across networks.
- **Trojan:** Disguises itself as legitimate software.
- **Ransomware:** Locks or encrypts files and demands payment.
- **Spyware:** Secretly monitors user activity and collects information.
- **Information Stealer:** Targets sensitive information, including saved credentials.

## How Information Stealers Work

Information stealers commonly reach computers through:
- Cracked or pirated software.
- Fake software downloads.
- Malicious advertisements.
- Suspicious email attachments and links.

One important lesson was how browser-saved passwords can become a security risk. Although browsers encrypt stored credentials, malware running under the user's account may be able to access the required decryption mechanisms.

## Practical Hands-on Exercise

I worked with a simulated information stealer inside the TryHackMe practice environment.

Commands used:

```bash
cd ~/recovered-tool
ls
./peek-passwords.sh
./peek-passwords.sh --target vault
```

### What I observed

1. The simulated tool extracted saved browser credentials and displayed them in plain text.
2. I examined how credentials stored in a password manager's protected vault differed from browser-saved passwords.
3. The vault could not be opened by the simulated tool without the master password.

The exercise demonstrated why separating password storage from the browser can improve credential security.

## Defensive Measures

Some important ways to reduce the risk of information stealers include:

- Using a reputable password manager.
- Enabling Multi-Factor Authentication (MFA).
- Downloading software only from trusted and official sources.
- Avoiding cracked software and suspicious downloads.
- Keeping operating systems and security software updated.

## Key Takeaway

Today's exercise helped me understand that malware does not always need to damage files or disrupt a computer to be dangerous. Sometimes, quietly stealing credentials is enough to compromise someone's digital identity.

**Day 14 complete!**

#AdventOfCyber2026 #TryHackMe #Cybersecurity #MalwareAnalysis #InformationSecurity #LearningInPublic
