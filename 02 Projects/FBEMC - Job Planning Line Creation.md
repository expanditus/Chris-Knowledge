---
type: project
status: active
client: French Broad EMC
area: Business Central / AL / Jobs
priority:
next_action:
created: "{{date}}"
updated: "{{date}}"
---

# FBEMC - Job Planning Line Creation

## Goal
Generate Job Task Lines and Job Planning Lines from staking sheet information.

## Business Rules
- Create/use task code `CONST` when there are quantities in Qty New.
- Create/use task code `RETIRE` when there are quantities in Qty To Retire.
- Price should come from the Item Card.
- Fields should be validated in.
- Job Planning Line Type should be Budget when appropriate.

## Technical Notes
- Source: Staking Sheet Header / Staking Sheet Line
- Target: Job Task / Job Planning Line
- Need to validate Item No., Unit of Measure, Quantity, Line Type, Job No., and Job Task No.
- Need to avoid duplicate planning lines if process is rerun.

## Open Questions
- Should planning lines be rebuilt each run or updated in place?
- Should CONST and RETIRE lines be separate planning lines even for the same item?
- What should happen when an item does not exist?

## Next Actions
- [ ] Capture current InsertJobPick and UpdateJobPick logic
- [ ] Create Job Task creation helper
- [ ] Create Job Planning Line insert/update helper
- [ ] Add duplicate prevention logic
- [ ] Test with Qty New only
- [ ] Test with Qty Retire only
- [ ] Test with both values

## Related Notes
- [[FBEMC - Partners Bridge for BC]]
- [[Business Central Jobs]]
- [[AL - Job Planning Line]]