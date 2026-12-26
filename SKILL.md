---
name: swp-playbook
description: >-
  Build a free Strategic Workforce Planning (SWP) module on Semantius. Use for
  requests to build an SWP, headcount planning, workforce forecasting or
  hiring plan system, in any wording. Typical entities: Employee, Department,
  Job Role, Location, Planned Hire, Demand Forecast, Workforce Plan, Headcount
  Snapshot, Labor Cost Rate, Headcount Request, Workforce Budget, Position.
  Agent-first system of record: entities, relationships, roles, permissions,
  rules and business logic, from a data model driven by metadata.
---

# SWP Playbook

Build a Strategic Workforce Planning (SWP) module on the
[Semantius](https://www.semantius.com) operational data platform.
Whether it already exists on the user's instance is unknown until the
module-exists check below. If it exists, extend it. If it does not
exist, build it new.

Features. The core features are always included. Common features are
included in the common setup. Also available features are included only when
the user chooses them in the questionnaire. Every entity and enum belongs to
every feature that needs it and is built once, when at least one of its
features is included, adjusted only by naming rules and by deduplication
against the user's instance.

**Core:**

- Current workforce. Entities: Employee, Department, Job Role, Location.
  Enums: Employment Type.
- Hiring plan. Entities: Planned Hire, Department, Job Role, Location.
  Enums: Employment Type.
- Workforce demand planning. Entities: Demand Forecast, Workforce Plan,
  Department, Job Role, Location. Enums: Job Family.

**Common:**

- Headcount tracking against plan. Entities: Headcount Snapshot, Demand
  Forecast, Department, Job Role.
- Workforce cost planning. Entities: Labor Cost Rate, Demand Forecast, Job
  Role, Location. Enums: Job Level.
- Headcount requests. Entities: Headcount Request, Department, Job Role.
  Enums: Employment Type, Request Reason.
- Workforce budgets. Entities: Workforce Budget, Demand Forecast,
  Department, Labor Cost Rate.
- Position planning. Entities: Position, Department, Employee, Job Role,
  Location. Enums: Employment Type.

**Also available:**

- Scenario planning. Entities: Scenario Assumption, Workforce Scenario,
  Demand Forecast, Workforce Plan.
- Expected departures. Entities: Expected Departure, Employee. Enums:
  Departure Reason.
- Multi-step headcount approval. Entities: Headcount Approval, Headcount
  Request. Enums: Request Reason.
- Workforce gap analysis. Entities: Workforce Gap, Demand Forecast,
  Department, Job Role.
- Workforce supply forecast. Entities: Attrition Assumption, Supply
  Forecast, Department, Employee, Job Role.
- Critical roles. Entities: Critical Role Assessment, Job Role.
- Workforce action planning. Entities: Workforce Action, Workforce Gap.
  Enums: Action Type.
- Planning cycles and submissions. Entities: Department Submission, Planning
  Cycle, Demand Forecast, Department, Workforce Plan.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Succession planning. Entities: Employee, Job Role, Successor.
- Business goal alignment. Entities: Business Goal, Demand Forecast,
  Workforce Plan.
- Contingent workforce planning. Entities: Contingent Worker, Department,
  Job Role, Vendor.
- Driver-based demand planning. Entities: Business Driver, Demand
  Forecast, Driver Forecast, Job Role, Staffing Ratio.
- Plan approval. Entities: Plan Approval, Workforce Plan.
- Plan reviews. Entities: Plan Review, Workforce Plan.
- Reusable approval routes. Entities: Approval Route, Approval Route Step,
  Headcount Approval, Headcount Request.
- Workforce targets. Entities: Target Measurement, Workforce Target.
- Planned internal moves. Entities: Department, Employee, Job Role,
  Planned Move.
- Employee skills inventory. Entities: Employee, Employee Skill, Skill.
- Position budgets. Entities: Position, Position Budget.
- Reorganization planning. Entities: Department, Employee, Position,
  Reorganization, Reorganization Change.
- Skill needs by job role. Entities: Job Role, Role Skill Requirement,
  Skill.
- Budgets by cost center. Entities: Cost Center, Department, Workforce
  Budget.
- Demand from projects. Entities: Demand Forecast, Job Role, Project,
  Project Headcount Need.
- Labor market research. Entities: Job Role, Labor Market Benchmark,
  Location.
- Workforce risks. Entities: Workforce Risk.
- Automation impact planning. Entities: Automation Assessment, Job Role.
- Workforce needs by goal. Entities: Business Goal, Demand Forecast,
  Workforce Need, Workforce Plan.
- Workforce reduction planning. Entities: Department, Employee, Layoff
  Notice, Location, Reduction Selection, Workforce Reduction.
- Work activity analysis. Entities: Job Role, Role Activity, Work
  Activity.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Recruiting (Department, Employee, Job Role, Location, Position, Skill,
  Vendor)
- Core HR (Cost Center, Department, Employee, Job Role, Location,
  Position)
- Financial Planning and Budgeting (Business Goal, Cost Center,
  Department, Position, Project, Vendor)
- Learning and Development (Department, Employee, Job Role, Skill)
- Talent and Succession Management (Business Goal, Employee, Job Role,
  Skill)
- Compensation Management (Department, Employee, Job Role, Location,
  Position)
- Workforce Scheduling (Employee, Location)
- Performance Management (Business Goal, Employee, Skill)

Similar products: ChartHop, Orgvue, Workday Adaptive Planning, Visier, eQ8,
Agentnoon, Dayforce Strategic Workforce Planning, HiBob, Anaplan, TeamOhana.

**Notes (modeling facts the build applies):**

- Critical Role Assessment holds how much the job role matters in its rating
  field.

Requirements, checked first in step 1. Nothing is built before
they are met. Anything missing is offered together, not one
surprise at a time. The requirements are a Semantius instance,
the companion skill (named use-semantius, or semantius-cli in
environments where skills are uploaded), the Semantius CLI, and
Bun. npx skills is optional. In environments that support it,
npx skills can install a missing skill. Tell the user this list
up front.

## Procedure

1. **Install check.** Tell the user the requirements above, then
   "Checking requirements...". Bun runs the check script. If Bun
   itself is missing, offer to install it first (https://bun.sh).
   The script cannot report its own missing runtime. Then, from
   this skill's directory, run `bun scripts/check-install.ts`.
   The script checks install provenance, the Semantius CLI and
   Bun. It does not update skills. Follow its verdicts together,
   not one at a time. A "stop" verdict means a required piece is
   missing. Offer to install it. Install it if the user says
   yes, then rerun the check. Stop only if the user declines. A
   "warn" verdict means proceed, but tell the user what the
   warning says. One warning needs a separate check first: the
   script cannot see uploaded skills, so missing npx provenance
   does not prove the companion skill is missing. Check the
   available skills for use-semantius and for semantius-cli.
   Either name counts as present, including an uploaded skill.
   Treat the companion skill as missing only if neither name is
   available. If it is missing and this environment supports
   npx skills, offer to install it with
   `npx skills add semantius/semantius-cli`, then rerun the
   check. If skills are uploaded or managed by this environment
   and npx cannot install into it, npx will not fix this. Tell
   the user to add or upload the companion skill from
   https://github.com/semantius/semantius-cli through this
   environment's skill settings or upload. The skill name is
   use-semantius. It may appear as semantius-cli after upload.
   Then rerun this step. Stop only if neither companion skill
   is available and the user declines or cannot add it. Read
   the companion skill instructions before building. Check the
   Semantius CLI version against the companion skill docs. If
   the CLI is outdated, warn the user and continue. Do not stop
   for an outdated CLI. If there is no network, skip the
   version check.

2. **Module-exists check.** Tell the user "Checking the instance
   for an existing module…". Then, from this skill's directory, run
   `bun scripts/check-module.ts`. It reports whether module
   `swp` ("Strategic Workforce Planning") already exists. It
   also lists other modules holding these entities as overlap
   evidence. An exact hit means extend that module and never
   rebuild it. For overlap, judge it yourself. Generic entities
   prove nothing. Domain entities suggest this domain under
   another name, so extend that module instead of building a
   twin. Inspect existing entities (users, departments, people)
   and reuse them through the companion skill's deduplication.

3. **Questionnaire or common setup.** The features above decide the
   scope: every entity is in at least one of them. Fields, lifecycle
   states, who takes each step and the instance comparison are
   left to the companion skill. Start with the features. The
   companion skill shows the full entity list after this step,
   before anything is created. If the user asks for details
   earlier, show them.

   First read the initial request against the features above. A feature the
   request already asks for or rules out is taken as answered and is not
   asked again.

   Then ask upfront: "We recommend a short questionnaire first, so the setup
   fits your company. Or we can implement the common setup now." In the same
   message, tell the user what else is possible: "On request we can also add
   Succession planning, Business goal alignment, Contingent workforce
   planning, Driver-based demand planning, Plan approval and 16 more. Just
   ask if you want to see the full list." This is information, not a
   question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Headcount tracking against plan,
   Workforce cost planning, Headcount requests, Workforce budgets, Position
   planning), and apply any feature choices already named in the request.
   Also available features (Scenario planning, Expected departures,
   Multi-step headcount approval, Workforce gap analysis, Workforce supply
   forecast, Critical roles, Workforce action planning, Planning cycles and
   submissions) are included only when the request or questionnaire chooses
   them.

   If the user chooses the questionnaire, ask which features to include, in
   two messages. The core features are always included and are not listed.
   List the common features with the entities each holds, say "We recommend
   including all of these" and ask whether the user wants them all. The
   reply is "all", "none" or the features the user wants. After the answer,
   list the also available features the same way, without a recommendation,
   and ask "Do you want any of these too?" The reply is "none", "all" or the
   features the user wants. With one feature in a list, ask in the singular.
   An included feature brings all its entities and enums. A feature that is
   not included brings none of them. An entity that an included feature also
   has is still built.

   After the questionnaire or the common setup, do not ask a second scope
   question.

4. **Build** per the companion skill, as module
   "Strategic Workforce Planning" with slug `swp`, exactly
   that name and slug, so the next run's check finds it. The
   entity list of the included features is the
   decided scope. Hand it over as decided. Confirm it with the
   user as yes, or add, drop or rename. Never ask all-entities
   versus core-entities. That re-decides scope the user already
   settled. Verify that module verification ends with
   "Nothing created or changed".

5. **Report the counts first.** Start the final response with the
   counts from verification: how many entities, fields, rules and
   relationships were created. If the verification output starts
   with a line containing those counts, copy that counts line
   exactly as the first line of the final response. These numbers
   are the headline result and must always be shown. Never omit
   them, paraphrase them, or partially restate them. Never skip
   the verification run that produces them.
