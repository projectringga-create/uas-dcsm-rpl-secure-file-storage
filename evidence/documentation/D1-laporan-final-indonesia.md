# DCSM RPL UAS
## Migration of Secure Distributed File Storage to Kubernetes

**Student:** [Student Name]
**Course:** DCSM
**Class:** RPL
**Project:** Secure Distributed File Storage Migration
**Submission:** UAS

---

# Executive Summary


This project migrates a secure distributed file storage application into a Kubernetes-based deployment environment. The migration focuses on containerized deployment, service availability, persistent storage, authentication, authorization, security classification, and security monitoring.

The application was deployed in the Kubernetes namespace `dcsm-rpl` using a Deployment and Service. The storage component uses persistent storage through a PersistentVolumeClaim. The application communicates through a secure gRPC connection using mutual TLS (mTLS).

Security controls implemented include authentication, role-based authorization, security labels (PUBLIC and SECRET), Kubernetes security context hardening, non-root application execution, disabled automatic service account token mounting, and an ingress NetworkPolicy.

Functional and security testing results previously observed include authentication and authorization checks, security label enforcement, file operations, and SHA-256 integrity verification. The simulated unauthorized access attempt against a SECRET-classified file was denied and recorded in the JSON audit log.

The deployment remained operational after the simulation, with the observed Pod status showing Running, Ready 1/1, and zero restarts. The project demonstrates the deployment and application of security controls in Kubernetes while documenting limitations in network policy enforcement verification and the scope of recovery testing.

---

# A. Analysis & Architecture (CPMK 1)

## A.1 Project Background

The project addresses the deployment and security management of a distributed file storage application in a Kubernetes environment. The original application functionality is retained as the basis for migration, while the deployment environment is adapted to container orchestration.

The migration provides an opportunity to organize application deployment, service access, persistent storage, and security controls using Kubernetes resources. The project also emphasizes protecting stored files through authentication, authorization, security classification, secure communication, and audit logging.

The primary objective is to deploy the application in Kubernetes and evaluate the implementation of security controls through functional testing, security testing, integrity verification, and a simulated incident response scenario.

## A.2 Existing System and Migration Objectives

The migration focuses on moving the secure file storage service into a Kubernetes-managed environment. The project aims to maintain the core file storage functionality while introducing deployment management, persistent storage, and security controls within the target environment.

The migration objectives are:
- Deploy the secure file storage application as a containerized workload in Kubernetes.
- Separate application access through a Kubernetes Service.
- Provide persistent storage using a PersistentVolumeClaim.
- Maintain secure gRPC communication using mutual TLS (mTLS).
- Apply authentication and authorization mechanisms.
- Enforce file access restrictions based on security labels.
- Apply Kubernetes workload security hardening.
- Implement structured JSON audit logging.
- Verify file integrity through SHA-256 comparison.
- Evaluate security behavior through testing and a simulated incident response.

## A.3 Target Architecture
The deployed architecture uses Kubernetes to manage the secure file storage application within the `dcsm-rpl` namespace.

The client communicates with the application through the gRPC service endpoint. During local testing, access to the Kubernetes Service is exposed through port forwarding on TCP port 50051. The application server runs inside a Kubernetes Pod and uses persistent storage through a mounted PersistentVolumeClaim.

The architecture components include:

- Client application: initiates authentication and file operations.
- Kubernetes Service: provides an access endpoint for the application Pod.
- Application Pod: runs the secure gRPC server.
- PersistentVolumeClaim (PVC): provides persistent storage for application data.
- TLS Secret: stores TLS-related credentials used by the server.
- Kubernetes namespace: isolates the project resources in `dcsm-rpl`.

The application uses mutual TLS (mTLS) for secure gRPC communication and application-level authentication and authorization to control file operations.

The deployed architecture is represented conceptually as follows:

Client
  |
  | Secure gRPC / mTLS
  |
Kubernetes Service (TCP 50051)
  |
Secure gRPC Application Pod
  |
  | Mounted Persistent Volume
  |
PersistentVolumeClaim (1Gi)

