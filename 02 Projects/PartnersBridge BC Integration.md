---
type: project
status: active
client: French Broad / Uflex / Partners
area: Business Central Integration
priority: high
next_action: Finalize production deployment runbook and continue Job Task/Planning Line design
created: "2026-06-19"
updated: "2026-06-19"
---

# PartnersBridge – Business Central / Partners SQL Integration

## Goal

Build and productionize a bridge between **Microsoft Dynamics 365 Business Central SaaS** and the on-premise **Partners SQL interface database**.

The bridge supports two primary integration paths:

1. **Outbound job number queue**
   - Business Central creates placeholder planning jobs.
   - BC writes queue rows to the custom **Job No FBE** table.
   - The .NET bridge exports those rows into SQL `dbo.JobNo`.
   - The bridge marks the BC queue rows as exported.

2. **Inbound released job payload**
   - Partners writes released job data into SQL `dbo.Job2` and `dbo.StakingSheetLine2`.
   - The .NET bridge reads those SQL tables and posts payloads to BC.
   - BC stores the payload in **Partner Released Payload** table 75590.
   - BC processor stages data into BC `Job2` and `Staking Sheet Line 2 FBE` tables.
   - Existing BC/NAV conversion code continues processing from those staging tables.

## Current Status

The core integration is working end-to-end in the test/sandbox environment.

### Confirmed working

- .NET 8 combined Worker Host builds successfully.
- Outbound exporter polls BC API endpoint:
  - `jobNoFBEAPI`
- Exporter inserts unexported BC job queue records into SQL:
  - `dbo.JobNo`
- SQL `dbo.JobNo` now stores the originating BC entry number in:
  - `[BC Entry No.]`
- Exporter PATCHes BC queue rows as exported after successful SQL insert.
- Inbound importer polls SQL:
  - `dbo.Job2`
  - `dbo.StakingSheetLine2`
- Inbound importer builds JSON payloads and posts to BC:
  - `partnerReleasedPayloadAPI`
- BC table 75590 **Partner Released Payload** receives and processes payloads.
- BC processor stages inbound data into:
  - BC `Job2`
  - BC `Staking Sheet Line 2 FBE`
- SQL idempotency table `dbo.IntegrationJobState` prevents reposting unchanged payloads.
- Serilog rolling logs are configured and working.
- NSSM service setup has been tested.
- SQL permissions were corrected for the service account.
- Inbound test job `JTEST01` posted successfully and appeared in BC.
- Null/string `"NULL"` handling needs to be normalized in BC JSON parsing helpers.

## Decisions Made

### Architecture

- Use **one combined .NET 8 Worker Host** with two background services:
  - `JobNoExportWorker`
  - `ReleasedJobImportWorker`
- Keep outbound and inbound logic in separate modules/projects.
- Use SQL as the interface point with Partners.
- Do not directly update Job Planning Lines during payload import.
- Stage inbound released job information into the existing BC/NAV-style staging tables.

### Outbound Job No Export

- Use BC API page:
  - Entity set: `jobNoFBEAPI`
- Use `SystemId` as the OData key.
- BC `Job No FBE` table tracks:
  - Exported to SQL
  - Exported to SQL At
  - Export Error
  - Export Attempt Count
- SQL `dbo.JobNo` keeps its own identity `[Entry No.]`.
- Add `[BC Entry No.]` to SQL `dbo.JobNo` instead of replacing SQL identity behavior.
- Treat duplicate SQL insert as success, then mark BC row exported.

### Inbound Payload Processing

- Use payload inbox pattern:
  - Table 75590 `Partner Released Payload`
  - API page 75590 `partnerReleasedPayloadAPI`
  - Processor codeunit 75590 `Partner Released Processor`
- Payload processing is synchronous during API insert.
- Successful payload rows show:
  - `Processed = true`
  - blank `Last Error`
- Failed payload rows stay in table 75590 for audit/troubleshooting.
- Reprocessing unchanged SQL data is controlled by `dbo.IntegrationJobState`.

### BC Processing Design

- Existing drain codeunits remain separate:
  - Job2 drain to Job
  - Staking Sheet Line 2 drain to final staking lines
- Recommendation is to keep them separate and optionally schedule/order them.
- Future Job Task/Planning Line generation should likely be a third step after the existing drains.

### Job Task / Job Planning Line Direction

Initial rule agreed:

- Create Job Task **CONST** if any staking data has **Quantity New**.
- Create Job Task **RETIRE** if any staking data has **Quantity Retired**.
- Planning line prices/costs should come from the Item card.
- Fields should be populated via `VALIDATE(...)` so BC executes normal business logic.

