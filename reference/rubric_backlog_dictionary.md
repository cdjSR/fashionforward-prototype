# Source requirements (copied verbatim from the course and our Product Workbook)

## Rubric — Solution Design Brief, Section 4. Interactive Prototype

Include one interactive prototype that supports the selected design scope. You do not need to show every screen in the system.

Your prototype should build on the concept sketches from Milestone 3, showing how your team's understanding of the design evolved as you developed workflows, data flows, and a backlog.

You may use Figma, Axure, or a GenAI prototyping tool such as Claude or v0 to create your prototype.

Use your data dictionary to generate realistic sample data for your prototype so that screens, reports, and data grids show meaningful content rather than generic placeholders. Screens generated with default fields and placeholder data that do not reflect your data dictionary do not count.

As you prepare this deliverable, you may refine the prototype to improve alignment with your workflow, DFD, backlog, stakeholder needs, or feedback from class activities.

Your prototype should include 3–5 key connected screens or interactions that help stakeholders understand:
- how users complete key process steps
- how users view, enter, or update important data
- the main actions available on the screen
- what happens next after a user action
- support for multiple roles where relevant
- relevant CRUD actions where appropriate for the project

Include a Prototype Rationale that explains:
- the key design decisions your team made and why — what user need, workflow requirement, or data constraint drove each choice
- which workflow(s) the prototype supports
- the connected user stories and key acceptance criteria (include story IDs)
- the main user role(s)
- the key data shown or updated, and how your Data Dictionary informed the field design, layout, or sample data

## User stories (ID · Name · Story · Epic · Acceptance criteria · Priority · Dependencies · Open question)

**1d · Supplier compliance status view**
As a supplier, I want to be able to continuously see the compliance monitoring status of any forms my company submits, so that I can work with my team to prepare for any corrective processes that might occur.
Epic: Data Validation and Compliance Monitoring · Priority: Low · Dependencies: 1e, 3c
1. Compliance status updates whenever a review step is completed, and flagged issues notify the supplier and FashionForward at the same time, within 3 hours.
2. Each flagged issue shows the Supplier Relations Manager as the FashionForward contact and a response date no more than 7 days after the flag.
3. Each flagged form names the threshold that was violated and the value that was submitted.
Open question: If a compliance issue is flagged, will the supplier be able to resubmit the form or any subsequent forms, or will access be locked?

**1g · Supplier labor practice review**
As the Sustainability and Compliance Director, I want to review the labor practices of our suppliers, so that we can promote a sustainable end-to-end process for our consumers.
Epic: Data Validation and Compliance Monitoring · Priority: High · Dependencies: 1e
1. Labor practice violations are flagged as compliance violations within 3 hours of submission, the same as environmental violations.
2. Every labor practice submission is checked against company thresholds when it is submitted.
3. The Sustainability and Compliance Director can view labor practice records for any supplier or subcontractor, filtered by supplier, country, or date.
Open question: How will the labor data integration process adapt to suppliers who are subcontracting?

**3a · Supplier Portal Access**
As a supplier with limited technical resources and unreliable internet, I want one simple portal that works offline and tells me exactly what to fix when a submission is rejected, so that I can submit information once without waiting days for help.
Epic: Supplier Submission Portal · Priority: Medium · Dependencies: 3c, 3f
1. A supplier can start a request, complete the form offline, and save it on their phone or device.
2. Once the supplier can reconnect to the system online, the saved offline request will automatically start uploading to the system.
3. If any information is missing or potentially incorrect, the system checks before submission and indicates which part of the document is causing the issue, why it's causing the issue, and what information needs to be entered.
Open question: How much space will each request take up on the device?

**3d · Overdue request tracking**
As a Supplier Relations Manager, I want to be able to see which suppliers have overdue requests, so that we can ensure participation.
Epic: Supplier Submission Portal · Priority: High · Dependencies: 3c
1. Through the Supplier Manager role in the portal, a Supplier Relations Manager can see suppliers and any requests along with their respective information.
2. In the portal, requests are highlighted by priority, and overdue requests get a red highlight and an "Overdue" label.
3. Through the Supplier Manager role, they are able to filter out any request by supplier, due dates, whether it's overdue, and request type.
Open question: Would supplier managers or automation be in charge of changing deadlines if suppliers ask for an extension on deadlines?

**4c · Role-based access control**
As the Data Security Officer, I want each user role to see only the supply chain data it is permitted to access, so that sensitive supplier and personal information stays protected while each team still gets the data it needs.
Epic: Access Control and Security · Priority: Highest · Dependencies: None
1. Each role (Sustainability and Compliance, Quality Assurance, Supply Chain Analytics, Logistics, Supplier Relations, IT, Supplier, Public) has a documented permission set
2. A user who opens a record outside their role sees an "access denied" message and no data from that record
3. Supplier users can view only their own requests and submissions
4. Internal users sign in with multi-factor authentication
Open question: Who approves changes to a role's permissions?

## Data dictionary entries (Field · Description · Type · Length · Default · Allowed values / format)

**Certification Status** · A certification's current validity for a batch is displayed on its trace record. · Text - alphabetic characters · 10 · Default: Pending · Values: Valid, Pending, Revoked, Expired

**Sync Status** · The current state of the form's reception to the system; important for forms submitted offline · Text - alphabetic characters · 10 · Default: Draft · Values: Draft, Queued, Synced, Failed

**Batch Number** · Identifies the production batch that a product belongs to and links each product to its supplier, certificates, and records. · Text - alphanumeric characters · 15 · Default: None · Format: FFB-???-###-??? (# = numbers, ? = letters), unique for every supplier

**Priority** · The urgency of a supplier request, used to order and highlight requests for Supplier Relations Managers · Text - alphabetic characters · 6 · Default: Medium · Values: High, Medium, Low
