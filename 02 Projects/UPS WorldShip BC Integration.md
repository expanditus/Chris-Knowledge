---
type: project
status: active
client:
area: BC / Azure / Integration
priority:
next_action:
created: "{{date}}"
updated: "{{date}}"
---

# UPS WorldShip BC Integration

## Goal
Move the legacy NAV 2009 WorldShip integration to Business Central SaaS using Azure components.

## Current Status
Design direction: Business Central release action sends shipping requests through Azure Functions and Service Bus. WorldShip/SQL side processes the request and sends tracking updates back.

## Decisions Made
- Use Azure Functions + Service Bus.
- Use queues for shipping requests and tracking updates.
- Trigger outbound shipping request from Sales Order Release.
- Use object range 90100–90299.
- Use a Business Central setup page for endpoint/key/default service settings.

## Technical Notes
- Queue: shipping-requests
- Queue: tracking-updates
- Setup page: DT Shipping Setup
- Codeunit: DT Ship Outbox Client
- Need to handle duplicate GUID/message issues.

## Open Questions


## Next Actions
- [ ] Confirm current state of BC extension
- [ ] Confirm Function App endpoints and keys
- [ ] Confirm inbound tracking update process
- [ ] Document final deployment steps

## Related Notes
- [[Business Central]]
- [[Azure Functions]]
- [[Azure Service Bus]]