# Stage 5. Confirm, diagnose, and recheck findings

Read all of [Defect diagnosis](defect-diagnosis.md) and the related cases, evidence, findings, and rechecks in report §§7 and 10. Enter from any stage. Follow existing recheck permissions.

## Findings before formal case design

Only create missing records. Preserve existing files and sections.

1. Capture first occurrence time, stage, environment, action, symptom, and evidence immediately. Mark unknown expectations, IDs, or causes Unverified.
2. Use the agreed location and format. If using the [report template](../templates/test-report.md), read its introduction and §§0–2, 4, 7, and 10 with subsections. Create a run ID, In progress status, scope, environment, case table, findings, and rechecks. Mark incomplete analysis pending.
3. Add a missing case for the actual check with prerequisites, action, expectation or gap, result, evidence, and finding ID. Record an observation if evidence is insufficient. Separate future reproduction or supplemental cases as Not run or Blocked.
4. If needed, read the [progress template](../templates/test-progress.md) introduction and §§1 and 3. Save the event and checkpoint. Reread both files. Stages 2 and 3 must extend these records while preserving IDs and evidence.
5. If the destination is missing or unwritable, request minimal help and provide a copyable first record clearly marked unsaved. Pause new spending and mutations. Reuse an agreed writable location.

## Procedure

Follow [Defect diagnosis](defect-diagnosis.md).

1. Preserve first evidence and shortest reproduction steps. Under §2.1 distinguish symptom, business outcome, and attribution. Labels and conventions alone cannot prove a rule. Document uncertain expectations and continue independent assertions.
2. Ask what establishes the expectation, whether prerequisites hold, whether tool error is ruled out, and how users are affected. Classify as confirmed defect (BUG), observation (OBS), suggestion (SUG), or environment issue (ENV).
   - For apparent nonresponse check role, destination, intended action, URL fragment, focus, visible region, overlay, or download. Use normal keyboard navigation if scrolling fails. Record tool limits. Repeated clicks cannot prove correct targeting.
   - Separate old and new samples by build, ID, and outcome. One old record cannot establish broader impact or a data format cause.
3. Rate actual impact as Critical, High, Medium, Low, or Informational.
4. Trace console → request → response → data → environment → source. Identify the earliest observed discrepancy. Establish root cause and ownership separately.
5. Cite evidence for verified facts, responsible layer and location (file and line where possible), specific fix direction, and verification. When unresolved, write “Diagnosis pending”, missing proof, and next check. For contradictions, state what each observation proves under its conditions and select a minimal distinguishing check. Preserve original failure criteria and material prerequisites in retests. State any user outcome still unverified.
6. Check all IDs including closed entries. Use distinct IDs for distinct findings. Reuse the original for rechecks and append time, object, and evidence. Follow stage 0. If unspecified, after initial testing ask whether to recheck all, selected, or none. Repairs require separate permission.

A linked confirmed violation makes the case Failed. Separate measurements from observation intervals and code correlations. Historical defects without retests remain untested.

## Next

Save and synchronize linked records. Resume the originating stage and step, including early planning work. Return to the original case for stage 4. Enter [stage 6](stage-6-delivery.md) only when stop conditions hold.
