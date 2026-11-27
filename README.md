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
subscription <subscription-id>. Give me the total and the top five services.
Include the reporting dates and currency, and flag today's data if partial.
Do not make any changes.
```

### Example dashboard

![Executive Azure cost dashboard showing $1,200 in sample month-to-date spend, a daily cost trend, and a service breakdown led by Container Apps at 40%.](./docs/images/cost-dashboard-preview.png)

The [cost dashboard](./cost-dashboard.html) and [executive report](./azure-cost-executive-report.html) use fictional data, including the figures in this screenshot. To try them, open the HTML files in your browser from a local copy of the repo. They work offline and do not connect to Azure. Both follow your browser's light or dark preference on load and include a **Switch theme** button.

### Generate your own dashboards

Paste a prompt into Copilot Chat after enabling the MCP tools. Use a subscription ID or resource group name; no full Azure scope path is needed. For a resource group, include the subscription ID if it is not already known. Repository skills handle cost-query checks and HTML styling. Keep real spend reports outside this public repo; do not commit or push them.

If the subscription is already known in the conversation, omit the scope.

**Actual month-to-date dashboard**

```text
Create a cost dashboard for this month's actual spend for
subscription <subscription-id>.
```

**Executive report with month-end forecast**

```text
Create an executive cost dashboard for this month for
subscription <subscription-id>, including month-end forecast.
```

**Resource group dashboard**

```text
Create a cost dashboard for this month's spend for resource group
<resource-group-name> in subscription <subscription-id>.
```

**Shareable fictional demo**

```text
Create a new cost dashboard like cost-dashboard.html using fictional
data only, clearly labeled for public sharing.
```

## Try next

Short prompts adapted from the [ARM MCP Cost Management and Pricing guide](https://github.com/Azure/Azure-Resource-Manager-MCP/blob/main/docs/CostManagementAndPricingTools.md) and [Microsoft's Cost Management launch blog](https://techcommunity.microsoft.com/blog/FinOpsBlog/introducing-cost-management-and-pricing-toolsets-in-azure-resource-manager-mcp-s/4530710). Use your selected subscription unless a different scope is noted.

### Understand spend

| Goal | Prompt | ARM MCP tools |
|---|---|---|
| Service breakdown | Break down this month's spend by service. | `query_costs` |
| Biggest increase | Which resource's spend increased most compared with last month? | `query_costs` |
| Month-end forecast | Forecast my total spend by the end of this month. | `forecast_costs` |
| Explain a spike | Find the biggest daily increase over the last two weeks and its main cost driver. Exclude today from the baseline. | `query_costs` |
| Available breakdowns | Which cost dimensions can I group or filter by? | `list_dimensions` |

### Budgets and savings

| Goal | Prompt | ARM MCP tools |
|---|---|---|
| Budget headroom | Which budgets are closest to their limits this month? | `list_budgets` |
| Budget details | Show the thresholds and notification rules for budget `<budget-name>`. | `get_budget` |
| Cost alerts | Show recent budget alerts and cost anomaly notifications. | `list_alerts` |
| Savings opportunities | Find Savings Plan recommendations with estimated savings above $200 per month. | `get_benefit_recommendations` |
| Commitment utilization | Show reservation and Savings Plan utilization for my billing scope. | `list_benefit_utilization` |
| Reservation activity | List reservation purchases, refunds, and exchanges for my billing scope this month. | `list_reservation_transactions` |

Commitment utilization and reservation transactions require a billing scope, not just a subscription ID. Supply it when asked. Recommendations are not purchases.

### AKS costs

| Goal | Prompt | ARM MCP tools |
|---|---|---|
| Compare clusters | Rank my AKS clusters by spend this month. | `query_aks_costs` |
| Namespace breakdown | Which AKS namespaces cost the most this month? | `query_aks_costs` |
| Idle capacity | Break down AKS spend into idle, service, system, and unallocated costs. | `query_aks_costs` |

AKS cost queries require subscription scope; resource-group scope is not supported.

### Pricing before deployment

| Goal | Prompt | ARM MCP tools |
|---|---|---|
| VM estimate | Estimate the monthly retail cost of a Linux Standard_D4s_v5 VM in East US running 730 hours. | `get_retail_prices` |
| Negotiated rates | Retrieve my billing price sheet and show when it is ready. | `start_pricesheet_download`, `get_pricesheet_status` |

Public retail estimates are not negotiated rates or actual charges. Price sheets require billing access; keep their data and download links private. See the [Microsoft Learn tool reference](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-resource-manager-mcp-tools) for pricing distinctions and current tool availability.

### Draft a budget

```text
Draft a $5,000 monthly budget for subscription <subscription-id> with
an 80% email alert to <email-address>. Show the settings for approval
before creating it.
```

Creating a budget uses `create_budget` and writes to Azure; reviewing a draft does not. Confirm scope, currency, recipients, and permissions before approving creation.

Use the same scope in follow-up prompts. Treat partial usage as incomplete and forecasts or savings estimates as projections, not billed amounts. Tool availability and supported inputs can change during preview; inspect **Configure Tools** if an example is unavailable.

## Troubleshooting

| Symptom | What to check |
|---|---|
| Cost tools are missing | Verify the `x-mcp-toolset` header is `CostManagement`, restart the server, and reopen **Configure Tools**. The current ARM MCP guide lists retail-price and price-sheet tools as enabled by default. |
| Authentication required or wrong-tenant error | Sign in again through the **MCP server** using the correct Microsoft Entra tenant. Signing in to Azure CLI alone does not update the MCP session. |
| Access denied | Verify **Cost Management Reader** at the queried scope and check whether the billing agreement allows charge visibility. |
| Requested history is outside the tool's lookback window | Use [Cost Management exports](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-improved-exports) for longer historical reports. Do not interpret unavailable months as zero spend. |

## Official resources

- **Microsoft Learn:** [Get started with the ARM MCP server in Visual Studio Code](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-resource-manager-mcp-quickstart)
- **Microsoft Learn:** [ARM MCP server tools](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-resource-manager-mcp-tools) and [ARM MCP troubleshooting](https://learn.microsoft.com/en-us/azure/azure-resource-manager/management/azure-resource-manager-mcp-troubleshoot)
- **Azure ARM MCP repository:** [Cost Management and Pricing tools guide](https://github.com/Azure/Azure-Resource-Manager-MCP/blob/main/docs/CostManagementAndPricingTools.md)
- **Microsoft Tech Community (Demi Ajayi):** [Introducing Cost Management and Pricing Toolsets in Azure Resource Manager MCP Server](https://techcommunity.microsoft.com/blog/FinOpsBlog/introducing-cost-management-and-pricing-toolsets-in-azure-resource-manager-mcp-s/4530710)
