# Day 13 – Security Operations Centre (SOC)

## Overview
Day 13 of Advent of Cyber 2026 introduced the fundamentals of Security Operations Centres (SOCs) and Security Information and Event Management (SIEM) systems.

The challenge involved monitoring Wareville's network through Wareville Watch, analysing security logs and investigating suspicious activity affecting a grid training centre.

## Concepts Learned
- What a Security Operations Centre does.
- How SIEM systems collect, correlate and analyse logs.
- Differences between host logs and network logs.
- Differences between events, logs, alerts and incidents.
- Understanding network sources and destinations.
- The importance of contextual analysis during alert triage.
- How to escalate suspicious activity and prepare analyst hand-offs.

## Practical Investigation
I investigated a suspicious alert involving `GRID-TRAIN-01`.

By examining the event timeline, I identified:
- A connection to an approved update server.
- A test account sign-in.
- Three connections to an unapproved IP address (`10.10.24.19`).
- A subsequent loss of the controller's heartbeat.

Rather than immediately declaring an attack, I escalated the alert for further investigation.

## Key Takeaways
- An alert does not automatically mean an incident has occurred.
- Context is essential when investigating suspicious activity.
- Host and network logs provide complementary evidence.
- SOC analysts should distinguish observed facts from assumptions.
- Clear hand-off reports help maintain investigation continuity.

## Skills Practised
- SIEM fundamentals
- Log analysis
- Alert triage
- Network investigation
- Timeline analysis
- Incident escalation
- Security documentation

**Day 13 completed!** 🎄
