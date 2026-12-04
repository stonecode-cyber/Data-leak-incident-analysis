# Data-leak-incident-analysis
Overview

This project analyzes a simulated data leak incident involving the accidental exposure of confidential product information, customer analytics, and unreleased promotional materials. Using the NIST Cybersecurity Framework (CSF) and NIST SP 800-53 security controls, this analysis identifies the root causes of the breach and provides actionable remediation strategies centered on the principle of Least Privilege.

Incident Summary

Initial Sharing: During an internal meeting, a sales manager shared access to a folder containing sensitive, internal-only documents (unannounced product files, customer analytics, and promotional materials) with their sales team.

Lack of Access Revocation: Following the meeting, access to the internal folder was left open. The manager relied on a verbal warning instructing the team to wait for approval before sharing the promotional materials externally.

Accidental Exposure: During a subsequent video call with an external business partner, a sales representative forgot the manager's warning. Intending to share only the promotional materials, the representative mistakenly sent a link to the entire internal folder.

Public Leak: Assuming the link contained approved marketing assets, the business partner posted the link directly to their company's public social media page, resulting in an unauthorized data leak.

Security & Compliance Analysis

1. Core Security Control: Least Privilege

Identified Issues:

Access to the internal folder was not strictly restricted to authorized internal personnel (the sales team and manager).

External link-sharing permissions were not disabled, allowing an external business partner to view and publicly distribute internal files.

2. Framework Mapping (NIST CSF)

To align remediation efforts with industry standards, the incident is mapped to the NIST Cybersecurity Framework (CSF) hierarchy:

Function: Protect

Category: PR.DS — Data Security

Subcategory: PR.DS-5 — Protections against data leaks

Informative Reference: NIST SP 800-53: AC-6

3. Control Implementation (NIST SP 800-53: AC-6)

AC-6 (Least Privilege) dictates that users should only be granted the minimal access and authorization required to complete their specific tasks or functions. To prevent users from operating at privilege levels higher than necessary, the following control enhancements are evaluated:

Restrict access to sensitive resources based on user role.

Automatically revoke access to information after a designated period of time.

Maintain activity logs of provisioned user accounts.

Regularly audit user privileges.

Recommendations & Justification

Key Recommendations

Enforce Role-Based Access Control (RBAC): Restrict access to sensitive resources based on user roles, and disable external link sharing for internal-only directories.

Conduct Regular Privilege Audits: Establish a recurring schedule for managers and security teams to review and revoke unnecessary file and folder permissions.

Justification

Relying solely on verbal warnings or user memory leaves organizations vulnerable to human error. By technically restricting internal file links to authenticated employees only and implementing routine privilege audits, organizations can significantly limit the exposure of sensitive data and prevent accidental data leaks.
