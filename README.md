# Case Priority Advisor

Recommends a priority for a Salesforce case using Agentforce.

- A Lightning web component on the Case record page opens the Agentforce panel and sends it the case details.
- A Flex prompt template in Prompt Builder holds the priority rules.

Status: work in progress.

## Deploy

    sf project deploy start --source-dir force-app/main/default --target-org <your-alias>

After deploying, add the component to the Case record page in App Builder and set the Agentforce Bot Id in the component properties.
