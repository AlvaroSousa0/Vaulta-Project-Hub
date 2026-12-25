# Vaulta Project Hub — Roadmap

**Status:** Proposed  
**Rule:** A phase is not complete merely because its UI exists. Use the acceptance criteria for each delivery.

## V0 — Discovery and technical plan

- [ ] Review the product specification.
- [ ] Identify ambiguities and contradictions.
- [ ] Decide whether the first version needs a separate NestJS API or can begin with a simpler backend arrangement.
- [ ] Propose repository structure.
- [ ] Propose initial data model.
- [ ] Define V1 acceptance criteria.
- [ ] Obtain approval before major implementation.

**Exit criteria:** approved architecture, scope, structure and implementation plan.

## V1 — Interface and navigation

- [ ] Establish application shell and visual system.
- [ ] Build responsive sidebar and top navigation.
- [ ] Build Overview.
- [ ] Build Roadmap & Tasks views.
- [ ] Build Architecture view.
- [ ] Build Modules catalog and detail views.
- [ ] Build Technology Stack view.
- [ ] Build Documentation interface.
- [ ] Build Learning Center.
- [ ] Build Decision Log.
- [ ] Add loading, empty and error states.
- [ ] Clearly label all demo or seed data.
- [ ] Document local setup.

**Exit criteria:** navigable, responsive interface with coherent visual design; no false claims of real persistence.

## V2 — Persistence and core operations

- [ ] Confirm and implement database schema.
- [ ] Configure PostgreSQL and Prisma.
- [ ] Add versioned migrations.
- [ ] Persist phases and tasks.
- [ ] Implement task CRUD and status changes.
- [ ] Persist modules and technology records.
- [ ] Persist decisions.
- [ ] Persist Markdown documents.
- [ ] Calculate progress from persisted data.
- [ ] Add server-side validation and error handling.
- [ ] Add tests for important rules.
- [ ] Define and implement appropriate access protection.

**Exit criteria:** core project information survives reloads and can be created, read, updated and deleted through supported UI flows.

## V3 — Documentation and AI context

- [ ] Improve Markdown editor and preview.
- [ ] Add document revision history.
- [ ] Add global search.
- [ ] Add activity history.
- [ ] Implement Export AI Context.
- [ ] Include current status, tasks, architecture and active decisions in export.
- [ ] Exclude secrets and unnecessary personal data.
- [ ] Add Markdown download and copy actions.
- [ ] Test export against actual persisted data.

**Exit criteria:** a current, useful and safe Markdown context package can be generated from Hub data.

## V4 — GitHub integration and automation

- [ ] Define required GitHub permissions and data scope.
- [ ] Implement secure GitHub authorization.
- [ ] Connect selected repository.
- [ ] Display commits, branches, issues and pull requests.
- [ ] Associate tasks with commits or pull requests.
- [ ] Display repository activity.
- [ ] Add synchronization and failure states.
- [ ] Document token handling and permission revocation.

**Exit criteria:** authorized repository information is displayed reliably without exposing credentials.

## Backlog / future possibilities

- [ ] Backup and restore.
- [ ] More advanced dependency visualization.
- [ ] Calendar or timeline view.
- [ ] Additional export formats.
- [ ] Notifications and reminders.
- [ ] Multiple project support, if needed.
- [ ] Mobile-optimized workflows.

## Working agreement

- Work on one small increment at a time.
- Agree on scope before major changes.
- Verify acceptance criteria before marking work complete.
- Update this roadmap when scope or sequencing changes.
- Do not treat planned items as implemented.
