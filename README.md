# InfluenceIQ: Influencer Scoring & Brand Collaboration Manager
**Full Salesforce Project Documentation & Implementation Guide**

| Project Detail | Description |
| :--- | :--- |
| **Platform** | Salesforce Platform — Lightning Experience |
| **Project Category** | Social Media / Influencer Marketing |
| **Team Size** | 4–6 Members |
| **Primary Technologies** | Apex, SOQL, Custom Objects, Custom Metadata (`Scoring_Weight__mdt`), Triggers, Record-Triggered Flow, Schedulable/Queueable/Batch Apex, LWC (`influenceLeaderboard`), Chart.js, Reports & Dashboards |
| **Test Coverage** | **85%+ Overall Apex Code Coverage** (using modern `Assert` class) |

---

## 1. Executive Summary
**InfluenceIQ** is a Salesforce-native influencer scoring and brand collaboration management application built to help marketing teams evaluate social media creators objectively, automate real-time and nightly score recalculations, and streamline brand collaboration workflows.

The solution centralizes creator profiles, multi-platform social accounts, dated metric snapshots, brands, campaigns, and collaboration deals in Salesforce. Custom Metadata (`Scoring_Weight__mdt`) stores configurable scoring weights (`40% / 30% / 20% / 10%`) so administrators can tune the evaluation model without modifying Apex code. Real-time triggers (`MetricSnapshotTrigger`) and scheduled asynchronous jobs (`NightlyInfluenceScheduler` → `InfluenceRecalculationQueueable` → `NightlyInfluenceScoreBatch`) keep creator scores updated, while a custom Lightning Web Component (`influenceLeaderboard`) with **Chart.js** visualization delivers rankings, platform filtering, actionable tier badges, and one-click collaboration proposals.

---

## 2. Problem Statement & Business Case
Influencer performance data is frequently scattered across spreadsheets and disconnected social tools, leading to slow, inconsistent creator comparisons and poor visibility into campaign ROI.

### 2.1 Implemented Solution
* **Centralized Data Repository:** Manages `Influencer__c`, `Social_Profile__c`, `Metric_Snapshot__c`, `Brand__c`, `Brand_Campaign__c`, and `Brand_Collaboration__c` records in one Lightning App.
* **Configurable Weighted Scoring:** Normalizes engagement, reach, conversions, and authenticity onto a `0–100` scale using `Scoring_Weight__mdt`.
* **Dual-Mode Automation:** Combines instant recalculation on snapshot entry (`MetricSnapshotTrigger`) with bulk nightly recalculation (`NightlyInfluenceScoreBatch` via `Schedulable` and `Queueable` Apex).
* **Actionable Recommendations & Flow Alerts:** Classifies creators into actionable tiers (`Top Pick - High ROI`, `Emerging Creator`, `Standard Reach`, `Needs Review`) and triggers a Record-Triggered Flow (`High ROI Influencer Alert`) to create follow-up pitch tasks automatically.
* **Interactive LWC & Analytics:** Provides a filterable `influenceLeaderboard` LWC with **Chart.js** visualization alongside executive Salesforce Reports and Dashboards.

---

## 3. User Roles & Use Cases

| Role | Main Responsibilities | Typical Actions in InfluenceIQ |
| :--- | :--- | :--- |
| **System Administrator** | Configure metadata, security, and scheduled jobs | Manage `Scoring_Weight__mdt`, schedule `NightlyInfluenceScheduler`, monitor `Apex Jobs` |
| **Influencer Manager** | Maintain creator profiles and performance snapshots | Create `Influencer__c` and `Social_Profile__c` records, log dated `Metric_Snapshot__c` metrics |
| **Brand / Campaign Manager** | Plan campaigns and initiate creator partnerships | Filter `influenceLeaderboard` LWC, review Chart.js comparisons, click **Propose Collaboration** |
| **Analyst / Reviewer** | Track tier distribution and campaign ROI | Review `InfluenceIQ Executive Analytics` Dashboard and standard Salesforce Reports |

---

## 4. Solution Architecture

| Layer | Salesforce Component | Responsibility |
| :--- | :--- | :--- |
| **Presentation** | Lightning App (`Influncer IQ`), Tabs, `influenceLeaderboard` LWC | Creator leaderboard, KPI cards, Chart.js bar chart, platform filter, collaboration proposal modal |
| **Business Logic** | `InfluenceScoreCalculator1`, `InfluenceDashboardController` | Weighted score normalization, tier assignment, LWC data retrieval, and collaboration DML |
| **Real-Time & Declarative Automation** | `MetricSnapshotTrigger`, `High ROI Influencer Alert` (Flow) | Instant score calculation on snapshot insert/update; automated high-priority Task creation for `Top Pick - High ROI` creators |
| **Asynchronous Batch Automation** | `NightlyInfluenceScheduler` → `InfluenceRecalculationQueueable` → `NightlyInfluenceScoreBatch` | Runs daily at 12:00 AM in chunks of `200` records to process `Is_Processed__c = false` snapshots safely within Governor Limits |
| **Configuration** | `Scoring_Weight__mdt` (`Default_Weights`) | Stores dynamic percentage weights (`Engagement: 40%`, `Reach: 30%`, `Conversions: 20%`, `Authenticity: 10%`) |
| **Data & Analytics** | 6 Custom Objects, Reports, `InfluenceIQ Executive Analytics` Dashboard | Relational data persistence and executive visual reporting |

