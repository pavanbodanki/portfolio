**Blog date:** November 25, 2026

**Topics:** MCP

**Evidence type:** General-availability announcement published November 25, 2026. Production use and capabilities are vendor-reported.

**Source date:** General-availability announcement published November 25, 2026. Production use and capabilities are vendor-reported.

## The development

Financial reconciliation provides a concrete example of the difference between reading data and acting on it. An assistant investigating a discrepancy may eventually propose a matching or clearing operation. Duco’s MCP announcement puts that transition inside an existing operational platform with defined identities and rules.

Duco announced an MCP server for post-trade reconciliation: matching financial records and investigating discrepancies. According to Duco, compatible agents can investigate exceptions, add comments and labels, and perform matching or clearing actions.

The company says actions use existing user credentials and permissions, are recorded in audit logs, and operate alongside its deterministic matching engine and firm-defined rules. This is a production integration release. The announcement does not independently isolate efficiency gains attributable to the MCP server.

## Why it matters

The connection exposes capabilities of the underlying application. I would examine the model’s decision separately from the application’s deterministic checks and permission enforcement. Each layer can contribute useful evidence about whether a proposed operation should proceed.

## A practical example

**Hypothetical illustration, not a reported experiment.** Consider two hypothetical transaction records that differ by a small amount. The assistant might find an apparent explanation in a fee schedule, but the discrepancy could also reflect an incorrect record or a timing difference. I would want the proposed resolution to identify its supporting records and the rule being applied. I would test a case where the explanation looks plausible but does not satisfy the firm’s matching requirements. I would also examine a partial failure where a comment is saved but a later action does not complete.

## My view

I see this as a concrete example of where defined architecture matters. Connecting an agent to a system is useful, but the consequential question is which actions it may take and what evidence is required before those actions proceed.

I see value in using an established operational system to keep actions reviewable and accountable. I would still ask which ambiguities the agent can resolve and which should be escalated. A defined architecture becomes meaningful when it constrains the actual action, records the reason for it, and supports investigation afterward. Those properties would matter increasingly as the volume and reach of automated work grow.

## Questions I would discuss

### Would MCP itself make this workflow safe?

I would treat the connection as one component. I would require permissions and validation in the application, review for ambiguous cases, and a way to investigate or recover from mistakes. I would test those controls against incorrect tool choices and partial failures before expanding autonomy.

### Would an audit log justify allowing more autonomous actions?

I would treat the log as useful evidence after an action, while evaluating prevention and authorization separately. I would want to know whether the application can stop an inappropriate operation before it takes effect and whether the log records enough context to investigate mistakes.

### How would I decide where a person remains involved?

I would identify ambiguous cases and actions whose consequences are difficult to reverse. I would define the evidence required for automatic handling, test the boundaries of that definition, and examine the unresolved work passed to reviewers.

## Original sources

- [Duco MCP server original announcement](https://du.co/duco-mcp-server-brings-agentic-operations-for-post-trade-into-production/)

## Related image

![Official artwork for Duco’s MCP server announcement.](../images/2026-11-25_nov25_19.png)

Official artwork for Duco’s MCP server announcement.

**Credit:** Duco.

**Image source:** [https://du.co/duco-mcp-server-brings-agentic-operations-for-post-trade-into-production/](https://du.co/duco-mcp-server-brings-agentic-operations-for-post-trade-into-production/)

**Reuse status:** Reuse license not stated on the inspected source page. Copyright remains with the source owner; check permission before publication.

**Changes:** Original downloaded image bytes; no changes.
