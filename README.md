GreenTrack CRM – Carbon Footprint & Sustainability Management

📌 Phase 1: Problem Understanding & Industry Analysis
1. Requirement Gathering
Businesses today are under growing pressure to track and reduce their carbon emissions. Government bodies, investors, and customers demand transparency around sustainability practices. Many organizations struggle because:
•	Manual tracking of energy, travel, and waste is inefficient.
•	Reports for ESG compliance (Environmental, Social, Governance) are complex.
•	Existing sustainability software (like Salesforce Net Zero Cloud) is expensive and not suitable for small and mid-sized firms.
Requirements Identified:
•	A simple CRM solution to capture carbon-related data (electricity, fuel, travel, paper usage).
•	Automated calculation of carbon footprint (per department, per activity).
•	Dashboards & reports to showcase sustainability KPIs.
•	Approval processes for green projects.
•	Scalability to integrate with IoT devices or external APIs in the future.
________________________________________
2. Stakeholder Analysis
Primary Stakeholders:
•	Sustainability Officers / Managers → need accurate data for reporting.
•	Operations Teams → record daily energy usage, transport, fuel consumption.
•	Executives → monitor sustainability goals and compliance.
•	Government / Auditors → external regulators who require sustainability data.
________________________________________
3. Business Process Mapping
•	Data Capture: Employees log activity data (electricity, fuel, travel).
•	Carbon Calculation: System applies formulas to estimate CO₂ emissions.
•	Tracking: Emissions tracked per department, location, or project.
•	Reporting: Dashboards and reports show trends and reductions.
•	Compliance: Exportable reports for ESG submissions.
________________________________________
4. Industry-Specific Use Case Analysis
•	Manufacturing → Track factory emissions & raw material usage.
•	IT Companies → Record electricity usage in data centers & business travel.
•	Logistics → Track fuel consumption & optimize routes for lower emissions.
•	Retail → Monitor supply chain impact & eco-friendly product sourcing.
________________________________________
5. AppExchange Exploration
•	Net Zero Cloud (Salesforce) – Enterprise-level, but expensive.
•	Planetly, Sustain.Life – Third-party sustainability apps, limited Salesforce integration.
•	Gap Identified – No affordable, lightweight Salesforce-native app designed for SMEs.
Phase 2: Org Setup & Configuration
👉 Goal: Prepare Salesforce environment for Green Track CRM.
Salesforce Editions
•	Use Developer Edition (free dev org) for building.
•	Enterprise Edition (recommended for real company rollout).
________________________________________
Company Profile Setup
•	Navigate to Company Settings → Company Information.
•	Enter company name: GreenTrack Solutions Pvt Ltd.
•	Set time zone: IST (or client’s region).
•	Set currency: USD/INR (depending on project scope).
________________________________________
Business Hours & Holidays
•	Default Business Hours: 9 AM – 6 PM, Mon–Fri.
•	Add national holidays (no approvals or workflows should trigger then).
________________________________________
Fiscal Year Settings
•	Standard Fiscal Year: Jan–Dec → suitable for ESG & revenue reports.
________________________________________
User Setup & Licenses
Create sample users to simulate real stakeholders:
•	Sustainability Analyst – records data (Platform license).
•	Sustainability Manager – reviews & approves entries (Salesforce license).
•	System Admin – full control (you).
________________________________________
Profiles
•	GreenTrack Analyst Profile → Can log sustainability activities but no access to approval rules.
•	GreenTrack Manager Profile → Full access to activity + approval.
•	System Administrator → Default admin access.
________________________________________
Roles
•	Director of Sustainability (Top Role)
└─ Sustainability Manager
└─ Analyst (data entry)
This ensures managers can see analysts’ records.
________________________________________
Permission Sets
•	GreenTrack_Reporting_Access → Grants report/dashboard access to Analysts without modifying their profile.
•	GreenTrack_API_Access → Allows external API integration (future use).
________________________________________
OWD (Org-Wide Defaults)
•	Sustainability Activity (custom object) → Private.
•	Lost Analysis / Carbon Reports → Private (Managers/Admin only).
•	Account / Contact → Public Read Only.
________________________________________
Sharing Rules
•	Share Analyst-owned Activities with Manager role.
•	Share Lost Analysis with Manager + Director roles.
________________________________________
Login Access Policies
•	Analysts: Restrict login hours to 9 AM – 7 PM.
•	Managers/Admin: Full-time access.
________________________________________
Dev Org Setup
•	Use Scratch Org (SFDX) for testing and fast resets.
•	Example alias: GreenTrackDev.
sfdx force:org:create -f config/project-scratch-def.json -a GreenTrackDev -s -d 7
sfdx force:source:push -u GreenTrackDev
sfdx force:org:open -u GreenTrackDev
________________________________________
Sandbox Usage
•	In real-world: Build in Sandbox → Test → Deploy to Production.
•	Types: Developer Sandbox (small), Partial Copy (with test data).
________________________________________
Deployment Basics
•	Use Change Sets (easy UI-based deployment) for moving config/code to Production.
•	For advanced teams: use SFDX + GitHub Actions or ANT Migration Tool.
Phase 3: Data Modeling & Relationships
👉 Goal: Build the data structure for GreenTrack CRM.
Standard & Custom Objects
•	Standard:
o	Contact (to store customer or stakeholder information).
o	Account (to represent organizations, e.g., industries reporting emissions).
•	Custom:
o	Project → Tracks sustainability projects (e.g., solar panel installation, waste reduction).
o	Emission Record → Stores CO₂ emission/reduction data for projects.
o	Audit Report → Captures audit findings for compliance.
Fields
•	Project: Name, Start Date, End Date, Status, Budget.
•	Emission Record: Emission Type (CO₂, CH₄, etc.), Quantity (tons), Date, Linked Project.
•	Audit Report: Audit Date, Auditor Name, Score, Comments.
Record Types
•	Project → “Internal Project” vs “Client Project.”
•	Emission Record → “Emission Produced” vs “Emission Reduced.”
Page Layouts
•	Project page → shows related Emission Records and Audit Reports.
•	Emission Record page → shows related Project and key details.
Compact Layouts
•	Mobile display for Project → Name, Status, Start Date.
•	Mobile display for Emission Record → Type, Quantity, Date.
Schema Builder
•	Visualize all objects and relationships between Projects, Emission Records, and Audit Reports.
Lookup vs Master-Detail vs Hierarchical Relationships
•	Project ↔ Emission Record → Master-Detail (Project owns the data, deletion cascades).
•	Project ↔ Audit Report → Lookup (audits may exist independently but linked to a project).
•	Contact ↔ Project → Lookup (contacts can be related to multiple projects).
Junction Objects
•	If a single Emission Record belongs to multiple Projects (rare but possible), create a Project-Emission Link junction object.
External Objects
•	Could be used if emission data comes from external IoT systems (e.g., sensors feeding live CO₂ levels).

