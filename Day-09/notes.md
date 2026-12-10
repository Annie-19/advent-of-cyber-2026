# Day 9: The Coat Check – IDOR

## Challenge Overview
Day 9 of Advent of Cyber 2026 focused on **Insecure Direct Object Reference (IDOR)**, a web application vulnerability that occurs when an application allows users to access resources belonging to other users without properly checking authorisation.

The challenge demonstrated how manipulating an identifier in a URL could expose private account information.

## What is IDOR?
IDOR occurs when an application uses a user-controlled reference, such as an account ID, to retrieve data without verifying whether the authenticated user has permission to access that particular resource.

For example:

`http://example.com/account.php?user_id=54`

Here, `user_id` is the URL parameter, while `54` is its value.

If the application does not check ownership, changing the identifier could expose another user's information.

## Practical Investigation

During the challenge, I:

1. Logged into the portal using McSkidy's provided credentials.
2. Inspected the URL and identified the `user_id` parameter.
3. Changed the account identifier to access other accounts.
4. Explored different account IDs through manual enumeration.
5. Investigated account ID 1, which belonged to the Gazette's head of security.
6. Retrieved the flag from the account notes.

This demonstrated how missing authorisation checks can expose sensitive information.

## Key Concepts Learned

### 1. Authentication vs Authorisation

- **Authentication:** Verifies the identity of a user.
- **Authorisation:** Determines whether that user has permission to access a specific resource.

A user being successfully authenticated does not automatically mean they can access every account.

### 2. Enumeration
Enumeration involves testing different identifiers to discover available resources or records.

### 3. Base64 Encoding
The challenge demonstrated that Base64 is an encoding method, not encryption.

For example:

- `54` encoded in Base64 becomes `NTQ=`.
- Encoding an identifier does not prevent an attacker from discovering or manipulating it.

### 4. Random Identifiers
Using unpredictable identifiers can make enumeration more difficult, but it does not replace proper authorisation checks.

## Tools and Techniques

- Web browser – inspecting and modifying URL parameters.
- Manual enumeration – testing different account identifiers.
- Base64 – understanding encoding and decoding.
- CyberChef – an alternative for Base64 encoding and decoding.

## How to Prevent IDOR

- Implement server-side authorisation checks.
- Verify resource ownership before returning sensitive information.
- Apply access controls to every relevant request.
- Never rely on hidden, encoded or unpredictable identifiers as the only security measure.

## Key Takeaways

The biggest lesson from this challenge was understanding that authentication and authorisation are two different security controls.

A website can correctly verify who I am but still expose information that I am not authorised to access.

**Being logged in does not mean having permission to access everything.**

## Progress
- Day 9 completed
-Identified the IDOR vulnerability
-Practised URL parameter manipulation
-Explored account enumeration
-Learned authentication vs authorisation

