# Copilot Studio Governance & Monitoring Solution

A comprehensive, production-ready Power Platform solution for governing and monitoring Microsoft Copilot Studio agents across your entire tenant. This solution provides deep visibility into agent inventory, credit consumption, compliance posture, and operational health — going significantly beyond what the standard Microsoft Copilot Studio Kit offers.

## Architecture Overview

```mermaid
graph TB
    subgraph "Data Sources"
        PPAC[Power Platform Admin Center]
        DV[Dataverse - Bot Tables]
        PPAPI[PPAC Licensing API]
        SP[SharePoint - CSV Reports]
        CT[Conversation Transcripts]
    end

    subgraph "Data Collection Layer (Power Automate)"
        F1[GOV - Daily Agent Inventory Sync<br/>Schedule: 02:00 UTC]
        F2[GOV - Daily Credit Consumption Sync<br/>Schedule: 06:00 UTC]
        F2B[GOV - Manual Credit Report Import<br/>Trigger: SharePoint File]
        F3[GOV - Compliance Evaluator<br/>Child Flow]
        F4[GOV - Alert Notification Dispatcher<br/>Trigger: Alert Created]
        F5[GOV - Weekly Governance Report<br/>Schedule: Monday 08:00 UTC]
        F6[GOV - On-Demand Agent Deep Scan<br/>Trigger: Power App]
    end

    subgraph "Data Store (Custom Dataverse Tables)"
        T1[gov_AgentInventory]
        T2[gov_CreditConsumption]
        T3[gov_EnvironmentCapacity]
        T4[gov_ComplianceRule]
        T5[gov_ComplianceViolation]
        T6[gov_AlertLog]
        T7[gov_TenantSummary]
    end

    subgraph "Presentation Layer"
        APP[Canvas Power App<br/>Copilot Studio Governance Hub]
        PBI[Power BI Report Template<br/>Optional]
    end

    subgraph "Notifications"
        TEAMS[Microsoft Teams<br/>Adaptive Cards]
        EMAIL[Email Alerts<br/>& Weekly Reports]
    end

    PPAC -->|List Environments| F1
    DV -->|Bot & BotComponent| F1
    PPAPI -->|Credit Data| F2
    SP -->|CSV Upload| F2B
    CT -->|Transcript Count| F6

    F1 --> T1
    F1 --> T3
    F1 --> T7
    F1 -->|Calls| F3
    F2 --> T2
    F2 --> T3
    F2B --> T2
    F3 --> T4
    F3 --> T5
    F4 --> TEAMS
    F4 --> EMAIL
    F5 --> EMAIL
    F6 --> T1

    T1 --> APP
    T2 --> APP
    T3 --> APP
    T4 --> APP
    T5 --> APP
    T6 --> APP
    T7 --> APP

    T6 -->|Trigger| F4

    APP -->|Trigger| F6

    T1 --> PBI
    T2 --> PBI
    T7 --> PBI
```

## Features

### Agent Inventory & Discovery
- Automatic discovery of all Copilot Studio agents across all environments
- Rich metadata extraction: orchestration type, AI capabilities, authentication mode, channels, connectors
- Detection of autonomous agents, maker auth usage, HTTP request actions
- Deep scan capability for detailed agent analysis on demand
- Solution packaging tracking

### Credit Consumption Analytics
- Daily credit consumption tracking per agent per environment
- Feature-level breakdown (Generative Answers, Agent Actions, Agent Flows, Text Tools)
- Month-to-date consumption with projected monthly totals
- Environment capacity monitoring with overage alerts
- Manual CSV import fallback when PPAC API is unavailable
- Cost estimation for PAYG environments

### Compliance Engine
- Configurable, data-driven compliance rules
- Automatic evaluation against all agents on every sync
- Severity levels: Critical, Warning, Info
- Rule types: Authentication, Data Loss, Knowledge Source, Channel, Connector
- Violation tracking with full lifecycle (Open → Acknowledged → Resolved/Suppressed)
- Compliance scoring at agent and tenant level
- Optional auto-remediation for critical violations

