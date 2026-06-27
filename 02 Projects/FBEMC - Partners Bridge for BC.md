---
type: project
status: active
client: French Broad EMC
area: Business Central / AL
priority:
next_action:
created: "{{date}}"
updated: "{{date}}"
---

# FBEMC - Partners Bridge for BC

## Goal
Migrate/replace legacy NAV 2009 scheduled integrations that process Partners data into Business Central.

## Current Status
Existing process drains staging/job tables and creates Business Central records including job information, staking sheet headers, and staking sheet lines.

## Decisions Made
- Keep logic clear around staging table processing.
- Handle incoming null/NULL values before validation into BC fields.
- Job Task creation logic needs to be based on staking sheet quantities.

## Technical Notes
- Qty New should trigger/create CONST task.
- Qty To Retire should trigger/create RETIRE task.
- Item pricing should come from the Item Card.
- Fields should be validated into BC, not blindly assigned.
- Null-like incoming values should become blank values in BC.

## Open Questions
- Should job task/job planning line generation live in the existing codeunit or a separate helper codeunit?
- What exact fields need to map from staking sheet line to job planning line?

## Next Actions
- [ ] Document staging table structure
- [ ] Document staking sheet header/line fields
- [ ] Document Job Task creation rules
- [ ] Document Job Planning Line creation rules

## Related Notes
- [[French Broad EMC]]
- [[FBEMC - Job Planning Line Creation]]
- [[Business Central Jobs]]
- [[AL Development]]