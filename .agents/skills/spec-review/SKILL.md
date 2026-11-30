---
name: spec-review
description: "Review the code changes against the Spec (does the code match what the originating issue/spec asked for?)
---
- **Spec**: does the code faithfully implement the originating issue / spec?

### 1. Identify the spec source

Look for the originating spec, in this order:

1. Commit messages containg [JIRA REFERENCE] e.g. [EVOPUB-48], use the jira skill to interact with Jira
2. A path the user passed as an argument.
3. A spec file under `docs/`, `specs/`, or `.scratch/` matching the branch name or feature.
4. If nothing is found, ask the user where the spec is. If they say there isn't one, the **Spec** sub-agent will skip and report "no spec available".

**When running in this agent consider these, if using a sub agent ensure to include this in the prompt:

- The diff command and commit list.
- The path or fetched contents of the spec.
- The brief: "Report: (a) requirements the spec asked for that are missing or partial; (b) behaviour in the diff that wasn't asked for (scope creep); (c) requirements that look implemented but where the implementation looks wrong. Quote the spec line for each finding. Under 400 words."

If the spec is missing, skip the Spec sub-agent and note this in the final report.