### OData Filtering

- BC OData Boolean filter on `exportedToSQL eq false` behaved inconsistently.
- Decision: exporter fetches recent rows ordered by `entryNo desc` and filters client-side where `ExportedToSql == false`.
- Increased fetch window to `Top = 500`.

### Authentication

- Certificate authentication was attempted.
- `Keyset does not exist` occurred due to Windows private key access issues.
- Interim decision: use **Client Secret** method again.
- Code supports both:
  - if `ClientCertThumbprint` exists, use certificate
  - otherwise use `ClientSecret`
- Long-term preferred option remains certificate auth once service account/private-key ACLs are handled.

### Windows Service

- Use **NSSM** to run the Host as a Windows service.
- Recommended deployment folder:
  - `C:\Services\PartnersBridge\`
- NSSM path:
  - `C:\Services\PartnersBridge\PartnersBridge.Host.exe`
- NSSM startup directory:
  - `C:\Services\PartnersBridge\`
- Serilog writes rolling logs.
- NSSM can also capture stdout/stderr.

### Logging

- Added Serilog to Host.
- Configured rolling daily log files.
- Inbound worker converted to `ILogger`.
- Exporter still has some console-style log output unless converted.
- Logs are relative to the service startup directory unless absolute path is configured.

## Open Questions

### Production Deployment

- Will SQL production server be local to the service host or remote?
- Will production use:
  - local service account,
  - domain service account,
  - SQL authentication,
  - or LocalSystem/machine account?
- Should the client secret be moved out of `appsettings.json` into a machine environment variable?
- Should certificate authentication be revisited before go-live?

### BC Job Scheduler / Drain Codeunits

- Confirm scheduling order:
  1. Job2 drain
  2. Staking Sheet Line 2 drain
  3. Future Job Task/Planning Line creation
- Confirm whether drain codeunits should remain separate or be wrapped by an orchestrator.
- Confirm whether existing `DELETEALL` behavior in drain codeunits is safe if headers/jobs are missing.

### Job Task / Planning Line Creation

Need final source and mapping details:

- Which table should drive planning creation:
  - final `Staking Sheet Line FBE`, or
  - staging `Staking Sheet Line 2 FBE`?
- Confirm exact final staking line schema:
  - Does final table store `Quantity New` / `Quantity Retired`, or separate lines with Work Type?
- Confirm whether planning lines should be rebuilt, upserted, or appended.
- Confirm whether manually edited planning lines should be preserved.
- Confirm if a custom marker field like `From Staking FBE` should be added to Job Planning Line.

### Null Handling

Partners data may include:
- JSON null
- string `"null"`
- string `"NULL"`
- other case variations

Need update BC JSON parsing helpers so these values become blank in BC.

## Technical Notes

### Repository / Solution Structure

Expected project structure:

```text
PartnersBridge.Host
PartnersBridge.JobNoExporter
PartnersBridge.ReleasedJobImporter
PartnersBridge.Shared
```

### Main Host Configuration

`PartnersBridge.Host/appsettings.json`

Key sections:

```json
{
  "InterfaceDb": {
    "ConnectionString": "Server=...;Database=UflexBCPartnersInterface;Trusted_Connection=True;Encrypt=True;TrustServerCertificate=True"
  },
  "BusinessCentral": {
    "TenantId": "...",
    "EnvironmentName": "Test",
    "CompanyName": "French Broad",
    "ODataEntitySet": "jobNoFBEAPI",
    "PayloadEntitySet": "partnerReleasedPayloadAPI",
    "ClientId": "...",
    "ClientSecret": "..."
  },
  "Bridge": {
    "JobNo": {
      "PollingSeconds": 30,
      "Top": 500,
      "NoRetry": true
    },
    "Inbound": {
      "PollingSeconds": 60,
      "TopJobs": 50
    }
  }
}
```

### SQL Tables

Primary SQL interface tables:

```text
dbo.JobNo
dbo.Job2
dbo.StakingSheetLine2
dbo.IntegrationJobState
```

`dbo.JobNo` includes:

```text
Entry No.       SQL identity primary key
Job No.         Job number from BC
Engineer        Person responsible / engineer
Date Created    BC date created
BC Entry No.    Originating BC Job No FBE Entry No.
```

### SQL Permissions

For service account:

```sql
GRANT SELECT, INSERT ON dbo.JobNo TO [ACCOUNT];
GRANT SELECT ON dbo.Job2 TO [ACCOUNT];
GRANT SELECT ON dbo.StakingSheetLine2 TO [ACCOUNT];
GRANT SELECT, INSERT, UPDATE ON dbo.IntegrationJobState TO [ACCOUNT];
```

### Inbound Idempotency

To force a repost for a job:

```sql
DELETE FROM dbo.IntegrationJobState
WHERE JobNo = '<JOBNO>';
```

To inspect inbound state:

```sql
SELECT JobNo, Status, RetryCount, LastProcessedAt, DATALENGTH(LastPayloadHash) AS HashBytes, LEFT(LastError, 200) AS LastError
FROM dbo.IntegrationJobState
ORDER BY LastProcessedAt DESC;
```

### BC API Endpoints

Endpoint format:

```text
https://api.businesscentral.dynamics.com/v2.0/{TenantId}/{EnvironmentName}/ODataV4/Company('{CompanyName}')/{EntitySet}
```

Current test examples:

```text
.../Company('French%20Broad')/jobNoFBEAPI
.../Company('French%20Broad')/partnerReleasedPayloadAPI
```

### Null Normalization Helper

Recommended BC processor logic should normalize JSON null and string `"null"` to blank:

```al
local procedure NormalizeNullText(Txt: Text): Text
var
    T: Text;
