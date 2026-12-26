# Methodologies

Areas: agile practices and software delivery. Questions are original.

### MET-01 (concept)
Q: When would you choose Kanban over Scrum?
Expected: flow and unplanned work vs sprint goal; WIP limits; adapts to context without dogma.

### MET-02 (concept)
Q: What belongs in a Definition of Done, and who benefits?
Expected: shared quality bar (tests, review, deployable, observable); distinct from acceptance criteria; evolves.

### MET-03 (design)
Q: The team keeps missing its forecasts. What do you do?
Expected: look at data and causes (scope, dependencies, interruptions); smaller items; forecast with throughput ranges; no blame.

### MET-04 (concept)
Q: Trunk-based development or long-lived branches?
Expected: small frequent merges, feature flags, fast CI; merge risk of long branches; conditions needed first.

### MET-05 (concept)
Q: Differentiate continuous integration, delivery and deployment.
Expected: integrate at least daily with automated checks; always releasable; every change released automatically.

### MET-06 (concept)
Q: How do you balance unit, integration and end-to-end tests?
Expected: fast tests in most places; integration where the risk is; few end-to-end; flakiness cost.

### MET-07 (concept)
Q: When is TDD worth it for you, and when not?
Expected: feedback and design pressure; useful for logic and bug fixes; exploratory spikes differ; honest experience.

### MET-08 (design)
Q: How do you run code review so it improves quality without stalling delivery?
Expected: small changes; automate style; focus on design and risk; response time; respectful comments.

### MET-09 (design)
Q: How do you make the case for paying technical debt?
Expected: tie to cost, risk or lead time; prioritise hot spots; incremental plan; measurable result.

### MET-10 (concept)
Q: Which delivery metrics do you watch, and how can they be gamed?
Expected: deployment frequency, lead time for changes, change failure rate, recovery time; team-level trend, not individual targets.

### MET-11 (concept)
Q: What makes an incident review useful?
Expected: blameless; timeline and contributing factors; actions with owners; follow-up.

### MET-12 (concept)
Q: What is a bounded context, and how does it affect service boundaries?
Expected: one consistent model and language; context mapping; translation at boundaries; a service need not equal a context.
