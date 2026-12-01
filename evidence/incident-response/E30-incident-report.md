# Incident Response Report
## DCSM RPL - Simulated Unauthorized Access to SECRET File

### 1. Incident Overview

Incident type:
Unauthorized access attempt to a file classified as SECRET.

Incident classification:
Simulated security incident for Incident Response testing.

Affected resource:
demo_secret.txt (classification: SECRET)

Actor:
User account mahasiswa (role: USER).

Scenario:
A USER attempted to download a file classified as SECRET.
The security label policy was expected to deny access to this file.

### 2. Detection

The attempted unauthorized access was identified through the application's
JSON audit log.

The audit record showed:
- Action: DOWNLOAD
- Decision: DENY
- User: mahasiswa
- Role: USER
- Filename: demo_secret.txt
- Label: SECRET
- Reason: Security label policy denies reading this file

Evidence:
E15 - Actual JSON audit log.

### 3. Analysis

The simulated access attempt was evaluated by the application's
security label access-control policy.

The user account mahasiswa has the USER role and was not authorized
to read the SECRET-classified file.

The application recorded the access decision as DENY.
The observed audit record indicates that the policy prevented
the requested download.

### 4. Containment

The SECRET file was created by the ADMIN account for the simulation.

After the unauthorized access attempt was recorded:
- The ADMIN account performed cleanup.
- demo_secret.txt was deleted successfully.
- The storage state was checked.
- demo_secret.txt was no longer present in the observed storage listing.

Evidence:
E15 - Audit log.
E17 - Storage state after ADMIN cleanup.

### 5. Recovery and Service Validation

Following the simulation and cleanup, the Kubernetes Pod health
was checked.

Observed status:
- Pod: Running
- Ready: 1/1
- Restarts: 0

The health check indicates that the service remained operational
after the simulated security event.

This was a post-simulation service health validation.
It was not a recovery from an actual service outage.

Evidence:
E16 - Pod health after incident simulation.

### 6. Reporting

The simulated unauthorized access attempt was denied by the
security label policy and recorded in the JSON audit log.

The ADMIN account completed cleanup of the demonstration SECRET file.
The subsequent Pod health check showed the service remained operational.

Incident Response workflow observed:
Detection -> Analysis -> Containment -> Recovery/Service Validation -> Reporting

### 7. Limitations

- This was a controlled simulation, not a real security incident.
- Recovery validation consisted of a post-simulation health check.
- No actual outage or service restoration was simulated.
- The incident report is based on observed test outputs and archived evidence.
- This report does not claim that the Kubernetes NetworkPolicy
  enforcement was independently verified.

### 8. Evidence References

- E15: Actual JSON audit log.
- E16: Pod health after simulation.
- E17: Storage state after ADMIN cleanup.

