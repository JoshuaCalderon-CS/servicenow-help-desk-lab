# ServiceNow Help Desk Lab

## Project Summary
Built an end-to-end remote help desk simulation in a ServiceNow Personal Developer Instance to practice Tier 1-3 support workflows. The instance consisted of ticket intake, prioritization, escalation, customer communication, SLA tracking, knowledge management, mobile-device support, employee onboarding/offboarding, service-catalog fulfillment, and operational reporting (This is a self-made lab simulation using fake users and scenarios, it is not real work experience).

## Technologies and Concepts
* ServiceNow IT Service Management
* Incident, Knowledge, and Service Catalog modules
* Users, groups, roles, assignment queues, and Tier 1-3 escalation
* Impact and urgency determining priority
* SLA start, pause, resume and completion conditions
* Visible comments for customer as well as internal work notes, resolution codes and notes
* Mobile activation, eSIM provisioning, and simulated MDM enrollment
* Account access, VPN, DNS, Microsoft Office, and onboarding & offboarding workflows
* Created and utilized Platform Analytics Dashboards and Data Visualizations

## What I Built

### Support Organization

* Created Tier 1, Tier 2, and Tier 3 remote help desk assignment groups.
* Created fake support technicians, a help desk manager, and end users.
* Assigned  group membership and ServiceNow itil role
* Tested ticket visibility and ownership by impersonating different technicians.

## Incident Management Workflow
Created and resolved eight simulated incidents spanning common help desk scenarios:
 
  1. Password-reset and account-access failure
  2. VPN authentication failure escalated from Tier 1 to Tier 2
  3. Microsoft Word crashing when opening a document
  4. Replacement smartphone activation and configuration
  5. Employee offboarding and access revocation
  6. Multi-user email-service outage treated as a P1 incident
  7. Carrier-side eSIM provisioning failure
  8. Home-network DNS misconfiguration preventing internet and VPN access

I practiced accurate categorization, impact/urgency-based prioritization, assignment, escalation, internal documentation, customer updates, troubleshooting, validation, and formal resolution, for each ticket.

## Custom SLA

Created **Remote Help Desk P3 Resolution - 8 Hours** with:

* Incident table and 24x7 schedule
* Start condition: active P3 incident
* Pause condition: incident placed on hold
* Stop condition: incident resolved or closed
* Cancel condition: incident cancelled

Validated the SLA by attaching it to test incidents and confirming that it paused, resumed, and completed as ticket states changed.

## Knowledge Management

Created the **Remote Help Desk Knowledge Base** and published five troubleshooting articles:

* VPN authentication troubleshooting
* Safe account unlock and password reset
* Replacement company mobile-device activation
* Secure employee offboarding and access revocation
* Microsoft Word crash troubleshooting

Each article includes symptoms, troubleshooting steps, validation, safety considerations, and escalation criteria.

## Service Cataloge and Onboarding
Built a **New Employee On-Boarding** catalog item with variables for employee name, start date, department, hiring manager, work location, and required equipment/applications/access.

Submitted and fulfilled a simulated request through:

* Manager approval
* Department-head approval
* Order fulfillment
* Deployment
* Completion

Processed the resulting request, request item, and catalog tasks, including assignment and fulfillment by the help desk.

## Analytics Dashboard

Built the **Remote Help Desk Operations Dashboard** with visualizations for:

* Incidents by state
* Incidents by category
* SLA performance by stage

Used assignment-group and SLA-definition filters to isolate lab data from the default ServiceNow demonstration records.

## Project Evidence/Screenshots

### Final Operations Dashboard

![Final ServiceNow operations dashboard showing eight resolved incidents and three completed SLAs](screenshots/01-final-operations-dashboard.png)

*Final dashboard confirming eight resolved incidents across four support categories and three completed custom SLA records.*

### Active Ticket Queue and SLA Monitoring

![Dashboard showing resolved, in-progress, and on-hold incidents](screenshots/02-active-queue-dashboard.png)

*Dashboard during active operations, demonstrating ticket-state tracking and paused SLA monitoring.*

### Tier 1 to Tier 2 VPN Escalation

![ServiceNow VPN incident activity showing Tier 1 to Tier 2 escalation](screenshots/03-vpn-tier-escalation.png)

*Tier 1 troubleshooting was documented before escalation to Tier 2, allowing the next technician to continue without repeating completed steps.*

### Custom SLA Paused

![Custom eight-hour P3 resolution SLA in paused state](screenshots/04-custom-sla-paused.png)

*The custom P3 resolution SLA paused correctly when the incident was placed On Hold.*

### Custom SLA Completed

![Custom eight-hour P3 resolution SLA completed](screenshots/05-custom-sla-completed.png)

*The SLA resumed and completed successfully after the incident was returned to active work and resolved.*

### New-Employee Onboarding Workflow

![Completed ServiceNow onboarding request workflow](screenshots/06-onboarding-workflow.png)

*The onboarding request completed manager approval, department approval, order fulfillment, deployment, and final completion.*

### Catalog Task Fulfillment

![Completed onboarding catalog tasks assigned to Tier 1](screenshots/07-onboarding-catalog-tasks.png)

*Equipment fulfillment and deployment tasks were assigned to Tier 1 and completed by the simulated technician.*

### Tiered Support Organization

![ServiceNow Tier 1 Tier 2 and Tier 3 support groups](screenshots/08-tiered-support-groups.png)

*Tier 1, Tier 2, and Tier 3 assignment groups were configured to support structured ticket ownership and escalation.*

### Knowledge Base Articles

![Published Remote Help Desk knowledge articles](screenshots/09-knowledge-base-articles.png)

*Published five troubleshooting articles covering account access, VPN authentication, mobile-device activation, employee offboarding, and Microsoft Word issues.*