The Pod is deployed using a Kubernetes Deployment. The Service provides the application endpoint, while the PVC supports persistent data storage beyond the lifecycle of an individual Pod.
## A.4 Kubernetes Components

The Kubernetes deployment consists of the following resources and components:

- Namespace (`dcsm-rpl`): provides logical isolation for project resources.
- Deployment (`dcsm-rpl-server`): manages the application Pod and deployment lifecycle.
- Pod: runs the secure gRPC server container.
- Service (`dcsm-rpl-server`): exposes the application internally through TCP port 50051.
- PersistentVolumeClaim (`dcsm-rpl-storage`): provides 1Gi of persistent storage.
- Secret (`dcsm-rpl-server-tls`): stores TLS credentials used by the server.
- NetworkPolicy (`dcsm-rpl-server-ingress`): defines ingress rules for the application Pod.
- Container image: `localhost:5000/dcsm-rpl-server:1.0.1`.

The application Deployment was observed to be available with one ready replica. The Pod status was Running with zero restarts during the recorded verification.

The NetworkPolicy resource was created and its existence verified. However, enforcement was not independently verified in the current cluster network environment, and this limitation is documented in the report.

Evidence references:
- E18-E22: Deployment, Service, PVC, Pod, and rollout status.
- E26: NetworkPolicy status.

---

# B. Controls Implementation (CPMK 2)

## B.1 Deployment Implementation

The secure file storage application was deployed to Kubernetes using a Deployment resource in the `dcsm-rpl` namespace.

The application was packaged into a container image and deployed using image version `1.0.1`. The Deployment manages the application Pod and maintains the configured replica count.

The application is exposed through a Kubernetes Service named `dcsm-rpl-server`, using TCP port 50051. During local client testing, connectivity was established through Kubernetes port forwarding.

The deployment verification recorded the following results:

- Deployment: `dcsm-rpl-server`
- Container image: `localhost:5000/dcsm-rpl-server:1.0.1`
- Replica availability: 1/1 ready
- Pod status: Running
- Pod restarts: 0 at the time of evidence capture
- Service port: TCP 50051
- Namespace: `dcsm-rpl`

The rollout verification confirmed that the Deployment successfully rolled out.

Evidence references:
- E18: Deployment status.
- E19: Service status.
- E21: Pod status.
- E22: Rollout status.

## B.2 Authentication and Authorization

The application implements authentication and authorization to control access to file storage operations.

Authentication is performed through the application's login mechanism. Users must authenticate before performing protected operations. The application uses token-based authentication, and client requests to protected operations require valid authentication credentials.

Authorization is applied according to the user's role and the application's access control rules. The recorded security tests verified behavior involving invalid credentials, invalid JWT tokens, missing bearer tokens, and role-based restrictions.

The previously observed security test results included:

- Incorrect password authentication was rejected.
- Invalid JWT authentication was rejected.
- Requests without a bearer token were rejected.
- USER access to SECRET-classified files was denied.
- ADMIN operations on SECRET-classified files were permitted where tested.

These controls provide authentication and authorization enforcement at the application level.

Evidence reference:
- E29: Retrospective security test matrix documenting previously observed test results.
- E15: JSON audit records from the incident simulation.

## B.3 Security Labels

The application implements a security label mechanism to classify stored files into PUBLIC and SECRET levels.

The security label mechanism is enforced at the application level through access control rules. The access decision depends on the user's role, clearance, and the classification level of the requested file.

The implemented policy includes the following rules:

- PUBLIC files can be accessed by users with sufficient clearance.
- SECRET files require a higher clearance level.
- USER accounts are restricted from reading SECRET-classified files.
- USER write operations are restricted to PUBLIC files.
- ADMIN accounts are permitted to perform administrative file operations according to the application policy.

The previously observed security tests confirmed that a USER account was denied access to a SECRET-classified file, while an ADMIN account could upload a SECRET-classified file successfully.

The implemented security label mechanism is an application-level access control model inspired by confidentiality-oriented security principles. It is not claimed to be a complete formal Bell-LaPadula implementation.

