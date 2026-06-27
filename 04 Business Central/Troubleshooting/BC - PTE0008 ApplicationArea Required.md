---
type: fix
system: Business Central
area: AL Development
client:
error_code: PTE0008
status: unverified
created: "{{date}}"
updated: "{{date}}"
---

# BC - PTE0008 ApplicationArea Required

## Symptom

The AL build fails because one or more page fields, actions, or controls do not have an `ApplicationArea` property.

## Error Message

```text
PTE0008 Field '...' must have a value for the ApplicationArea property so that they are visible to users.
```

Example:

```text
Error: PTE0008 Field 'Circuit' must have a value for the ApplicationArea property so that they are visible to users.
Error: PTE0008 Field 'Map' must have a value for the ApplicationArea property so that they are visible to users.
Error: PTE0008 Field 'Grid' must have a value for the ApplicationArea property so that they are visible to users.
```

## Cause

From newer Business Central runtimes, page controls and actions need an `ApplicationArea` so Business Central knows which users should see them.

This usually happens when:

- A field was added to a page without `ApplicationArea`
- An action was added without `ApplicationArea`
- An older object was moved to a newer runtime
- The app does not define a default `ApplicationArea`

## Fix

Add `ApplicationArea` to the field, action, group, part, or control that is causing the error.

Most common fix:

```al
ApplicationArea = All;
```

Example field:

```al
field("Circuit"; Rec."Circuit")
{
    ApplicationArea = All;
}
```

Example action:

```al
action(MyAction)
{
    ApplicationArea = All;
    Caption = 'My Action';

    trigger OnAction()
    begin
        // action logic
    end;
}
```

## Alternative Fix

If appropriate, define a default `ApplicationArea` at the app level.

In `app.json`, add or confirm:

```json
{
  "applicationArea": "All"
}
```

Only use this if it fits the app design and runtime version.

## Verification

- The app compiles successfully.
- The fields/actions appear in Business Central as expected.
- No remaining `PTE0008` errors exist in the build output.

## Related Notes

- [[AL Development]]
- [[AL-Go Common Errors]]
- [[Business Central]]