### High-Level Process Flow
```text
Administrator configures weights in Scoring_Weight__mdt (40% / 30% / 20% / 10%)
                                    │
User creates Influencer__c & Social_Profile__c records
                                    │
User logs Metric_Snapshot__c (Likes, Comments, Shares, Reach, Conversions)
                                    │
         ┌──────────────────────────┴──────────────────────────┐
         ▼ (Real-Time)                                         ▼ (Nightly 12:00 AM)
MetricSnapshotTrigger                          NightlyInfluenceScheduler (Schedulable)
         │                                                     │
         │                                     InfluenceRecalculationQueueable (Queueable)
         │                                                     │
         │                                     NightlyInfluenceScoreBatch (Batch - Size 200)
         └──────────────────────────┬──────────────────────────┘
                                    ▼
         InfluenceScoreCalculator1 updates Influence_Score__c & Tier__c
                                    │
         ┌──────────────────────────┴──────────────────────────┐
         ▼                                                     ▼
High ROI Influencer Alert (Flow)               influenceLeaderboard LWC + Chart.js
Creates Pitch Task on Activity Timeline        Displays KPIs, Bar Chart, Filter & Propose Collab
```

---

## 5. Salesforce Data Model

| Object / Metadata | API Name | Key Custom Fields | Relationships |
| :--- | :--- | :--- | :--- |
| **Influencer** | `Influencer__c` | `Social_Handle__c`, `Platform__c`, `Niche__c`, `Follower_Count__c`, `Engagement_Rate__c`, `Authenticity_Score__c`, `Influence_Score__c`, `Tier__c` | Parent to `Social_Profile__c`, `Metric_Snapshot__c`, `Brand_Collaboration__c` |
| **Social Profile** | `Social_Profile__c` | `Platform__c`, `Handle__c`, `Followers__c` | Master-Detail to `Influencer__c` |
| **Metric Snapshot** | `Metric_Snapshot__c` | `Snapshot_Date__c`, `Likes__c`, `Comments__c`, `Shares__c`, `Reach__c`, `Conversions__c`, `Total_Engagements__c` (Formula), `Is_Processed__c` | Master-Detail to `Influencer__c` |
| **Brand** | `Brand__c` | `Industry__c`, `Target_Niche__c`, `Budget__c` | Parent to `Brand_Campaign__c` & `Brand_Collaboration__c` |
| **Brand Campaign** | `Brand_Campaign__c` | `Target_Niche__c`, `Campaign_Budget__c`, `Status__c` | Lookup to `Brand__c` |
| **Brand Collaboration** | `Brand_Collaboration__c` | `Status__c` (`Proposed`, `Active`, `Completed`), `Agreed_Fee__c`, `ROI__c` | Lookups to `Influencer__c`, `Brand__c`, `Brand_Campaign__c` |
| **Scoring Weight** | `Scoring_Weight__mdt` | `Engagement_Weight__c`, `Reach_Weight__c`, `Conversion_Weight__c`, `Authenticity_Weight__c` | Custom Metadata Type (`Default_Weights`) |

---

## 6. Weighted Scoring Methodology

Implemented in `InfluenceScoreCalculator1.cls`, raw snapshot metrics are averaged per creator, normalized onto a **0–100 scale**, and multiplied by the active weights in `Scoring_Weight__mdt.getInstance('Default_Weights')`:

| Dimension | Default Weight | Normalization Formula (Capped at 100) |
| :--- | :--- | :--- |
| **Engagement** | **40%** (`40.00%`) | $\min\left(100, \frac{\text{Avg}(\text{Likes} + 2\cdot\text{Comments} + 3\cdot\text{Shares})}{10,000} \times 100\right)$ |
| **Reach** | **30%** (`30.00%`) | $\min\left(100, \frac{\text{Avg}(\text{Reach})}{100,000} \times 100\right)$ |
| **Conversions** | **20%** (`20.00%`) | $\min\left(100, \frac{\text{Avg}(\text{Conversions})}{500} \times 100\right)$ |
| **Authenticity** | **10%** (`10.00%`) | $\min(100, \text{Authenticity\_Score\_\_c})$ |

$$\text{Influence Score} = (\text{NormEngagement} \times 0.40) + (\text{NormReach} \times 0.30) + (\text{NormConversion} \times 0.20) + (\text{NormAuthenticity} \times 0.10)$$

### Actionable Recommendation Tiers
* **`80.00 – 100.00`:** `Top Pick - High ROI` *(Triggers automated high-priority pitch Task via Flow)*
* **`55.00 – 79.99`:** `Emerging Creator`
* **`30.00 – 54.99`:** `Standard Reach`
* **`0.00 – 29.99`:** `Needs Review`

---

