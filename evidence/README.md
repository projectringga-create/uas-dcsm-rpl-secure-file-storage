# DCSM RPL UAS - Evidence Index

## Deployment
| Evidence ID | Evidence | Status | File |
|---|---|---|---|
| E18 | Deployment status, image 1.0.1 | VERIFIED | deployment/E18-deployment-status.txt |
| E19 | Service status, port 50051 | VERIFIED | deployment/E19-service-status.txt |
| E20 | PVC status, Bound 1Gi | VERIFIED | deployment/E20-pvc-status.txt |
| E21 | Pod status, Running 1/1, restart 0 | VERIFIED | deployment/E21-pod-status.txt |
| E22 | Deployment rollout status | VERIFIED | deployment/E22-rollout-status.txt |

## Security
| Evidence ID | Evidence | Status | File |
|---|---|---|---|
| E23 | Deployment security context and hardening configuration | VERIFIED | security/E23-security-context.txt |
| E24 | Runtime identity UID/GID 1000 | VERIFIED | security/E24-runtime-identity.txt |
| E25 | Log directory ownership and permissions | VERIFIED | security/E25-log-directory-permission.txt |
| E26 | NetworkPolicy existence and selector | VERIFIED | security/E26-networkpolicy-status.txt |

NetworkPolicy enforcement is not independently verified in the current CNI environment.

## Incident Response
| Evidence ID | Evidence | Status | File |
|---|---|---|---|
| E15 | Audit log JSON, simulated unauthorized SECRET download DENY | VERIFIED | incident-response/E15-audit-log.jsonl |
| E16 | Pod health after incident simulation | VERIFIED | incident-response/E16-pod-health.txt |
| E17 | Storage state after ADMIN cleanup | VERIFIED | incident-response/E17-containment-storage.txt |

## Testing
Evidence pending consolidation:
- Authentication tests
- Authorization tests
- Security label tests
- File operations
- SHA-256 integrity

## Observability
Evidence pending consolidation:
- JSON audit logging
- Audit event verification

## Integrity
Evidence pending consolidation:
- Upload/download SHA-256 comparison

## Documentation
Evidence pending:
- Incident Report
- AI usage disclosure and prompt appendix
- Final report references

## Evidence Integrity Note
Evidence marked VERIFIED has been saved locally and its contents were checked.
Other evidence items must not be considered locally archived until their files are verified.

## Integrity
| Evidence ID | Evidence | Status | File |
|---|---|---|---|
| E27 | E2E upload/download SHA-256 integrity verification | VERIFIED (archived prior test result) | integrity/E27-sha256-e2e-result.txt |

SHA-256 upload and download values matched in the previously observed E2E test.

## Observability
| Evidence ID | Evidence | Status | File |
|---|---|---|---|
| E28 | JSON audit log verification summary referencing E15 | VERIFIED | observability/E28-audit-verification.txt |

Raw JSON audit events are archived in incident-response/E15-audit-log.jsonl.

## Testing
| Evidence ID | Evidence | Status | File |
|---|---|---|---|
| E29 | Security test matrix, 7 previously observed PASS scenarios | VERIFIED (retrospective record) | testing/E29-security-test-matrix.txt |

Evidence limitation:
E29 consolidates previously observed test results and is not a new test execution.
Original raw test outputs are not consolidated here.

## Documentation
| Evidence ID | Evidence | Status | File |
|---|---|---|---|
| E30 | Incident Response Report (simulated unauthorized SECRET access) | VERIFIED | incident-response/E30-incident-report.md |

Incident report is based on the observed simulation and archived evidence E15-E17.
