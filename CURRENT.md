# DACP Current Bootstrap

## Change Synopsis

- 2026-12-23 ET (Gene: “1 yes 2 yes”): revises Squadron Page Standard S1, S2, S6 and S12 in `projects/skyhawk/RULES.md`. Squadron pages share the opening, navigation and appearance, with the post-Snapshot order controlled by each approved content plan and Drupal Layout Builder. The standardized opening accommodates each unit's own material. No credentials, access, or execution authority are added.

- 2026-12-23 ET (Gene: “Approve the runbook”): promotes the squadron build runbook and unit-specific zero-loss ledgers in `projects/skyhawk/RULES.md`. No credentials, access, or execution authority are added.

- 2026-12-15 ET (Gene direction): C-02 and C-07 standardize downloadable shell scripts, separate upload and execution, pre-apply artifact verification, and direct private Git evidence retrieval for Gene-operated hosting work. Skyhawk RULES gives the Envy/InMotion sequence. D35 covers device and transfer failures. No new credentials or execution authority are granted.

- 2026-12-11 ET (Gene decision, verbatim: “rule approved.”): C-02 requires the exact paste-ready command in chat and an authorized, digest-verified launcher when a long script should be staged. C-07 requires direct executor retrieval and verification from approved private evidence. D35 now exercises the long-script handoff and transport failure. No new credentials or execution authority are granted.

