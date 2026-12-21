# Advent of Cyber 2026 – Day 19: Operation Endgame

## Introduction

Day 19 introduced the importance of conducting authorised security assessments within clearly defined boundaries.

Through the Wareville scenario, I explored how penetration testers must establish permission, understand the assessment scope, gather information, build an evidence-based attack path, demonstrate impact safely, and document their findings.

The central lesson was that technical capability does not automatically grant permission. The difference between an authorised penetration test and an unauthorised intrusion is the presence of explicit permission and compliance with the agreed scope.

## 1. Understanding Authorised Security Testing

An authorised security assessment is a controlled evaluation of an organisation's systems conducted with permission from the system owner.

Before testing begins, the tester must understand the assessment brief, which establishes:

- Who owns the systems.
- Who is authorised to conduct the assessment.
- What the assessment aims to achieve.
- Which systems are included.
- Which systems and activities are excluded.
- What actions are permitted.
- When testing must stop.

Without proper authorisation, activities that might otherwise form part of a legitimate security assessment could constitute unauthorised access.

### Understanding the assessment brief

The Wareville Council brief established the following:

| Element | Details |
|---|---|
| Owner | Wareville Council |
| Tester | GET Bandits, with Echo as lead |
| Goal | Determine whether an approved account can interrupt the Grid Training Controller |
| Primary target | GRID-TRAIN-01 |
| Approved account | test-grid-operator |
| Approved laptop | TBFC-LAPTOP-07 |
| Assessment listener | 10.10.24.19 |
| Permitted action | Interrupt the simulated heartbeat for no more than 60 seconds |
| Stop condition | Proof recorded and heartbeat restored |

### In-scope and out-of-scope systems

The assessment covered the Grid Training Controller, training portal, approved test account, testing laptop and assessment listener.

However, the live production grid, resident accounts and data, hospital, bank and school production systems were explicitly excluded.

This distinction prevents testers from accidentally affecting systems that were never included in the agreement.

## 2. Goal, Scope and Stop Condition

Three important elements guide a penetration test.

**Goal**

The goal explains what the assessment is intended to establish.

In this exercise, the objective was to determine whether an approved account could interrupt the Grid Training Controller.

**Scope**

Scope defines the systems, accounts, infrastructure and activities that the tester is permitted to assess.

Anything outside the agreed scope must remain untouched unless additional authorisation is obtained.

**Stop condition**

The stop condition identifies when the assessment must end.

In the Wareville exercise, testing had to stop once the evidence was recorded and the simulated heartbeat restored.

## 3. Reconnaissance and Attack Surface

Reconnaissance is the process of collecting information about a target before carrying out active security testing.

It helps penetration testers understand the environment and identify possible entry points without relying on assumptions.

The attack surface refers to the different points through which a system or application could potentially be accessed or attacked.

Examples include:

- Web application login pages.
- Exposed network services.
- User accounts and authentication mechanisms.
- Network interfaces.
- Application endpoints.

Reconnaissance helps testers identify relevant attack surfaces while respecting the boundaries of the assessment.

## 4. The Six-Step Penetration Testing Methodology

The Operation Board introduced six steps.

### Step 1: Confirm Permission

Establish that the system owner has authorised the assessment.

Review the signed brief, permitted activities and excluded systems.

### Step 2: Define the Goal

Establish the specific security question that the assessment should answer.

A clear objective prevents unnecessary testing.

### Step 3: Gather Information

Perform reconnaissance by examining the supplied documentation, diagrams and application information.

The aim is to understand the authorised environment before taking further action.

### Step 4: Build and Test a Path

Use the gathered evidence to identify an authorised route towards the target.

Each action should answer a specific question and provide evidence for the next decision.

### Step 5: Prove Impact Safely

Demonstrate the identified security risk using the smallest action necessary.

Testing should be reversible and proportionate to the objective.

### Step 6: Restore, Stop and Report