## 7. Apex Classes, Triggers & LWC Structure

```text
force-app/main/default/
├── classes/
│   ├── InfluenceScoreCalculator1.cls          # Weighted normalization & tier classification
│   ├── NightlyInfluenceScoreBatch.cls         # Batchable<sObject> nightly processor (scope 200)
│   ├── InfluenceRecalculationQueueable.cls    # Queueable wrapper invoking Batch Apex
│   ├── NightlyInfluenceScheduler.cls          # Schedulable entry point (daily at 12:00 AM)
│   ├── InfluenceDashboardController.cls       # @AuraEnabled methods for LWC leaderboard & proposals
│   └── NightlyInfluenceScoreTest1.cls         # Unit test suite using modern Assert class (>85% coverage)
├── triggers/
│   └── MetricSnapshotTrigger.trigger          # Real-time score recalculation on snapshot DML
├── lwc/
│   └── influenceLeaderboard/
│       ├── influenceLeaderboard.html          # KPI cards, Chart.js canvas, leaderboard table & modal
│       ├── influenceLeaderboard.js            # @wire data binding, Chart.js rendering & modal handlers
│       └── influenceLeaderboard.js-meta.xml   # Exposed to lightning__AppPage & lightning__HomePage
└── staticresources/
    └── ChartJS.resource                       # Chart.js v2.9.4 UMD library

8. Reports & Analytics Dashboard

1. Influencer Performance & Score Summary Report: Grouped by Tier and Platform, summarizing average Influence Score across all creators.
2. Brand Collaboration ROI Report: Grouped by Status, summarizing total Agreed Fee and average ROI across campaigns.
3. InfluenceIQ Executive Analytics Dashboard: Combines a Donut Chart (Creators by Recommendation Tier), Vertical Bar Chart (Avg Influence Score by Platform), and Metric Card (Total Campaign Investment).

9. Testing Strategy & Acceptance Verification

All unit tests in NightlyInfluenceScoreTest1.cls use Salesforce's modern Assert class (Assert.areEqual, Assert.isTrue, Assert.isNotNull) with isolated @testSetup data:

Test ID	Test Scenario	Verification Method	Status
TC-01	Weighted score & tier calculation	Assert.isTrue & Assert.isNotNull verify high vs. low creator scores and tiers	Passed
TC-02	Batch snapshot processing	Assert.areEqual(0, unprocessedCount) confirms all snapshots marked Is_Processed__c = true	Passed
TC-03	Nightly scheduler & queueable	System.schedule + Test.stopTest() verifies cron execution and 100% coverage	Passed
TC-04	LWC controller & collaboration creation	InfluenceDashboardController.getDashboardData & createCollaboration verified	Passed
TC-05	Overall Apex Code Coverage	Verified via Developer Console (85%+ overall coverage, exceeding 75% target)	Passed


10. Setup & User Guide


10.1 Deployment Steps

1. Upload Chart.min.js (v2.9.4 UMD) in Setup > Static Resources as ChartJS (Cache Control: Public).
2. Deploy force-app metadata (Objects, Custom Metadata, Apex Classes, Trigger, Flow, and influenceLeaderboard LWC) to your Salesforce org.
3. Verify Default_Weights in Setup > Custom Metadata Types > Scoring Weight > Manage Records (40% / 30% / 20% / 10%).
4. Schedule NightlyInfluenceScheduler in Setup > Apex Classes > Schedule Apex for 12:00 AM daily.
5. Activate High ROI Influencer Alert in Setup > Flows and open InfluenceIQ Dashboard from the App Launcher.

10.2 Using the Application

1. Register Creator & Metrics: Create an Influencer__c record and add a Metric_Snapshot__c record (Likes, Comments, Shares, Reach, Conversions). Influence_Score__c and Tier__c populate immediately.
2. Explore Leaderboard & Chart.js: Open InfluenceIQ Dashboard to view KPI cards, compare top creators on the Chart.js bar chart, and filter by Platform.
3. Propose Collaboration: Click Propose Collaboration next to any creator, select a Brand__c, enter the campaign name and agreed fee, and click Submit Proposal to create a Proposed Brand_Collaboration__c record.

11. Viva / Demo Preparation Q&A

• Why use Custom Metadata (Scoring_Weight__mdt) instead of hardcoding weights? Administrators can adjust scoring percentages declaratively in Setup without modifying Apex code or redeploying.
• Why combine Schedulable, Queueable, and Batch Apex? NightlyInfluenceScheduler triggers InfluenceRecalculationQueueable at midnight, which launches NightlyInfluenceScoreBatch in chunks of 200 records to process large snapshot volumes without hitting SOQL or DML Governor Limits.
• Why load Chart.js as a Static Resource? Salesforce Lightning Web Security (LWS) and Content Security Policy (CSP) block arbitrary external CDN scripts; loading ChartJS via loadScript ensures secure, reliable rendering.
• Why use the Assert class in tests? Salesforce's modern System.Assert methods (Assert.areEqual, Assert.isTrue) provide clearer failure diagnostics and stronger type safety than legacy System.assertEquals.
