---
name: swp-playbook
description: >-
  Build a free Strategic Workforce Planning (SWP) module on Semantius. Use for
  requests to build an SWP, headcount planning, workforce forecasting or
  hiring plan system, in any wording. Typical entities: Demand Forecasts,
  Workforce Plans, Departments, Job Roles, Employees, Workforce Gaps,
  Workforce Actions, Labor Cost Rates, Headcount Requests, Scenarios, Planned
  Hires, Positions, Locations, Strategic Goals, Supply Forecasts. Agent-first
  system of record: entities, relationships, roles, permissions, rules and
  business logic, from a data model driven by metadata.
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

- Workforce demand forecasting. Entities: Demand Forecasts, Workforce Plans,
  Departments, Job Roles. Enums: Job Family, Job Level.
- Current workforce baseline. Entities: Employees, Departments, Job Roles.
  Enums: Employment Type, Job Family, Job Level.
- Workforce gaps. Entities: Workforce Gaps, Demand Forecasts, Departments,
  Job Roles. Enums: Gap Cause.
- Workforce actions. Entities: Workforce Actions, Workforce Gaps. Enums:
  Action Type.

**Common:**

- Labor cost planning. Entities: Labor Cost Rates, Demand Forecasts, Job
  Roles.
- Headcount requests. Entities: Headcount Requests, Departments, Job Roles.
  Enums: Employment Type, Request Reason.
- Scenario planning. Entities: Scenarios, Demand Forecasts, Workforce Plans.
- Hiring plans. Entities: Planned Hires, Departments, Job Roles.
- Position planning. Entities: Positions, Departments, Employees, Job Roles,
  Locations. Enums: Employment Type.
- Strategic goals. Entities: Strategic Goals, Demand Forecasts.
- Workforce supply forecasting. Entities: Supply Forecasts, Departments,
  Employees, Job Roles.

**Also available:**

- Critical roles. Entities: Critical Role Assessments, Job Roles.
- Plan reviews. Entities: Plan Reviews, Workforce Plans.
- Headcount budgets. Entities: Headcount Budgets, Demand Forecasts,
  Departments, Labor Cost Rates.
- Attrition rates. Entities: Attrition Rates, Departments, Job Roles. Enums:
  Attrition Type.
- Department plan contributions. Entities: Department Plans, Demand
  Forecasts, Departments, Workforce Plans.
- Multi-step approvals. Entities: Approval Steps, Headcount Requests,
  Workforce Plans.
- Skill requirements. Entities: Job Role Skills, Skills, Job Roles. Enums:
  Proficiency Level, Skill Category.
- Planning by location. Entities: Locations, Demand Forecasts.

**On request:**

These features are not part of the setup or the questionnaire. Step 3 tells
the user that they exist. Show the whole list when the user wants to see it.
When the user asks for one, in the initial request or later, build it with
these entities as the starting point. Reuse the ones the module already has.

- Driver-based forecasting. Entities: Business Drivers, Demand Forecasts,
  Driver Values, Job Roles, Staffing Ratios.
- Expected departures. Entities: Employees, Expected Departures.
- Planning assumptions. Entities: Planning Assumptions.
- Workforce risks. Entities: Workforce Risks.
- Succession plans. Entities: Employees, Job Roles, Succession Candidates.
- Contingent workers. Entities: Contingent Workers, Departments, Job
  Roles.
- Employee skills. Entities: Employee Skills, Employees, Skills.
- Internal moves. Entities: Departments, Employees, Internal Moves, Job
  Roles.
- Planned workforce changes. Entities: Departments, Employees, Job Roles,
  Planned Workforce Changes.
- Reorganization planning. Entities: Departments, Job Roles, Position
  Changes, Positions, Reorganizations.
- Labor market data. Entities: Job Roles, Labor Market Benchmarks,
  Locations.
- Planning team. Entities: Plan Team Members.
- Reusable approval chains. Entities: Approval Chain Steps, Approval
  Chains, Approval Steps, Headcount Requests.
- Workforce reductions. Entities: Affected Employees, Employees,
  Locations, Workforce Reductions.
- Automation assessments. Entities: Automation Assessments, Demand
  Forecasts, Job Roles.
- Employee allocations. Entities: Employee Allocations, Employees,
  Projects.
- Future skill needs. Entities: Skill Forecasts, Skills.
- Hiring limits. Entities: Departments, Hiring Limits, Job Roles.
- Project-based demand. Entities: Job Roles, Project Staffing Needs,
  Projects.
