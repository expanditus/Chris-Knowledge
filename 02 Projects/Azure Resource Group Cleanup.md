---
type: project
status: active
client:
area: Azure / Entra
priority:
next_action:
created: "{{date}}"
updated: "{{date}}"
---

# Azure Resource Group Cleanup

## Goal
Document and resolve Azure resource group deletion blockers, especially when external tenants, B2C, locks, hidden resources, or unsupported resource types prevent deletion.

## Current Status
Need a reusable cleanup checklist and support-ticket notes for cases where Azure portal deletion fails.

## Common Blockers
- Resource locks
- Hidden resources
- Deleted or orphaned external tenant resources
- Azure Arc resources
- Unsupported move/delete dependencies
- Permission or role assignment issues
- Provider/service backend errors

## Useful Error Codes
- AADB2C90063
- ResourceMoveValidationFailed
- ResourceMoveNotSupported

## Next Actions
- [ ] Create Azure Resource Group Decommission Checklist
- [ ] Create note for B2C/external tenant deletion issue
- [ ] Create note for Azure Arc move-not-supported issue
- [ ] Document what to select when opening Microsoft support ticket

## Related Notes
- [[Azure - Delete Resource Group Blocked by External Tenant]]
- [[Azure - Resource Move Not Supported]]
- [[Entra ID]]