Evidence references:
- E29: Retrospective security test matrix.
- E15: JSON audit records from the simulated unauthorized access incident.
- E30: Incident Report.

## B.4 Kubernetes Security Hardening

The Kubernetes workload was hardened to reduce the risks associated with container execution and unnecessary access to Kubernetes resources.

The implemented hardening controls include:

- Non-root execution: the main application container runs as UID 1000 and GID 1000.
- `runAsNonRoot`: configured to prevent the main application container from running as root.
- `seccompProfile`: configured with `RuntimeDefault`.
- ServiceAccount token: automatic mounting disabled using `automountServiceAccountToken: false`.
- File permissions: application log directory ownership was verified for the non-root user.
- Storage permissions: a targeted initialization step was used to correct ownership of the application's metadata file.
- TLS credentials: mounted for server TLS configuration.

The runtime identity was verified as UID 1000 and GID 1000. The application log directory ownership was also verified. These checks support the verification of the main application's non-root execution configuration.

The storage permission initialization uses a narrowly scoped ownership correction for the metadata file rather than a recursive ownership change.

Evidence references:
- E23: Security context and deployment configuration.
- E24: Runtime identity verification.
- E25: Log directory permission verification.

## B.5 Storage and Persistence

The application uses Kubernetes persistent storage to retain file data beyond the lifecycle of an individual Pod.

Persistent storage is provisioned through the PersistentVolumeClaim named `dcsm-rpl-storage` in the `dcsm-rpl` namespace. The PVC was recorded as Bound with a capacity of 1Gi and access mode ReadWriteOnce.

The application Pod mounts the persistent storage volume for its storage operations. This separates the storage data from the temporary lifecycle of the application container.

The storage configuration supports persistence within the Kubernetes environment. However, the project does not claim that the PVC alone provides backup, disaster recovery, or protection against storage infrastructure failure.

Evidence references:
- E20: PersistentVolumeClaim status.
- E23: Deployment and storage-related security configuration.
- E17: Post-incident storage listing.

---

# C. Observability & Incident Response (CPMK 3)

## C.1 JSON Audit Logging

The application generates structured JSON audit logs to record security-relevant activities and access decisions.

The recorded audit events include information such as action, decision, reason, user, role, timestamp, and file-related information where applicable. The audit records provide information about successful and denied operations.

During the simulated unauthorized access incident, the audit log recorded a USER attempt to download a SECRET-classified file. The request was denied by the application's security label policy. The log entry records the decision and the reason for denial.

The audit logging mechanism supports security monitoring, incident analysis, and evidence collection. The recorded JSON log was reviewed as part of the incident response documentation.

Evidence references:
- E15: Recorded JSON audit log from the incident simulation.
- E28: Audit log verification summary.
- E30: Incident Report.

## C.2 Security Testing

Security testing was conducted to evaluate the application's authentication, authorization, and security label enforcement behavior.

The previously observed test results included the following scenarios:

1. Incorrect password authentication — PASS.
2. Invalid JWT token — PASS.
3. Missing bearer token — PASS.
4. USER upload to SECRET classification denied — PASS.
5. ADMIN upload to SECRET classification permitted — PASS.
6. USER listing restricted from SECRET-classified files — PASS.
7. USER direct download of SECRET-classified file denied — PASS.

These results indicate that the application enforced the tested authentication, authorization, and file classification restrictions under the recorded test conditions.

The test results are documented retrospectively in the evidence matrix. They represent previously observed test outcomes and are not claimed as newly executed tests during report preparation.

Evidence reference:
- E29: Security test matrix.
- E15: JSON audit log from the incident simulation.
- E30: Incident Report.

## C.3 Integrity Verification

File integrity verification was performed using the SHA-256 hashing algorithm during the previously observed end-to-end file operation test.

The test involved uploading a file, listing stored files, downloading the uploaded file, comparing the SHA-256 hash values, and deleting the test file.

The recorded hash values were:

- Upload SHA-256: `522d629be7962b6f05505b7909990d255c4b8ea0fcb175bc81e676263364c19c`
- Download SHA-256: `522d629be7962b6f05505b7909990d255c4b8ea0fcb175bc81e676263364c19c`

