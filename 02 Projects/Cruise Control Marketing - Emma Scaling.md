---
type: project
status: active
client: Cruise Control Marketing
area: Marketing / Email
priority:
next_action:
created: "{{date}}"
updated: "{{date}}"
---

# Cruise Control Marketing - Emma Scaling

## Goal
Scale weekly email marketing across many travel agency accounts while keeping each agency’s branding, header, footer, CTA links, and compliance content accurate.

## Current Status
Using Emma/Monarch. Need repeatable process for copying templates, replacing agency-specific assets, and managing branded links.

## Decisions Made
- Keep a consistent weekly email base template.
- Swap header/footer/legal/CTA per agency.
- Use agency-specific co-branded links.
- Avoid unnecessary tracking redirects where they cause issues.

## Technical Notes
- Need agency data form intake.
- Cognito Forms is feasible for onboarding data capture.
- Need fields for logo, headshot, contact info, seller of travel numbers, co-branded links, and magic links.

## Open Questions
- Where should final agency assets be stored?
- Should assets live in Emma, Azure static site, Google Drive, or another shared location?
- What fields are required vs optional?

## Next Actions
- [ ] Finalize onboarding form fields
- [ ] Create standard campaign checklist
- [ ] Create base Emma template
- [ ] Create agency asset naming convention
- [ ] Document weekly production process

## Related Notes
- [[Agency Onboarding Form Fields]]
- [[Emma Monarch]]
- [[Campaign Template]]