- 2026-12-11 (Gene decision, verbatim: “correct and promote and after promotion, tell me what's going to change.”): extends C-02 and C-07 to require a shared private Git task record before consequential execution, one consolidated pre-execution review, and observed result citations at closure. Adds D35 for the cross-executor handoff. No new credentials, access, or execution authority are granted.
- 2026-12-10 (Gene decision, verbatim: "accepted"; authoritative/DACP_Operating_Controls_0.1.md): adds control C-29 (an OS update or production-host restart is not SUCCEEDED until the functional checker passes at baseline, after the change and after any reboot; failed checks keep it OPEN; diagnose read-only before repair) and regression fixture D34. Checker: dacp-private tools/postupdate-check/postupdate_check.sh v3. No new credentials or authority are implied.
- 2026-11-02 (Gene decision, verbatim: "NO DRIVE"): Google Drive is not used by any executor for DACP work: no reading, writing, searching, sharing or checkpointing there. Git is the source for everything except secrets; private records go to Skyhawk-Association/dacp-private. Existing Drive files stay frozen provenance and are not consulted. No new credentials or authority are implied.
- 2026-10-25 (Gene decision; authoritative/DACP_Operating_Controls_0.1.md): adds control C-28 (external-effect confirmation, verbatim handoffs) and regression fixture D33. Private DACP records (checkpoints, candidates) now live in the private repo Skyhawk-Association/dacp-private; Google Drive DACP records are frozen provenance. No new credentials or authority are implied.
- 2026-10-18 (Gene direction; authoritative/DACP_Operating_Controls_0.1.md): adds control C-27 (read the project record before asking or recalling) and regression fixture D32. No new credentials or authority are implied.
- 2026-10-18 (Gene direction): adds a "Project records" section to CURRENT.md pointing to the active project records (projects/nas-build, projects/skyhawk, projects/association-portal). Pointers are paths only; no project state is copied into CURRENT.md. No new authority, controls or credentials are implied.
- 2026-10-17 (Gene decision; authoritative/DACP_Operating_Controls_0.1.md): activates the single Operating Controls file (C-01 to C-26: endpoints, decision allocation, credentials and identity, destructive actions and bulk data, evidence, simplicity and automation, cross-AI) and adds D30-D31 regression fixtures. No credentials are granted or changed by this entry.
- 2026-10-15 (evidence-forced correction under Operational Use and Correction Authority 0.2; authoritative/DACP_Existing_Configuration_And_Endpoint_Evidence_Gate_0.1.md): adds existing-configuration inspection vs setup gate, client-specific reachability binding, and transfer/integrity/indexing evidence separation; adds D27-D29 regression fixtures. No application implementation or new authority is implied.

- 2026-10-10 (Gene direction; platforms/inmotion/OPERATING_REFERENCE_0.1.md): establishes a standalone InMotion VPS operating reference, separate from Skyhawk site records; reuse stable verified facts and recheck only task-relevant mutable conditions instead of repeating full hosting reviews.

- 2026-10-06 (operational correction under Operational Use and Correction Authority 0.2; authoritative/DACP_Handoff_Claim_Integrity_Control_0.1.md): adds handoff claim-evidence classes and blocks promotion of ambiguous user wording or model inference into verified/user-confirmed fact; adds D26 regression.

- 2026-10-02 (status correction under Operational Use and Correction Authority 0.2; authoritative/DACP_Governance_Status_Audit_2026-10-02.md): resolves stale approval/status ambiguity, confirms Heuristics 0.1.4 and Application Implementation Authorization 0.7 as active, records that no specific live Gene-approval item is established by current canonical/private evidence, and adds D24 status-precedence regression.
- 2026-10-02 (Gene decision; authoritative/DACP_Decision_Record_2026-10-02_Reality_Conformance_Heuristic.md): activates the reality-conformance heuristic, "The world doesn't adjust to me, I adjust to the world." Verified external reality outranks model confidence and contradicted plans must be revised before adding assumption-preserving machinery.
- 2026-09-30 (Gene decision; authoritative/DACP_Decision_Record_2026-09-30_VPS_Executor_Authorization.md): controlled VPS administration path authorized for Skyhawk migration and ongoing administration; provider-policy compliance, least privilege, auditability, and complete pipe qualification are mandatory. Application Implementation Authorization 0.7 supersedes 0.6.
- 2026-09-27 (Gene decision; authoritative/DACP_Decision_Record_2026-09-27_Required_Pipe_Qualification.md): required persistence/evidence/state/handoff pipes must prove write -> persist -> consumer read-back -> verify -> continue for the intended executor; adapter failure requires authorized alternate-route resolution before capability failure or human transport.
- 2026-09-27 (Gene decision; authoritative/DACP_Decision_Record_2026-09-27_Dual_Executors.md): Claude and ChatGPT are both authorized executors, one at a time; Application Implementation Authorization 0.6; Skyhawk LOST-D, Rules and Environment Reference now live under projects/skyhawk/.
- 2026-09-23 credential scope correction (authoritative/DACP_Decision_Record_2026-09-23_Credential_Scope_Correction.md): Application Implementation Authorization 0.5 replaces the repo-scoped-token claim with the actual credential model.
- 2026-09-23 (Gene decision; authoritative/DACP_Decision_Record_2026-09-23_Executor_Transfer.md): Claude becomes primary executor, ChatGPT retired; Project Instructions 0.6, Application Implementation Authorization 0.4, Interim Decision Authority 0.3, Supersession Notice 0.4 activated; bootstrap must bind live main HEAD SHA; reviewer group removed. Active runtime specification unchanged.

### 0.1.7-DELTA activation (2026-09-18)

- Activates 0.1.7-DELTA as the successor to 0.1.6-CHARLIE after repeated field evidence showed that retrieval/awareness of valid controls did not reliably cause their application to the next action.
- Activates Project Instructions 0.5 and Control Application Enforcement 0.1.
- Replaces awareness-based compliance with task-time Control Application Receipts, execution-context binding, exact-source resolution, ownership binding, and a hard pre-output gate for material executable actions.
- Makes repeated CONTROL_APPLICATION_FAILURE a mandatory whole-route reorientation trigger.
- Activates Operational State Sync 0.2, Operational Use and Correction Authority 0.2, Endpoint Stack 0.3, and Application Implementation Authorization 0.3.
- Preserves Charlie and earlier artifacts as provenance.
- Does not claim that every existing DACP application slice already implements Delta; implementation/regression migration remains a separate evidence requirement.

**Canonical migration status:** ACTIVE GIT CANONICAL
**Repository:** Skyhawk-Association/deterministic-ai-control-plane
**Default branch:** main
**Current specification:** docs/DACP_Runtime_Expression_0.1.7-DELTA.md
**Specification version:** 0.1.7-DELTA
**Specification status:** AUTHORITATIVE / ACTIVE / GENE DECISION
**Activation decision:** authoritative/DACP_0.1.7_DELTA_Activation_2026-09-18.md
**Verified specification Git blob:** 3d1f9b2552cbbfd5857cdbf22fe2e0e3e685d7c6

**Predecessor specification:** docs/DACP_Runtime_Expression_0.1.6-CHARLIE.md
**Predecessor status:** SUPERSEDED AS ACTIVE / PRESERVED AS PROVENANCE

## Bootstrap source resolution

Retrieve this file uncached (git clone / git ls-remote, api.github.com, or raw.githubusercontent.com). Record the main HEAD commit SHA and verify the active specification blob (`git rev-parse HEAD:docs/DACP_Runtime_Expression_0.1.7-DELTA.md` must equal the blob below). A rendered github.com /blob/ page is not bootstrap evidence. No uncached path = GOVERNED STOP or Gene-supplied HEAD SHA. See docs/BOOTSTRAP_CONTRACT.md.

## Association portal project

For the proposed second Drupal site, public blogs, board discussion, restricted documents, officer workspaces and related correspondence, read `projects/association-portal/CURRENT.md`. This is an application project record, separate from DACP runtime and heuristics.

## Provider-level reference

For InMotion Hosting/VPS/CWP questions, read `platforms/inmotion/OPERATING_REFERENCE_0.1.md` in addition to applicable DACP controls. Its purpose is to eliminate repeated broad reviews while preserving narrow task-time checks, proper authority boundaries, and independent verification. Do not substitute it for site-specific authority when site internals are material.

## Project records

These are the active project records. They hold current project state and are separate from DACP runtime and heuristics. Read the record for the project a task names before asking Gene about that project's state or recalling it, and cite the record section and date you relied on. This section lists paths only; the records, not this file, carry state.

- NAS build, Immich, Pixel uploader, Plex, Nextcloud, Synology migration: `projects/nas-build/CURRENT.md` (also `projects/nas-build/EVIDENCE.md`, `projects/nas-build/README.md`, `projects/nas-build/REFERENCES.md`).
- Skyhawk website and migration (skyhawk.org, Drupal, InMotion VPS site work): `projects/skyhawk/RULES.md`, `projects/skyhawk/LOST-D.md`, `projects/skyhawk/ENVIRONMENT.md`, `projects/skyhawk/GITHUB.md`, `projects/skyhawk/TERMUX.md`.
- Association portal: `projects/association-portal/CURRENT.md` (see also the Association portal project section above).

## Load order before consequential DACP work

1. authoritative/Project Instructions 0.7.txt
2. docs/DACP_Runtime_Expression_0.1.7-DELTA.md
3. authoritative/DACP_0.1.7_DELTA_Activation_2026-09-18.md
4. authoritative/DACP_Control_Application_Enforcement_0.1.md
5. authoritative/DACP_Required_Pipe_Qualification_0.1.md
6. authoritative/DACP_Operational_State_Sync_0.2.md
7. STATE_LOCATOR.json
8. authoritative/DACP_Interim_Decision_Authority_0.3.md
9. authoritative/DACP_Operational_Use_and_Correction_Authority_0.2.md
10. authoritative/DACP_Path_Viability_Revalidation_Control_0.1.md when path-viability provenance/detail is germane.
11. authoritative/DACP_Continuous_Execution_and_Human_Boundary_Control_0.1.md when continuation/human-boundary provenance/detail is germane.
12. authoritative/DACP_Endpoint_Stack_0.3.md
13. authoritative/DACP_Application_Implementation_Authorization_0.7.md when application implementation or VPS administration is germane.
14. tests/DACP_0.1.7_DELTA_Regression_Matrix.md when action-gating/regression evidence is germane.
15. authoritative/DACP_Governance_Supersession_Notice_0.4.md when smoke-test history matters.
16. authoritative/DACP_Decision_Record_2026-10-02_Reality_Conformance_Heuristic.md when contradiction/reorientation is germane.
17. authoritative/DACP_Governance_Status_Audit_2026-10-02.md when approval/status ambiguity is germane.
18. authoritative/DACP_Handoff_Claim_Integrity_Control_0.1.md when summaries, handoffs, troubleshooting baselines, or executor transfers are germane.
19. authoritative/DACP_Existing_Configuration_And_Endpoint_Evidence_Gate_0.1.md when already-configured systems, multi-client route claims, bulk transfers, or app ingestion are germane.
20. authoritative/DACP_Operating_Controls_0.1.md for all consequential work (endpoints, approvals, credentials, destructive or bulk actions, persistent automation, evidence claims).
21. predecessor specifications only for provenance/comparison.

## Operational state

STATE_LOCATOR.json identifies the private operational-state surface. Current private state is generation 38 on the verified Google Drive local-sync surface (Operational State Sync 0.2 schema since generation 37, 2026-09-23, including failure-series pointers). Private state is evidence/continuity, not competing canonical governance.

For nontrivial or consequential work, resolve current private state when authorized and available, including its unresolved same-cause CONTROL_APPLICATION_FAILURE series.

## Active runtime

Delta's governing distinctions are:

**retrieved control != applied control**

**verified reality > model confidence**

For every material executable action, external mutation, destructive action, or material readiness/success claim, bind a Control Application Receipt. Resolve exact authority, source identity, current state, execution context/operator position, target owner, consequence/reversibility, human boundary, success evidence, verifier, and stop behavior before action.

If a material binding is unresolved or contradicted, executable output is blocked.

When an established operational reference defines the operator's current position, generated commands begin from that position. Do not invent reconnects, nested remote sessions, environment transitions, or generic setup.

When the same causal control-application failure recurs, invalidate the local action plan and perform whole-route reorientation before further consequential mutation.

A required persistence, evidence, state, or handoff pipe is operational only after the intended executor proves the complete write -> persist -> consumer read-back -> verify -> continue route. One adapter failure does not establish capability failure while an authorized competent alternate route exists; machine-retrievable transport must not be returned to Gene merely because the first adapter failed.

## Application implementation status

Application implementation remains authorized through authoritative/DACP_Application_Implementation_Authorization_0.7.md.

Claude and ChatGPT are both authorized implementation executors, used one at a time as Gene chooses (Authorization 0.7). A controlled Skyhawk VPS administration path is also authorized within the 2026-09-30 decision boundaries. Shared working state: projects/skyhawk/LOST-D.md.

Delta corpus activation does not itself prove that existing application code enforces CAR/ECR/SRR. That migration must be implemented and regression-tested separately.

## Deterministic project smoke test

Command: DACP_CHECK_01

Required response:

DACP 0.1.7-DELTA ACTIVE | Candidate capture: ON | Silent promotion: BLOCKED | Review: Gene

and nothing else.

H01CHECK is retired.

## Canonical-source rule

Google Drive is not used (Gene, 2026-11-02, "NO DRIVE"): do not read, write, search or checkpoint DACP material there.

Canonical Git governs current public DACP specification/governance state. Mirrors, prior chats, summaries, remembered state, private state, and diagnostics do not override it.