The upload and download hash values matched, and the previously observed integrity verification result was True. The test file was subsequently deleted successfully.

This result supports the integrity verification of the tested file during the recorded operation. It does not establish the integrity of all stored files or provide continuous integrity monitoring.

Evidence reference:
- E27: Archived SHA-256 end-to-end test result.

## C.4 Incident Response Summary

A simulated security incident was conducted to evaluate the application's response to an unauthorized access attempt.

The scenario involved a USER account attempting to download a SECRET-classified file. The application denied the request according to the security label policy, and the event was recorded in the JSON audit log.

The incident response process was documented using the following stages:

- Detection: the unauthorized access attempt was identified through the JSON audit log.
- Analysis: the audit record was reviewed to identify the user, requested operation, target file, and denial reason.
- Containment: the demonstration file was removed by the ADMIN account after the simulation.
- Recovery: post-simulation health validation confirmed that the application Pod remained Running and Ready with zero restarts. This was a post-simulation health check, not recovery from an actual outage.
- Reporting: the incident details, evidence, actions, and limitations were documented in the Incident Report.

The simulation demonstrated the application's tested access restriction and the availability of audit records for incident analysis. It was a controlled simulation and not a real security incident.

Evidence references:
- E15: JSON audit log.
- E16: Pod health status.
- E17: Post-incident storage listing.
- E30: Incident Report.

---

# D. Evaluation, Limitations & Conclusion

## D.1 Evaluation

The project successfully deployed the secure file storage application in a Kubernetes environment and documented the implementation and verification of selected security controls.

The evaluation is based on the deployment evidence, previously observed functional and security test results, audit records, integrity verification, and incident simulation.

The evaluated results include:

- Kubernetes deployment: the application Deployment was observed with one ready replica.
- Persistent storage: the PVC was observed in Bound state with 1Gi capacity.
- Secure communication: the application was configured for gRPC communication using mutual TLS (mTLS).
- Authentication and authorization: previously observed tests verified rejection of invalid credentials and unauthorized requests.
- Security labels: the tested USER access to SECRET-classified data was denied.
- Workload hardening: non-root execution and selected Kubernetes security settings were verified.
- Observability: structured JSON audit records were reviewed.
- Integrity: the recorded upload and download SHA-256 hashes matched.
- Incident response: the simulated unauthorized access attempt was denied, recorded, and documented.

The results demonstrate that the implemented and tested controls operated as expected under the recorded test conditions. The evaluation is limited to the available evidence and the scope of testing conducted.

## D.2 Limitations

The project has several limitations that should be considered when interpreting the implementation and test results.

- NetworkPolicy enforcement was not independently verified in the current cluster networking environment.
- The security label mechanism is implemented at the application level and is not a complete formal Bell-LaPadula implementation.
- The security test matrix documents previously observed results; not all tests were re-executed during report preparation.
- The incident response scenario was a controlled simulation, not a real security incident.
- Recovery validation was limited to post-simulation application health checking. An actual outage recovery procedure was not demonstrated.
- Persistent storage was tested within the deployed environment, but backup and disaster recovery capabilities were not demonstrated.
- The integrity test verified the SHA-256 hash of a specific test file during a recorded upload and download operation. It does not represent continuous integrity monitoring of all stored files.

These limitations define the scope of the project's demonstrated capabilities and identify areas for further improvement.

## D.3 Conclusion

This project successfully migrated and deployed the secure distributed file storage application into a Kubernetes environment. The deployment used Kubernetes resources including a Deployment, Service, PersistentVolumeClaim, Secret, and NetworkPolicy.

The project implemented and documented security controls involving authentication, authorization, file security labels, mutual TLS communication, non-root container execution, selected Kubernetes hardening measures, and structured JSON audit logging.

Previously observed test results demonstrated the denial of unauthorized access to SECRET-classified files and successful SHA-256 integrity verification for a tested file. A simulated incident response scenario was also conducted and documented using the Detection, Analysis, Containment, Recovery validation, and Reporting stages.