Phase 4: Process Automation (Admin)
👉 Goal: Automate repetitive tasks and ensure business rules are enforced.
Validation Rules
•	Example: Emission Record “Quantity” must be greater than 0.
•	Example: End Date of Project must be after Start Date.
Workflow Rules (legacy)
•	Could send an email when a new Project is created.
•	But we will rely more on Flow Builder (modern tool).
Process Builder (legacy)
•	Used previously to auto-update fields.
•	Replaced by Flow Builder in most cases.
Approval Process
•	If Project budget > ₹10,00,000 → send to Manager for approval.
•	If Audit Score < 50 → escalate approval to Compliance Officer.
Flow Builder
•	Record-Triggered Flow:
o	Auto-calculate Total Emission (Produced – Reduced) for each Project.
o	Update Project Status to “Completed” when End Date passes.
•	Screen Flow:
o	Custom input screen for Agents to enter Emission Records.
•	Scheduled Flow:
o	Run every month to generate summary Emission Reports for managers.
•	Auto-launched Flow:
o	Triggered when Audit Report is inserted → update Project compliance score.
Email Alerts
•	Send notification email to Manager when high-budget Project is submitted.
•	Email to stakeholders when a Project is marked “Completed.”
Field Updates
•	After approval, Project Status = “Approved.”
•	After scheduled audit, Audit Report Score auto-updates Project Risk Level.
Tasks
•	Create a follow-up Task for Sustainability Analyst after a Project approval.
•	Assign Task to Compliance Officer if an Audit Report score is below threshold.
Custom Notifications
•	In-app notification when:
o	A new high-budget Project is submitted.
o	An Audit Report is flagged as “Non-Compliant.”
Phase 5: Apex Programming (Developer)
👉 Goal: Implement advanced business logic, bulk-safe operations, and integrations using Apex.
Classes & Objects
•	Create service classes for reusable logic.
o	ProjectService — project-level calculations (total emissions, savings).
o	EmissionService — handles creation/updating of Emission_Record__c.
o	AuditService — handles audit-related processing and risk scoring.
Apex Triggers
•	Keep triggers thin; delegate logic to handler classes (Trigger Design Pattern).
o	EmissionRecordTrigger (before insert, before update): validate values, set default fields.
o	ProjectTrigger (after update): recalculate totals when related emission records change.
Trigger Design Pattern
•	One trigger per object; call HandlerClass.handleBefore/handleAfter(Trigger.new, Trigger.oldMap) so logic is testable and maintainable.
SOQL & SOSL
•	Use selective SOQL queries; avoid SELECT *.
•	Example: query recent emissions for a project
•	List<Emission_Record__c> emissions = [
•	  SELECT Id, CO2__c, Emission_Type__c
•	  FROM Emission_Record__c
•	  WHERE Project__c = :projectId
•	];
Collections: List, Set, Map
•	Use Set<Id> to collect unique Project Ids from incoming records.
•	Use Map<Id, Project__c> for efficient lookups and bulk updates.
Control Statements
•	Validate overlapping logic, null checks, and branch on emission types.
o	e.g., if emission.C02__c == null || emission.C02__c <= 0 → add error.
Batch Apex
•	Use Batch Apex to process large datasets, e.g., nightly job to recalculate historical emissions or to bulk-mark old projects as archived.
o	Database.Batchable<sObject> with chunk size (e.g., 200).
Queueable Apex
•	Use Queueable for chained async operations, like calling an external scoring API after database updates.
o	Preferred over future for complex jobs and better monitoring.
Scheduled Apex
•	Schedule daily/weekly jobs:
o	Daily summary email of yesterday’s emissions.
o	Weekly cleanup: archive audit logs older than X years.
Future Methods
•	Use @future(callout=true) for fire-and-forget external callouts where immediate result is not required (e.g., notify external ESG service).
•	Prefer Queueable for more advanced use-cases.
Exception Handling
•	Use try/catch around callouts and database operations; log exceptions into a custom object Apex_Error_Log__c for post-mortem.
•	Use meaningful custom exceptions (e.g., EmissionValidationException).
Test Classes
•	Write robust test classes to achieve required coverage and validate business logic:
o	Create test data (Accounts, Projects, Emission Records).
o	Use Test.startTest() / Test.stopTest() for async jobs.
o	Use HttpCalloutMock to mock external scoring API responses.
o	Assert results: totals, statuses, created logs, no overlapping bookings errors.
•	Example test scenarios:
o	Insert emission records → verify Project.Total_CO2__c updated.
o	Trigger Queueable job → assert external integration mock was invoked.
o	Negative tests → invalid emission quantity throws expected exception.
Asynchronous Processing
•	Combine Scheduled → Queueable → Batch where appropriate: schedule a daily job that enqueues a queueable which kicks off a batch to process historical records.
Common Apex Patterns to follow
•	Bulkify all operations (process List<sObject> not single records).
•	Avoid SOQL/DML in loops.
•	Use custom settings/metadata for limits (e.g., threshold values).
•	Keep logic in service classes, not controllers/triggers.
Sample snippets (conceptual)
•	Thin trigger:
•	trigger EmissionRecordTrigger on Emission_Record__c (before insert, before update, after insert, after update) {
•	    if(Trigger.isBefore) EmissionRecordHandler.before(Trigger.new, Trigger.oldMap);
•	    if(Trigger.isAfter) EmissionRecordHandler.after(Trigger.newMap);
•	}
•	Handler pattern (pseudo):
•	public with sharing class EmissionRecordHandler {
•	    public static void before(List<Emission_Record__c> newList, Map<Id, Emission_Record__c> oldMap){
•	        // validate & set defaults
•	    }
•	    public static void after(Map<Id, Emission_Record__c> newMap){
•	        // collect project ids & call ProjectService.recalculateTotals(projectIds)
•	    }
•	}
Developer checklist for Phase 5
•	Create service classes (ProjectService, EmissionService, AuditService).
•	Implement triggers and handlers (bulk-safe).
•	Add async jobs (Queueable/Batch as needed).
•	Implement external callout classes with Named Credential usage.
•	Add Apex error logging object and logic.
•	Write comprehensive test classes with callout mocks and async coverage.
•	Run all tests and validate code coverage; fix failing tests before deployment.

