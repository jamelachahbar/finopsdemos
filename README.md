# Azure Cost Management MCP quickstart

Use GitHub Copilot Chat in VS Code to ask Azure Resource Manager (ARM) MCP about subscription spend, cost drivers, forecasts, and budgets. This workspace already configures the remote Microsoft server; no local server or Azure CLI is required.

## Get started in VS Code

```mermaid
flowchart LR
    A["1. Check Azure access"] --> B["2. Open workspace"]
    B --> C["3. Start MCP and sign in"]
    C --> D["4. Enable tools and query spend"]
```

1. **Check access.** You need VS Code with GitHub Copilot Chat, permission to use MCP servers, and an Azure account with access to the target subscription. For read-only cost queries, ask for **Cost Management Reader** on that subscription. Some billing agreements also require [billing settings that allow users to view charges](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/assign-access-acm-data).
2. **Open this folder in VS Code.** Use the existing [workspace MCP config](./.vscode/mcp.json). In another workspace, create `.vscode/mcp.json` with the configuration below, or merge its server entry into your existing `servers` object.
3. **Start and sign in.** In the Command Palette, run **MCP: List Servers**, select `azure-resource-manager-mcp`, and start it. Complete the Microsoft Entra sign-in with an account in the tenant that can access your subscription. If you change the configuration, restart the server.
4. **Enable and test.** In Copilot Chat, open **Configure Tools**, enable the ARM MCP server, and check that `query_costs` is available. Replace `<subscription-id>` below with your own Azure subscription ID and send the prompt.

### Workspace configuration

```json
{
  "servers": {
    "azure-resource-manager-mcp": {
      "type": "http",
      "url": "https://mcp.management.azure.com",
      "headers": {
        "x-mcp-toolset": "CostManagement"
      }
    }
  }
}
```

### First prompt

```text
Use ARM Cost Management MCP to show month-to-date actual spend for
/subscriptions/<subscription-id>. Give me the total and the top five services.
Include the reporting dates and currency, and flag today's data if partial.
Do not make any changes.
```

### Example dashboard

![Executive Azure cost dashboard showing $1,200 in sample month-to-date spend, a daily cost trend, and a service breakdown led by Container Apps at 40%.](./docs/images/cost-dashboard-preview.png)

The [cost dashboard](./cost-dashboard.html) and [executive report](./azure-cost-executive-report.html) use fictional data, including the figures in this screenshot. To try them, open the HTML files in your browser from a local copy of the repo. They work offline and do not connect to Azure. Both follow your browser's light or dark preference on load and include a **Switch theme** button.

## Try next

| Goal | Prompt |
|---|---|
| Check budget | Compare this month's actual spend and month-end forecast against the configured monthly budget. Show remaining headroom. |
| Explain a spike | Compare daily spend over the last 14 days. Exclude the current day from the baseline and identify the services and resources behind the biggest increase. |
| Find savings | Show Compute Savings Plan recommendations estimated to save at least $20/month. Compare the term, hourly commitment, and estimated savings. Do not purchase anything. |

Use the same subscription scope in follow-up prompts. Treat partial usage as incomplete and forecasts or savings estimates as projections, not billed amounts. Review the target scope and tool before approving anything that writes to Azure, such as creating a budget.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Cost tools are missing | Verify the `x-mcp-toolset` header is `CostManagement`, restart the server, and reopen **Configure Tools**. Retail-price tools belong to the separate `Pricing` toolset. |
| Authentication required or wrong-tenant error | Sign in again through the **MCP server** using the correct Microsoft Entra tenant. Signing in to Azure CLI alone does not update the MCP session. |
| Access denied | Verify **Cost Management Reader** at the queried scope and check whether the billing agreement allows charge visibility. |
| Requested history is outside the tool's lookback window | Use [Cost Management exports](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-improved-exports) for longer historical reports. Do not interpret unavailable months as zero spend. |

## Official resources

- **Microsoft Learn:** [Get started with the ARM MCP server in Visual Studio Code](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-resource-manager-mcp-quickstart)
- **Microsoft Learn:** [ARM MCP server tools](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-resource-manager-mcp-tools) and [ARM MCP troubleshooting](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-resource-manager-mcp-troubleshoot)
- **Microsoft Tech Community (Demi Ajayi):** [Introducing Cost Management and Pricing Toolsets in Azure Resource Manager MCP Server](https://techcommunity.microsoft.com/blog/FinOpsBlog/introducing-cost-management-and-pricing-toolsets-in-azure-resource-manager-mcp-s/4530710)