- Activity analysis. Entities: Activities, Job Activities, Job Roles.
- Position openings. Entities: Position Openings, Positions.
- Goal workforce impacts. Entities: Goal Workforce Impacts, Job Roles,
  Strategic Goals.
- Headcount targets. Entities: Departments, Headcount Targets, Job Roles,
  Workforce Plans.
- Layoff notices. Entities: Affected Employees, Employees, Layoff Notices,
  Workforce Reductions.
- Planning cycles with shared deadlines. Entities: Department Plans,
  Departments, Planning Cycles, Workforce Plans.

**Related domains:**

These are separate systems next to this one, not part of this module, each
with the entities it shares with this playbook. A shared entity may already
exist on the instance, also under another name: look for it first and link
to it.

- Core HR (Departments, Employees, Job Roles, Locations, Positions,
  Skills)
- Recruiting (Departments, Employees, Job Roles, Locations, Positions,
  Skills)
- Financial planning and budgeting (Departments, Positions, Projects,
  Strategic Goals)
- Compensation management (Employees, Job Roles, Positions)
- Learning management (Departments, Employees, Job Roles, Skills)
- Succession and talent management (Skills)
- Shift scheduling (Employees, Locations)
- Performance management (Employees, Skills, Strategic Goals)

Similar products: ChartHop, Orgvue, Workday Adaptive Planning, TeamOhana,
Dayforce Strategic Workforce Planning, HiBob, Visier, Agentnoon, eQ8.

**Notes (modeling facts the build applies):**

- Workforce Action records the date a layoff notice is due and the date it
  was given (layoff notice law).

**Implementation notes (not part of the build):**

What systems of this kind can do with these entities beyond keeping their
records, such as exchanging data with another system, the most used first.
The module works without it, with records entered by hand. A note belongs to
all the entities it names: when one of them is not built, because the user
left out its feature or the entity, the note is dropped too. Set none of it
up during the build, and do not ask about it. Step 5 writes it down for the
user.

- Employee data sync from the HR system (Departments, Employees, Job
  Roles): Bring current employees, roles and departments in from the HR
  system on a schedule.
- Approved headcount to the recruiting system (Headcount Requests,
  Positions): Open a job in the recruiting system when headcount is approved
  and bring the hire back.
- Headcount cost exchange with the finance system (Headcount Budgets,
  Labor Cost Rates): Exchange planned workforce cost and budgets with the
  finance or accounting system.
- Approved changes back to the HR system (Positions): Write approved
  positions and position changes back to the HR system.
- Visual org chart modeling (Position Changes, Positions,
  Reorganizations): Move people and positions by drag and drop in an org
  chart to design a future structure.
- Attrition prediction (Attrition Rates, Employees): Calculate expected
  turnover from past exits with a statistical model.
- AI suggestions for the plan (Planned Hires, Workforce Actions, Workforce
  Gaps): Have an AI model propose hires or actions that close a gap and rank
  them by effect.
- Labor market data feed (Labor Market Benchmarks): Load talent supply and
  pay figures from an outside data provider.
- Matching jobs to standard roles (Employees, Job Roles, Positions):
  Suggest with AI which standard job role each position or employee belongs
  to.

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
   Driver-based forecasting, Expected departures, Planning assumptions,
   Workforce risks, Succession plans and 20 more. Just ask if you want to
   see the full list." This is information, not a question.

   If the user chooses the common setup, or gives no preference, include the
   core features and the common features (Labor cost planning, Headcount
   requests, Scenario planning, Hiring plans, Position planning, Strategic
   goals, Workforce supply forecasting), and apply any feature choices
   already named in the request. Also available features (Critical roles,
   Plan reviews, Headcount budgets, Attrition rates, Department plan
   contributions, Multi-step approvals, Skill requirements, Planning by
   location) are included only when the request or questionnaire chooses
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

   Before that response, write `swp-automations-requirements.md` with the
   implementation notes whose entities are all in the module now, in the
   folder you work in, or hand it to the user as a file when there is none.
   Leave out every note with an entity that was not built. For each one:
   what has to happen, the entities it works with, how the work is done by
   hand until then, and what is to be decided (the tool, the connection, how
   often). Set nothing up and ask nothing. When no note is left, write no
   file.

   After the counts, tell the user in one sentence where the file is and
   that the module works without it.

   The user can have any of them set up later, in a separate session, or
   connect it with a tool such as Zapier. When you are asked to, pick the
   most direct way the other tool supports: a webhook if it can send its
   changes, otherwise a schedule for the agent, otherwise a file import.