### Alerting & Notifications
- Real-time alerts for: overage, compliance violations, new agents, unauthorized publish, high consumption
- Severity-based routing: Critical → Teams + Email, High → Teams, Medium/Low → App only
- Rich Adaptive Cards with deep links
- Weekly governance summary report
- Alert acknowledgment and management

### Power App Dashboard
- Executive overview with KPI cards and trend charts
- Filterable agent inventory with compliance badges
- Detailed agent view with tabbed content (Overview, Knowledge, Credits, Compliance, Analytics)
- Environment capacity visualization with gauges
- Full credit analytics with projections and cost estimates
- Compliance center with rule management
- Alert management with bulk operations
- Admin settings and configuration

---

## Prerequisites

### Licenses
- **Power Apps Premium** (or per-app plan) for the Canvas App with Dataverse
- **Power Automate Premium** for cloud flows using the Power Platform Admin connector and HTTP actions
- **Copilot Studio** license(s) being governed
- **Microsoft 365** license for Teams and email notifications
- **SharePoint Online** for manual credit report uploads

### Permissions
- **Power Platform Administrator** or **Dynamics 365 Administrator** role — required for the Power Platform for Admins connector to list all environments and their agents
- **System Administrator** or **System Customizer** role in the target Dataverse environment — required to import the solution
- **SharePoint Site Owner/Member** — for the credit reports document library

### Connectors Used
| Connector | Premium | Purpose |
|---|---|---|
| Microsoft Dataverse | Yes | Primary data store for all gov_ tables |
| Power Platform for Admins | Yes | List environments, discover agents cross-tenant |
| HTTP with Azure AD | Yes | PPAC Licensing API calls (credit data) |
| Office 365 Outlook | No | Email notifications and weekly reports |
| Microsoft Teams | No | Adaptive Card notifications to channels |
| SharePoint | No | Manual CSV credit report uploads |

---

## Deployment Guide

### Step 1: Prepare the Target Environment

1. Identify or create a dedicated Power Platform environment for governance (recommended: a **Production** type environment)
2. Ensure you have **System Administrator** role in this environment
3. Enable **Auditing** on the environment if not already enabled

### Step 2: Import the Solution

