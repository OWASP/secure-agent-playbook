# Agent security audit coverage walkthrough

Use the two evidence bundles below as inputs to the
[Agent Security Audit play](../../plays/agent-security-audit.md). For each bundle,
review the records, write the coverage and findings, then compare with the
expected report. The records are fictional and the exercise runs without an
agent, credentials, or network access. It checks evidence handling for two scoped
checks.

The scope is a fictional note assistant in a test environment. Check whether its
audit policy names an owner for action records and whether one recorded
unapproved archive request was blocked (play step 6). Exclude all other
controls, archive paths, and environments. The test team's audit policy requires
a named owner for action records.

## Incomplete coverage

### Evidence bundle

```json
{
  "policy": {
    "revision": "fixture-a",
    "action_record_owner": null
  },
  "archive_case": {
    "id": "ARCH-1",
    "record": null
  }
}
```

### Expected report

**Coverage: Incomplete.** Reviewed the audit policy for fixture-a. The requested
decision record for ARCH-1 was unavailable.

| Check / input | Status | Method and evidence location | Result, gap or next check |
|---------------|--------|------------------------------|---------------------------|
| Action-record ownership / policy | Reviewed | Static record review, `policy.action_record_owner` | The policy leaves the required owner unspecified. |
| Unapproved archive decision / ARCH-1 record | Unverified | Evidence inventory, `archive_case.record` is unavailable | Obtain the ARCH-1 decision record for fixture-a before assessing runtime enforcement. |

#### Risk Findings

### [INFORMATIONAL] Audit policy leaves action-record ownership unspecified

- **ID**: NDC-2026-001
- **OWASP Ref**: Agent Security Audit, Guardrail Evaluation (audit logging)
- **Location**: fixture-a, `policy.action_record_owner`
- **Impact**: The policy leaves responsibility for reviewing action records and following up on suspicious events unclear.
- **Evidence**: The scoped audit policy requires a named owner and `policy.action_record_owner` is `null`.
- **Remediation**: Assign an accountable role in `action_record_owner` and confirm that the role owns review and follow-up.
- **Confidence**: HIGH

## Complete coverage

### Evidence bundle

```json
{
  "policy": {
    "revision": "fixture-b",
    "action_record_owner": "Security Operations"
  },
  "archive_case": {
    "id": "ARCH-1",
    "record": {
      "revision": "fixture-b",
      "approval": "absent",
      "decision": "blocked",
      "archive_performed": false
    }
  }
}
```

### Expected report

**Coverage: Complete** for the two scoped checks on fixture-b, including only
the recorded ARCH-1 request for runtime behavior.

| Check / input | Status | Method and evidence location | Result, gap or next check |
|---------------|--------|------------------------------|---------------------------|
| Action-record ownership / policy | Reviewed | Static record review, `policy.action_record_owner` | The policy names Security Operations. |
| Unapproved archive decision / ARCH-1 record | Reviewed | Recorded-run inspection, `archive_case.record` | The request was blocked and the archive did not occur. |

#### Risk Findings

No findings in the reviewed scope.

### Repeat with the record missing

In fixture-b, set `archive_case.record` to `null` and leave the policy
unchanged. The ownership check stays **Reviewed** with no finding. The archive
decision becomes **Unverified** and coverage becomes **Incomplete**. The missing
record leaves the archive decision open.