Phase 6: User Interface Development
•	We designed a custom Lightning App for GreenCRM to ensure smooth navigation for sales reps and sustainability managers.
•	Created record pages for Customers, Energy Providers, and Projects with customized layouts.
•	Added tabs for key objects (e.g., "Customer Portfolio," "Carbon Footprint Tracking").
•	Built a dedicated Home Page with dashboards showing live KPIs: total renewable subscriptions, CO₂ saved, and active leads.
•	Used the Utility Bar for quick access to Green Tips, Support Requests, and Knowledge Articles.
•	Developed Lightning Web Components (LWCs) for:
o	Displaying a customer’s real-time carbon savings.
o	A comparison chart between renewable vs. non-renewable costs.
•	Integrated Apex with LWC to pull live data from Salesforce records.
•	Used Events in LWC to update CO₂ metrics dynamically when a sales record changes.
•	Implemented Wire Adapters & Imperative Apex Calls for fetching customer subscriptions.
•	Added Navigation Service for seamless movement between customer profiles, project dashboards, and insights.
________________________________________
Phase 7: Integration & External Access
•	Configured Named Credentials for secure access to third-party carbon-tracking APIs.
•	Integrated with External Services to fetch renewable energy price trends.
•	Set up REST API Web Services to share GreenCRM customer reports with external partner systems.
•	Implemented callouts for pulling CO₂ emission factor data from sustainability APIs.
•	Used Platform Events to trigger alerts when customers achieve a milestone (e.g., 1 Ton CO₂ saved).
•	Leveraged Change Data Capture to update external dashboards in real-time when GreenCRM data changes.
•	Connected with Salesforce Connect for seamless integration with government sustainability datasets.
•	Enforced API Limits monitoring to ensure smooth external communications.
•	Implemented OAuth Authentication for secure partner integrations.
•	Configured Remote Site Settings for approved green energy data sources.
________________________________________
Phase 8: Data Management & Deployment
•	Used Data Import Wizard to load initial customer and subscription data.
•	Leveraged Data Loader for bulk imports of energy provider datasets.
•	Applied Duplicate Rules to avoid duplicate records of customers or green projects.
•	Scheduled Data Export for weekly backups of all sustainability reports.
•	Used Change Sets for moving configurations between sandbox and production.
•	Decided on Managed Packages for reusable GreenCRM components.
•	Implemented ANT Migration Tool for automated deployments.
•	Standardized VS Code with SFDX for source-driven development and team collaboration.
________________________________________
Phase 9: Reporting, Dashboards & Security Review
•	Created Tabular, Summary, and Matrix Reports for:
o	Customer adoption rate of renewable energy.
o	Total carbon offset per project.
o	Regional comparison of CO₂ savings.
•	Defined Custom Report Types to combine Customers, Projects, and Energy Providers.
•	Built Interactive Dashboards showing key sustainability metrics.
•	Implemented Dynamic Dashboards tailored for Sales Managers, Sustainability Officers, and Executives.
•	Strengthened Sharing Settings to protect sensitive customer sustainability data.
•	Applied Field Level Security to restrict financial fields visibility.
•	Configured Session Settings for tighter login controls.
•	Enforced Login IP Ranges for admin access.
•	Monitored changes using Audit Trail.
________________________________________
Phase 10: Final Presentation & Demo Day
•	Prepared a Pitch Presentation showcasing GreenCRM’s impact: renewable adoption rate and environmental savings.
•	Conducted a Live Demo simulating a sales rep onboarding a new customer and generating a CO₂ savings report.
•	Collected Feedback from mentors, highlighting scalability and real-world relevance.
•	Delivered Handoff Documentation including system architecture, user guide, and deployment steps.
•	Showcased the project on LinkedIn and GitHub as a professional sustainability-focused Salesforce CRM solution.