Restore affected systems to their original state, record the evidence and prepare a report for the system owner.

Testing should not continue after the agreed objective has been achieved.

## 5. Building an Evidence-Based Attack Path

The practical exercise demonstrated how an authorised route could be established.

The process involved:

1. Reviewing the supplied application diagram and training portal.
2. Identifying the grid-operator sign-in page.
3. Using the approved test-grid-operator account from TBFC-LAPTOP-07.
4. Establishing access to GRID-TRAIN-01.
5. Sending three harmless test signals to the approved assessment listener at 10.10.24.19.

The resulting path was:

TBFC-LAPTOP-07 → test-grid-operator → GRID-TRAIN-01 → 10.10.24.19

The important lesson is that an attack path should be developed from evidence rather than assumptions.

## 6. Proving Impact Safely

A successful penetration test does not require unnecessary destruction or permanent system changes.

Two important principles guide safe testing.

**Reversibility**

An action is reversible when the tester can return the affected system to its original state.

**Proportionality**

An action is proportionate when its impact is limited to what is necessary to demonstrate the identified risk.

### Understanding the heartbeat

A heartbeat is a periodic signal sent by a device or system to indicate that it is operational.

Monitoring systems can detect when expected heartbeat signals stop arriving and generate alerts.

In the exercise, the approved tester was permitted to interrupt the simulated heartbeat for no more than 60 seconds.

The interruption demonstrated that an approved operator account could affect the availability of the training controller.

The tester then restored the heartbeat.

This provided evidence of the security risk without requiring destructive changes.

## 7. Documenting Security Findings

A penetration testing report communicates the results of an assessment to the system owner.

A useful security finding contains five components:

1. Finding – The identified weakness or behaviour.
2. Evidence – The observations supporting the finding.
3. Impact – The potential consequences.
4. Recommendation – The suggested corrective action.
5. Limitation – What the assessment did not test or establish.

### Example finding from the exercise

**Finding:**

An approved grid-operator account could interrupt the training controller heartbeat.

**Evidence:**

The heartbeat interruption was recorded after the approved test account performed the permitted action. The heartbeat was subsequently restored.

**Impact:**

If an operator account were misused or compromised, an attacker could potentially affect the availability of the controller.

**Recommendation:**

Review account permissions, apply least-privilege principles and brief the operations team on appropriate account usage.

**Limitation:**

The assessment did not test the production grid or resident accounts.

## 8. Practical Exercise Summary

The Operation Board guided the assessment through a controlled sequence.

| Stage | Activity | Result |
|---|---|---|
| Permission | Confirmed the signed brief | Assessment authorised |
| Reconnaissance | Reviewed supplied materials | Training portal identified |
| Access | Used approved account and laptop | Controller reached |
| Connectivity | Sent three test signals | Approved listener reached |
| Impact | Interrupted simulated heartbeat | Interruption recorded |
| Restoration | Restored heartbeat | System returned to normal |
| Reporting | Documented evidence and recommendation | Finding prepared |

The exercise also reinforced that WAREVILLE-GRID-PROD remained outside the authorised assessment.

## 9. Key Takeaways

- Written authorisation is essential before conducting penetration testing.
- Scope defines the boundaries of an assessment.
- Reconnaissance helps identify relevant attack surfaces.
- Attack paths should be based on evidence.
- Testing should be reversible and proportionate.
- The smallest action capable of proving a risk is often sufficient.
- Systems should be restored after testing.
- Stop conditions must be respected.
- Security reports should distinguish evidence from assumptions.

## Conclusion

Day 19 helped me understand that professional penetration testing involves much more than identifying vulnerabilities or gaining access to systems.

It requires planning, authorisation, technical judgement, responsible execution and accurate reporting.

The most important lesson I took from this exercise is that a security tester must know not only how to access a system, but also when they are permitted to do so, what they are allowed to test and when to stop.

**Day 19 completed – Advent of Cyber 2026.**