begin
    T := DelChr(Txt, '<>', ' ');
    if LowerCase(T) = 'null' then
        exit('');
    exit(Txt);
end;
```

Apply this inside:
- `GetTextField`
- `GetArrayText`
- any code/json helper that maps inbound values into text/code fields

### Safe JSON Text Conversion

Avoid direct calls like:

```al
Tok.AsValue().AsText()
```

Use defensive conversion helpers with `TryFunction` + `Tok.WriteTo(...)` fallback.

### Publish Command

From `PartnersBridge.Host` folder:

```powershell
dotnet publish .\PartnersBridge.Host.csproj -c Release -r win-x64 --self-contained false
```

If publishing from solution root:

```powershell
dotnet publish .\PartnersBridge.Host\PartnersBridge.Host.csproj -c Release -r win-x64 --self-contained false
```

### Publish Issue Resolved

If `NETSDK1152` occurs due to multiple `appsettings.json` files:

- Delete/rename `appsettings.json` from class library projects, or
- Exclude them from publish

Only Host should publish `appsettings.json`.

### NSSM Setup

Install service:

```cmd
C:\Tools\nssm\nssm.exe install PartnersBridge
```

Recommended NSSM settings:

```text
Path:              C:\Services\PartnersBridge\PartnersBridge.Host.exe
Startup directory: C:\Services\PartnersBridge
stdout:            C:\Services\PartnersBridge\logs\stdout.log
stderr:            C:\Services\PartnersBridge\logs\stderr.log
```

Start/stop:

```cmd
net start PartnersBridge
net stop PartnersBridge
sc query PartnersBridge
```

### Serilog

Rolling file config writes files like:

```text
logs\partnersbridge-YYYYMMDD.log
```

If logs need to go one folder above Host, configure:

```json
"path": "..\\logs\\partnersbridge-.log"
```

If logs should use absolute service path:

```json
"path": "C:\\Services\\PartnersBridge\\logs\\partnersbridge-.log"
```

## Links

- Client: French Broad / Uflex
- Related: Partners SQL Interface Integration
- GitHub:
- Azure: Entra App Registration for BC API access
- BC Environment: Test / French Broad
- Local Service Folder: `C:\Services\PartnersBridge\`
- SQL Database: `UflexBCPartnersInterface`

## Next Actions

- [ ] Add null normalization to BC payload processor helpers.
- [ ] Confirm final production authentication method: client secret vs certificate.
- [ ] Move client secret to machine environment variable or secure storage before production.
- [ ] Convert `JobNoExportWorker` to `ILogger` for consistent Serilog output.
- [ ] Finalize service account for production.
- [ ] Apply SQL grants for production service account.
- [ ] Confirm production SQL server location: local vs remote.
- [ ] Confirm production BC environment/company names.
- [ ] Finalize NSSM production install and recovery settings.
- [ ] Add smoke-test SQL scripts to repo.
- [ ] Add production documentation set to repo.
- [ ] Decide Job Task/Planning Line implementation strategy.
- [ ] Gather final `Staking Sheet Header FBE` and `Staking Sheet Line FBE` schema.
- [ ] Build scheduled codeunit for CONST/RETIRE Job Tasks and Job Planning Lines.
- [ ] Schedule BC drain codeunits in correct sequence.
- [ ] Validate end-to-end production dry run with one test job.