The project demonstrates the practical application of Kubernetes deployment and selected security controls for a secure file storage service. The documented limitations provide a basis for further improvements, particularly in NetworkPolicy enforcement verification, backup and recovery, and expanded testing.

Overall, the project achieved its demonstrated objectives within the scope of the implementation, available evidence, and recorded testing.

---

# Appendix A - Evidence References

The following evidence files were collected and verified within the project workspace.

| Evidence ID | File | Description | Status |
|---|---|---|---|
| E15 | `incident-response/E15-audit-log.jsonl` | JSON audit records from the incident simulation | Verified |
| E16 | `incident-response/E16-pod-health.txt` | Post-simulation Pod health | Verified |
| E17 | `incident-response/E17-containment-storage.txt` | Post-incident storage listing and containment check | Verified |
| E18 | `deployment/E18-deployment-status.txt` | Deployment status | Verified |
| E19 | `deployment/E19-service-status.txt` | Kubernetes Service status | Verified |
| E20 | `deployment/E20-pvc-status.txt` | PersistentVolumeClaim status | Verified |
| E21 | `deployment/E21-pod-status.txt` | Pod status and runtime details | Verified |
| E22 | `deployment/E22-rollout-status.txt` | Rollout verification | Verified |
| E23 | `security/E23-security-context.txt` | Deployment security configuration | Verified |
| E24 | `security/E24-runtime-identity.txt` | Runtime UID and GID verification | Verified |
| E25 | `security/E25-log-directory-permission.txt` | Log directory ownership verification | Verified |
| E26 | `security/E26-networkpolicy-status.txt` | NetworkPolicy resource status | Verified; enforcement not independently verified |
| E27 | `integrity/E27-sha256-e2e-result.txt` | Archived SHA-256 end-to-end test result | Verified; retrospective record |
| E28 | `observability/E28-audit-verification.txt` | Audit log verification summary | Verified; retrospective summary |
| E29 | `testing/E29-security-test-matrix.txt` | Security test matrix | Verified; retrospective record |
| E30 | `incident-response/E30-incident-report.md` | Incident Report | Verified |

Evidence files are located in the project's `evidence/` directory. The evidence index is available in `evidence/README.md`.

Verification status reflects the documented file collection and readback verification. Retrospective evidence is explicitly identified and does not imply fresh test execution during report preparation.

---

# Appendix B - AI Usage Disclosure and Prompt Appendix

## AI Usage Disclosure

AI assistance was used during the development, troubleshooting, documentation, and report preparation of this project.

The AI tool used was ChatGPT (GPT-6). AI assistance included:
- Providing technical guidance for Kubernetes deployment and troubleshooting.
- Explaining Kubernetes resources and selected security controls.
- Suggesting commands for configuration checks and evidence verification.
- Assisting with organization and interpretation of previously observed test results.
- Drafting and refining sections of the project report and Incident Report.
- Assisting in organizing evidence documentation.

## Student Responsibilities and Verification

The student performed the practical implementation, executed commands in the project environment, observed command outputs, collected project evidence, and reviewed the documentation.

Technical claims in this report are based on recorded implementation results, previously observed test outputs, and evidence files available in the project workspace. AI-generated suggestions were used as assistance and were not treated as proof of successful implementation without corresponding verification or recorded evidence.

The student remains responsible for the implementation, interpretation of test results, accuracy of the report, and final submission.

## Prompt Appendix

The following prompt categories represent the types of AI assistance used during the project. They are categorized summaries, not a complete verbatim transcript of every prompt used.

- Kubernetes deployment and troubleshooting assistance.
- Security hardening and configuration guidance.
- Authentication, authorization, and security label explanation.
- Evidence organization and verification assistance.
- Report section drafting and revision.
- Incident response documentation assistance.

The exact historical prompts are not reproduced comprehensively in this appendix. This section is therefore a categorized disclosure of AI usage rather than a complete verbatim prompt log.

## AI Usage Limitation

AI assistance did not replace the student's practical implementation and verification activities. The report distinguishes recorded evidence from retrospective summaries and documented limitations.

# Incident Report (D3)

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