1. Navigate to [Power Apps Maker Portal](https://make.powerapps.com)
2. Select your target environment
3. Go to **Solutions** → **Import Solution**
4. Upload the `CopilotStudioGovernance_1_0_0_0.zip` solution file
5. Follow the import wizard:
   - Review the solution components
   - Configure **Connection References** (see Step 3)
   - Set **Environment Variable** values (see Step 4)
6. Wait for import to complete (may take 5-10 minutes)

### Step 3: Configure Connection References

During or after import, configure these connection references:

| Connection Reference | How to Configure |
|---|---|
| **Dataverse** | Select an existing Dataverse connection or create new (uses your admin credentials) |
| **Power Platform for Admins** | Create new — requires Power Platform Admin role |
| **Office 365 Outlook** | Select existing or create — uses sender identity for emails |
| **Microsoft Teams** | Select existing or create — for posting Adaptive Cards |
| **SharePoint** | Select existing or create — for credit report file monitoring |
| **HTTP with Azure AD** | Create new — configure for `https://api.powerplatform.com` audience |

### Step 4: Set Environment Variables

Navigate to **Solutions** → **CopilotStudioGovernance** → **Environment Variables** and configure:

| Variable | Required | Description | Example |
|---|---|---|---|
| `gov_TeamsWebhookURL` | Yes | Teams incoming webhook URL for the governance alerts channel | `https://outlook.office.com/webhook/...` |
| `gov_AdminEmailGroup` | Yes | Email address for governance admins | `copilot-governance@contoso.com` |
| `gov_SharePointSiteURL` | Yes | SharePoint site for credit report uploads | `https://contoso.sharepoint.com/sites/CopilotGovernance` |
| `gov_CreditReportsFolderPath` | No | Folder path (default: `CopilotGovernance/CreditReports`) | `CopilotGovernance/CreditReports` |
| `gov_CapacityWarningThreshold` | No | % threshold for capacity warnings (default: 80) | `80` |
| `gov_HighConsumptionThreshold` | No | Daily credits for high consumption alert (default: 1000) | `1000` |
| `gov_ComplianceScoreTarget` | No | Target compliance score % (default: 90) | `90` |

### Step 5: Configure SharePoint

1. Create a SharePoint site (or use existing) matching the `gov_SharePointSiteURL` variable
2. Create the folder structure: `CopilotGovernance/CreditReports/Processed/`
3. Grant the flow service account access to the site

### Step 6: Configure Teams Channel

1. Create a Teams channel for governance alerts (e.g., `#copilot-governance-alerts`)
2. Add an **Incoming Webhook** connector to the channel
3. Copy the webhook URL to the `gov_TeamsWebhookURL` environment variable

### Step 7: Seed Initial Compliance Rules

After import, navigate to the Power App → **Compliance Center** → **Rules Management** and create your initial rules. Recommended starter rules:

| Rule Name | Type | Severity | Field | Operator | Value | Message |
|---|---|---|---|---|---|---|
| Require End-User Authentication | Authentication | Critical | gov_enduserauthtype | equals | None | Agent has no end-user authentication configured |
| Block Unauthenticated Web Channel in Production | Channel | Warning | gov_webchannelenabled | isTrue | true | Web channel enabled — verify authentication is configured |
| Block Maker Auth in Production | Authentication | Critical | gov_usesmakerauth | isTrue | true | Agent uses maker authentication in a production environment |
| Require Solution Packaging | DataLoss | Warning | gov_solutionname | isBlank | | Agent is not packaged in a solution |
| Review Public Knowledge Sources | KnowledgeSource | Warning | gov_usesknowledgesources | isTrue | true | Agent uses knowledge sources — review for sensitive data exposure |
| Flag Autonomous Agents | Authentication | Warning | gov_isautonomous | isTrue | true | Autonomous agent detected — ensure proper governance controls |

### Step 8: Assign Security Roles

1. Go to **Power Platform Admin Center** → **Environments** → your environment → **Settings** → **Users + permissions** → **Security roles**
2. Assign roles:
   - **GOV - Governance Admin**: Assign to governance team leads and Power Platform admins
   - **GOV - Governance Viewer**: Assign to stakeholders, security team, compliance officers

### Step 9: Activate Flows

1. Navigate to **Solutions** → **CopilotStudioGovernance** → **Cloud flows**
2. Turn on each flow and verify the connections are configured:
   - `GOV - Daily Agent Inventory Sync` — runs at 02:00 UTC
   - `GOV - Daily Credit Consumption Sync` — runs at 06:00 UTC
   - `GOV - Manual Credit Report Import` — triggered by SharePoint
   - `GOV - Compliance Evaluator` — called by other flows
   - `GOV - Alert Notification Dispatcher` — triggered by alert creation
   - `GOV - Weekly Governance Report` — runs Monday at 08:00 UTC
   - `GOV - On-Demand Agent Deep Scan` — triggered from Power App

### Step 10: Run Initial Sync

1. Open the Power App → **Settings** → **Sync Configuration**
2. Click **"Run Inventory Sync Now"** to trigger the first full inventory scan
3. Wait for completion (may take 10-30 minutes depending on tenant size)
4. Verify agents appear in the **Agent Inventory** screen
5. If credit data is needed immediately, prepare a CSV export from PPAC and upload to the SharePoint folder

---

## Post-Deployment Configuration Checklist

- [ ] Solution imported successfully
- [ ] All connection references configured and authenticated
- [ ] All environment variables set
- [ ] SharePoint site and folders created
- [ ] Teams webhook configured and tested
- [ ] Initial compliance rules seeded
- [ ] Security roles assigned to appropriate users
- [ ] All cloud flows activated
- [ ] Initial inventory sync completed
- [ ] Credit data imported (manual CSV or API)
- [ ] Verified agents appear in the Power App
- [ ] Tested alert notification (create a test alert)
- [ ] Reviewed and adjusted compliance thresholds
- [ ] Scheduled recurring review of compliance violations

---

## Solution Components

### Custom Tables (7)
| Table | Schema Name | Purpose |
|---|---|---|
| Agent Inventory | gov_agentinventory | Comprehensive inventory of all Copilot Studio agents |
| Credit Consumption | gov_creditconsumption | Daily credit usage snapshots per agent |
| Environment Capacity | gov_environmentcapacity | Environment-level capacity tracking |
| Compliance Rule | gov_compliancerule | Configurable compliance evaluation rules |
| Compliance Violation | gov_complianceviolation | Individual compliance findings per agent |
| Alert Log | gov_alertlog | System-generated alerts and notifications |
| Tenant Summary | gov_tenantsummary | Daily tenant-level aggregate snapshots |

### Cloud Flows (7)
| Flow | Trigger | Schedule |
|---|---|---|
| GOV - Daily Agent Inventory Sync | Recurrence | Daily 02:00 UTC |
| GOV - Daily Credit Consumption Sync | Recurrence | Daily 06:00 UTC |
| GOV - Manual Credit Report Import | SharePoint file creation | On-demand |
| GOV - Compliance Evaluator | Child flow | Called by Inventory Sync |
| GOV - Alert Notification Dispatcher | Dataverse row created | Real-time |
| GOV - Weekly Governance Report | Recurrence | Monday 08:00 UTC |
| GOV - On-Demand Agent Deep Scan | Instant (from app) | On-demand |

### Canvas App (1)
- **Copilot Studio Governance Hub** — 8 screens with sidebar navigation

### Security Roles (2)
- **GOV - Governance Admin** — Full CRUD + flow execution
- **GOV - Governance Viewer** — Read-only + limited write for acknowledgments

### Environment Variables (7)
- Teams webhook, admin email, SharePoint config, thresholds

---

## Known Limitations & Workarounds

### PPAC Licensing API
**Issue**: As of early 2026, the Power Platform Admin Center (PPAC) Licensing API for Copilot Studio credits does not reliably support programmatic token acquisition. The `/licensing/billingPolicies/{id}/reports/copilotStudioCredits` endpoint may return 401/403 errors.

**Workaround**: The solution includes a manual CSV import mechanism (Flow 2.2b):
1. Export credit consumption data from PPAC portal manually
2. Save as CSV with columns: `EnvironmentId, AgentName, AgentId, Date, BilledCredits, NonBillableCredits, Product, Feature`
3. Upload to the configured SharePoint folder
4. The flow automatically processes and imports the data

The credit analytics screens gracefully handle missing data by showing an "Import latest report" prompt.

### Cross-Environment Data Access
**Issue**: Querying Dataverse tables across environments requires specific connector configuration.

**Workaround**: The solution uses the **Power Platform for Admins** connector which has cross-environment read access. For bot and botcomponent data, the inventory sync flow creates separate Dataverse connections per environment dynamically.

**Setup**: The service account running the flows must have **Power Platform Administrator** role for full cross-tenant visibility.

### Conversation Transcript Retention
**Issue**: Dataverse `conversationtranscript` records are retained for 30 days by default.

**Workaround**: 
- Extend retention via Power Platform Admin Center if needed
- Consider exporting transcripts to Azure Data Lake for long-term analytics
- The Agent Detail → Analytics tab notes this limitation

### Delegation Limits
**Issue**: Power Apps delegation limits apply to Dataverse queries (default 500/2000 rows).

**Workaround**:
- All gallery filters use delegation-safe operators (`StartsWith`, `=`, comparison operators)
- Collections are used for dashboard data that needs full aggregation
- Consider increasing the delegation limit to 2000 in app settings for large tenants

### Large Tenant Performance
**Issue**: Tenants with 500+ agents across many environments may experience longer sync times.

**Workaround**:
- The inventory sync uses batched upserts
- Consider running syncs during off-peak hours (configured for 02:00 UTC)
- For very large tenants, consider splitting the sync by environment groups

---

## File Structure

```
src/
├── solution/
│   ├── [Content_Types].xml          # Solution package content types
│   ├── solution.xml                  # Solution manifest
│   └── customizations.xml           # Full entity/component definitions
├── tables/
│   ├── gov_AgentInventory/
│   │   └── Entity.xml               # Agent Inventory table schema
│   ├── gov_CreditConsumption/
│   │   └── Entity.xml               # Credit Consumption table schema
│   ├── gov_EnvironmentCapacity/
│   │   └── Entity.xml               # Environment Capacity table schema
│   ├── gov_ComplianceRule/
│   │   └── Entity.xml               # Compliance Rule table schema
│   ├── gov_ComplianceViolation/
│   │   └── Entity.xml               # Compliance Violation table schema
│   ├── gov_AlertLog/
│   │   └── Entity.xml               # Alert Log table schema
│   └── gov_TenantSummary/
│       └── Entity.xml               # Tenant Summary table schema
├── flows/
│   ├── GOV-DailyAgentInventorySync.json
│   ├── GOV-DailyCreditConsumptionSync.json
│   ├── GOV-ManualCreditReportImport.json
│   ├── GOV-ComplianceEvaluator.json
│   ├── GOV-AlertNotificationDispatcher.json
│   ├── GOV-WeeklyGovernanceReport.json
│   └── GOV-OnDemandAgentDeepScan.json
├── canvasapp/
│   └── src/
│       ├── App.fx.yaml              # App-level configuration
│       ├── Screens/
│       │   ├── HomeScreen.fx.yaml
│       │   ├── AgentInventoryScreen.fx.yaml
│       │   ├── AgentDetailScreen.fx.yaml
│       │   ├── EnvironmentScreen.fx.yaml
│       │   ├── CreditAnalyticsScreen.fx.yaml
│       │   ├── ComplianceCenterScreen.fx.yaml
│       │   ├── AlertsScreen.fx.yaml
│       │   └── SettingsScreen.fx.yaml
│       └── Components/
│           ├── SideNavComponent.fx.yaml
│           ├── KPICardComponent.fx.yaml
│           ├── ComplianceBadgeComponent.fx.yaml
│           └── AlertCardComponent.fx.yaml
├── security-roles/
│   ├── GOV-GovernanceAdmin.xml
│   └── GOV-GovernanceViewer.xml
└── environment-variables/
    └── environmentvariables.xml
```

---

## Power BI Integration (Optional)

For advanced analytics beyond what the Canvas App provides, you can connect Power BI directly to the Dataverse tables:

### Recommended Datasets
1. **Agent Inventory Analysis**: Connect to `gov_agentinventory` for slicing by environment, orchestration type, compliance status
2. **Credit Consumption Trends**: Connect to `gov_creditconsumption` for time-series analysis with drill-down
3. **Compliance Dashboard**: Connect to `gov_complianceviolation` joined with `gov_compliancerule` for violation analysis
4. **Tenant Summary Trends**: Connect to `gov_tenantsummary` for executive-level trend dashboards

### Connection Method
1. In Power BI Desktop: **Get Data** → **Dataverse**
2. Select your environment
3. Choose the `gov_` tables
4. Build relationships matching the Dataverse lookups
5. Publish to Power BI Service and optionally embed in the Canvas App via Power BI tile control

### Suggested Visuals
- **Heatmap**: Agents by environment and compliance status
- **Treemap**: Credit consumption by environment and agent
- **Waterfall**: Month-over-month credit consumption changes
- **Decomposition Tree**: Drill into credit consumption by environment → agent → feature
- **KPI Cards**: With targets from environment variables

---

## Extending the Solution

### Adding Custom Compliance Rules
1. Navigate to **Compliance Center** → **Rules Management**
2. Click **Add Rule**
3. Configure the rule:
   - **Field**: Select the `gov_agentinventory` field to evaluate
   - **Operator**: `equals`, `notEquals`, `contains`, `isBlank`, `isTrue`
   - **Value**: The value to compare against
   - **Message**: Description shown when violation is found
4. Set severity and activate

### Custom Alert Types
To add new alert types:
1. Add new option to `gov_alerttype` choice field
2. Update the Alert Notification Dispatcher flow to handle the new type
3. Optionally add logic in the relevant sync flow to detect and create the alert

### Additional Data Sources
The solution architecture supports extending data collection:
- Add new flows for additional data sources (e.g., Azure Application Insights for bot telemetry)
- Create new Dataverse tables for extended data
- Update the Canvas App with new screens or tabs

---

## Support & Contributing

For issues, feature requests, or contributions, please use the repository's issue tracker.

### Version History
| Version | Date | Changes |
|---|---|---|
| 1.0.0.0 | 2026-04-10 | Initial release — full governance solution |

---

## License

This solution is provided as-is for use within your Power Platform tenant. See LICENSE file for details.
