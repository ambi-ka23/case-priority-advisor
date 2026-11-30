# Case Priority Advisor

Recommends a priority for a Salesforce Case with Agentforce. One Prompt Builder template holds the priority rules, and two entry points use it: an employee agent that a person can ask from the Case page, and a record-triggered Flow that fills in the priority automatically.

**Status:** working end to end. A permission set and a Testing Center suite are still to do.

## Architecture

```mermaid
flowchart LR
  subgraph A["Path 1: a person asks"]
    P[Case page] --> L[LWC<br/>casePriorityLauncher] --> G[Employee agent<br/>Recommend Priority action]
  end
  subgraph B["Path 2: automatic"]
    S[Case saved<br/>Priority = Not Sure] --> F[Record-triggered Flow<br/>async path] --> D{Valid answer?}
    D -- High / Medium / Low --> U[Update Priority]
  end
  G --> T[(Prompt template<br/>Case_Priority_Recommendation)]
  F --> T
  T -. answer .-> W[Agentforce panel]
```

| Piece | What it does |
|---|---|
| `casePriorityLauncher` (LWC) | Reads the Case, opens the Agentforce panel with `lightning/accApi` and sends the details to the agent. |
| `Case_Priority_Recommendation` (Flex prompt template) | The only place the rules live. Returns exactly one word: High, Medium or Low. |
| `Case_Priority_Recommender` (employee agent) | One subagent with one action that calls the template. |
| `Auto_Populate_Case_Priority` (record-triggered Flow) | Runs when a Case is updated to Priority = Not Sure, calls the template, and writes the answer if it is valid. |

## Design decisions

- **Rules in one template.** Changing what counts as High is an edit to the template, not a code deployment.
- **The agent is for conversation, the Flow is for automation.** The Flow calls the template directly, so the automatic path does not depend on a chat session.
- **The component cannot save the answer.** `lightning/accApi` can open the panel and send a message, but it does not return the agent's reply. The Flow does the write-back.
- **Validate before writing.** The Flow writes only High, Medium or Low. Any other output leaves the Case unchanged.
- **Never overwrite a person.** The Flow runs only when Priority is Not Sure, and only when a record is updated to meet that condition, which also prevents a loop.
- **Case text is data.** The template ignores instructions found inside a Case, does not raise priority on the word "urgent" alone, and answers Medium when there is not enough information.
- **Blank descriptions.** Both paths send "No description was provided." when the description is empty. Descriptions are cut to 2,000 characters.
- **Instructions, not retrieval.** The rule set is small and stable, so the template carries it directly. A Data Library would be the next step if the rules had to be edited without a deployment.

## Repository layout

```
force-app/main/default/
  lwc/casePriorityLauncher/
  genAiPromptTemplates/Case_Priority_Recommendation
  aiAuthoringBundles/ bots/ genAiPlannerBundles/   # the agent
  flows/Auto_Populate_Case_Priority
```

## Deploy

Requires the Salesforce CLI and an org with Agentforce and Prompt Builder enabled.

```bash
sf project deploy start --source-dir force-app/main/default --target-org <your-alias>
```

Then, in the org:

1. Make sure the Case **Priority** picklist has a **Not Sure** value.
2. Activate the agent and the prompt template, and check the Flow is active.
3. Add `casePriorityLauncher` to the Case record page and set its **Agentforce Bot Id** property to your agent's ID (query `BotDefinition`).
4. Give users access to the agent, the prompt template and the Case fields it reads.

The bot ID is a page property, so it is not stored in this repository.

## Limits

- The Agentforce Conversation Client needs API version 59 or later and desktop Lightning Experience.
- Prompt template permissions and credit use when the Flow runs as the automated process user still need to be confirmed in the org.
- The agent action still marks the description as required, although the template treats it as optional.
