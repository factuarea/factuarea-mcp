<p align="center">
  <a href="https://factuarea.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://docs.factuarea.com/logo/isotipo-factuarea-dark.svg">
      <img src="https://docs.factuarea.com/logo/isotipo-factuarea.svg" alt="Factuarea" width="88" height="88">
    </picture>
  </a>
</p>

<h1 align="center">Factuarea MCP</h1>

<p align="center">
  <strong>Your whole back office, one MCP server away.</strong><br>
  Invoicing with VeriFactu, purchases, catalog, tax filings, time tracking and automations<br>
  for Spanish businesses — as tools for Claude, ChatGPT, Cursor, VS Code and any MCP client.
</p>

<p align="center">
  <strong>English</strong> · <a href="README.es.md">Español</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@factuarea/mcp"><img src="https://img.shields.io/npm/v/@factuarea/mcp?color=465FFF&label=npm" alt="npm"></a>
  <a href="https://github.com/factuarea/factuarea-mcp/actions/workflows/ci.yml"><img src="https://github.com/factuarea/factuarea-mcp/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="https://registry.modelcontextprotocol.io/v0/servers?search=com.factuarea/mcp"><img src="https://img.shields.io/badge/MCP_Registry-com.factuarea%2Fmcp-465FFF" alt="MCP Registry"></a>
  <a href="https://docs.factuarea.com/mcp/tools"><img src="https://img.shields.io/badge/tools-890%2B-465FFF" alt="890+ tools"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-465FFF" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://cursor.com/en/install-mcp?name=factuarea&config=eyJ1cmwiOiJodHRwczovL21jcC5mYWN0dWFyZWEuY29tIn0="><img src="https://cursor.com/deeplink/mcp-install-dark.svg" alt="Add Factuarea to Cursor" height="32"></a>
  <a href="https://insiders.vscode.dev/redirect/mcp/install?name=factuarea&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.factuarea.com%22%7D"><img src="https://img.shields.io/badge/VS_Code-Install_Factuarea-0098FF?style=for-the-badge&logo=visualstudiocode&logoColor=white" alt="Install Factuarea in VS Code" height="32"></a>
</p>

---

<p align="center">
  <strong>890+</strong> tools · <strong>50</strong> domains · <strong>9</strong> fiscal guardrails · <strong>5</strong> guided workflows · <strong>live</strong> and <strong>sandbox</strong> environments
</p>

[Factuarea](https://factuarea.com) is an invoicing and management platform for businesses
and freelancers in Spain. This is its official
[Model Context Protocol](https://modelcontextprotocol.io) server — the same service the
Factuarea team runs in production, not a wrapper built on top of it. Whatever you can do in
the Factuarea dashboard or through its REST API, your agent can do in conversation: from
issuing a VeriFactu invoice to checking who clocked in this morning.

## Connect

The server lives at **`https://mcp.factuarea.com`**. Add it to your client and sign in with
your Factuarea account — no installation, no key to copy. On the consent screen you pick the
company, the environment (**live** or **test**) and exactly which permissions to grant.

| Client                       | Setup                                                                                                                                                                               |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Claude** (web and desktop) | _Settings → Connectors → Add custom connector_ and paste the URL                                                                                                                    |
| **Claude Code**              | `claude mcp add --transport http factuarea https://mcp.factuarea.com`, then `/mcp` → _Authenticate_ — or install the [official plugin](https://github.com/factuarea/claude-plugins) |
| **ChatGPT**                  | Add a custom connector (developer mode) with the URL and OAuth                                                                                                                      |
| **Cursor**                   | The _Add to Cursor_ button, or `{ "mcpServers": { "factuarea": { "url": "https://mcp.factuarea.com" } } }` in `~/.cursor/mcp.json`                                                  |
| **VS Code**                  | The _Install_ button, or `{ "servers": { "factuarea": { "type": "http", "url": "https://mcp.factuarea.com" } } }` in `.vscode/mcp.json`                                             |
| **Any other client**         | Streamable HTTP with OAuth 2.1 (dynamic client registration and PKCE)                                                                                                               |

MCP access is **included in every Factuarea plan**, also during the trial.

<details>
<summary><strong>No browser available?</strong> Use an API key (scheduled jobs, CI, servers)</summary>

<br>

Create a key under [Settings → Developers → API keys](https://app.factuarea.com/settings/developers/api-keys),
choosing its scopes, and send it as a bearer token:

```bash
claude mcp add --transport http factuarea https://mcp.factuarea.com \
  --header "Authorization: Bearer fact_test_xxxxxxxxxxxxxxxxxxxxxxxx"
```

`fact_test_…` keys operate on the sandbox; `fact_live_…` keys on the real company.

</details>

<details>
<summary><strong>Client that only runs local servers?</strong> Use the npm package</summary>

<br>

`@factuarea/mcp` is a small stdio server that forwards every request to
`https://mcp.factuarea.com` with your API key. It is the setup for the Claude Desktop
configuration file, agent frameworks and any client without remote-server support.
Node 20 or later.

```json
{
  "mcpServers": {
    "factuarea": {
      "command": "npx",
      "args": ["-y", "@factuarea/mcp"],
      "env": { "FACTUAREA_API_KEY": "fact_test_xxxxxxxxxxxxxxxxxxxxxxxx" }
    }
  }
}
```

| Variable                       | Meaning                                                                                                |
| ------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `FACTUAREA_API_KEY`            | Your API key. Without it the server still starts, and each call replies with how to create one.        |
| `FACTUAREA_MCP_URL`            | Server endpoint. Default `https://mcp.factuarea.com`; only `https://` is accepted outside `localhost`. |
| `FACTUAREA_REQUEST_TIMEOUT_MS` | Time limit per call. Default `120000`.                                                                 |

The package contains no business logic of its own: tools, rules and permissions are always
the server's, so the local and the remote connection behave the same. Versions are published
from CI with [npm provenance](https://docs.npmjs.com/generating-provenance-statements).

</details>

## Two endpoints

Factuarea serves the same API at two MCP addresses. They share credentials, permissions, the company header and every safeguard described below; only the catalog that `tools/list` returns differs.

| Endpoint                             | Catalog                                                            | Use it when                                                                                                                                                                         |
| ------------------------------------ | ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **`https://mcp.factuarea.com`**      | The full catalog: 890+ tools in 50 domains                         | Your client handles a large tool list. It is the endpoint in the [Connect](#connect) table and in the registry manifest, and it does not change.                                    |
| **`https://mcp.factuarea.com/core`** | 102 hand-picked tools for daily work, plus [Code Mode](#code-mode) | Your client works better with a short tool list, or you add Factuarea through a connectors directory that limits the size of `tools/list`, such as the Claude connectors directory. |

Connect `/core` the way you connect the full server: add the URL as a remote MCP server and sign in with OAuth 2.1, or send an API key. A token obtained for one address works on the other. A tool outside the 102 is not in `tools/list`, and a direct call to it answers as an unknown tool; everything else your credential sees is reachable through [Code Mode](#code-mode). The one exception is the tools that charge the account's payment method immediately, such as `create_company`: they stay on the full server and are called directly.

The list of tools by domain and the connection details: **[docs.factuarea.com/mcp/curated-server](https://docs.factuarea.com/mcp/curated-server)**.

## Code Mode

Code Mode lets an agent find any tool in the catalog and run a small JavaScript script that chains several of them, without loading hundreds of tool schemas into its context. It is available **only on `https://mcp.factuarea.com/core`**: the full server does not publish it. Use the direct tools for what they cover; Code Mode is for what they do not cover and for batches that would take many calls.

It is five tools of fixed size:

| Tool                     | What it does                                                                        | What a script can call                                                |
| ------------------------ | ----------------------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `search_tools`           | Searches the catalog your credential sees; up to 20 results with compact signatures | Not applicable                                                        |
| `describe_tool`          | Returns the full input schema and the description of one tool                       | Not applicable                                                        |
| `run_read_script`        | Runs a script                                                                       | Read-only tools                                                       |
| `run_write_script`       | Runs a script                                                                       | Reads and writes, except tools that cannot be undone                  |
| `run_destructive_script` | Runs a script                                                                       | Everything your credential sees, except tools that charge immediately |

Tools that cannot be undone, such as issuing an invoice or deleting a record, are admitted **only by `run_destructive_script`**. `run_write_script` and `run_destructive_script` publish `destructiveHint: true`, so a client can ask the person to confirm before a script that writes runs. All five tools need the `account:read` scope, which an OAuth connection gets from `profile.read`; a connection without it keeps the rest of `/core` but does not see Code Mode.

**Recommended flow**

1. Try a direct tool first.
2. Find the tool with `search_tools`, then read its full schema and effect with `describe_tool`.
3. Look for a recipe. The resource `factuarea://code-mode/recipes` publishes eight tested templates for frequent tasks: overdue invoices with their contacts, monthly sales by customer, the Modelo 303 forecast, a bulk price increase, duplicate contacts by tax ID, low stock, unpaid expenses due this week and open tasks by project.
4. Read before you write: run the reading part with `run_read_script`, or rehearse the whole script with a dry run.
5. Run it for real with `run_write_script` or `run_destructive_script`, passing an `idempotency_key`.

**Dry run.** `run_write_script` and `run_destructive_script` accept `dry_run: true`. Reads run with real data; every other call is not run and is listed in a `planned` array in the result. A dry run cannot carry an `idempotency_key`.

**Same controls as a direct call.**

- Each call a script makes goes through the same controls as the same call made directly: scope, plan, module, fiscal guardrail, access level, rate limit and audit. The company is always the one of the credential.
- Arguments are checked against the tool's published schema before the call, and an unknown top-level field is rejected, so a misspelled argument is never ignored in silence.
- A script always receives a `ToolError` when a call fails. Its `code` is the stable code of the error, with `message`, `rule_id` when a guardrail rejected the call and `field` when an argument is to blame, so the script can decide what to do.
- `idempotency_key` on `run_write_script` and `run_destructive_script` makes a retry return the stored result instead of running the script again, so it cannot duplicate documents.
- The script runs in an isolated sandbox with no network, no files and no credentials. Its size, memory, CPU time, total time and number of tool calls are limited.

Tools, arguments, errors, recipes and limits: **[docs.factuarea.com/mcp/code-mode](https://docs.factuarea.com/mcp/code-mode)**.

## Ask it things like

> _"Invoice Talleres Ruiz for yesterday's delivery note and email it to them."_
>
> _"Which invoices from this quarter are still unpaid? Send each customer a reminder."_
>
> _"Turn quote 2026-014 into an invoice, but move the due date to the 30th."_
>
> _"Register this supplier invoice and mark it as paid by bank transfer."_
>
> _"Raise every price in the wholesale price list by 5 %."_
>
> _"Prepare the Modelo 303 workbook for the third quarter."_
>
> _"Why didn't WooCommerce order #1042 produce an invoice?"_
>
> _"Who on the team hasn't clocked in today?"_
>
> _"Create a task in project DEV for tomorrow and assign it to Ana."_
>
> _"Link this task to stock transfer TR-0042 and list the other tasks linked to it."_
>
> _"Use the new template with our logo on every quote we send to Talleres Ruiz."_
>
> _"Confirm the open sales order from Talleres Ruiz and split it into one delivery note per warehouse."_
>
> _"Receive the goods that arrived today for our latest purchase order and check them against the supplier's invoice."_
>
> _"Approve the return Talleres Ruiz asked for and show me the refund before I confirm it."_
>
> _"Show this month's stock movements for the Madrid warehouse."_
>
> _"Draft a DeCA for the stock transfer to the Valencia warehouse, without issuing it."_

## What it covers

|                                   |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| --------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 🧾 **Sales**                      | Invoices from draft to paid — sending, scheduling, reminders, payments, voiding and rectificativas — plus quotes, pro-formas, signed delivery notes and recurring invoices                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| 🎨 **Document design**            | A library of PDF templates and brand identities, versioned by revision, with your own logos and defaults for the company, each document type, series or contact; the template of each invoice, quote, pro-forma, delivery note, sales order and purchase order and its audited visual revisions; the six warehouse sheets take their brand from it; previews, retained PDFs you can prepare, render and verify, and public links that share the exact version you published ([guide](https://docs.factuarea.com/guides/document-templates))                                                                                                                                                   |
| 📥 **Purchases**                  | Supplier invoices with attachments, payments, overdue and pending lists; the expense category catalog and the fixed-asset register with its amortization plan                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| 🚚 **Transport**                  | DeCA, the electronic control document for road freight: drafts (also from delivery notes, from a shipment, or from a `stock_transfer` between warehouses — [guide](https://docs.factuarea.com/guides/transport-documents)), issuing, changes during the service, closing and cancelling, its PDF and the copy emailed to the carrier — not a delivery note, an invoice or a VeriFactu record                                                                                                                                                                                                                                                                                                  |
| 📦 **Catalog**                    | Contacts that are customers, suppliers or both; products with variants, presentations and stock; packs and time-limited discounts; supplier offers; price lists; numbering series; taxes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 🏬 **Warehouses & stock**         | Warehouses and locations; stock availability — physical, committed and available —, reservations and transfers between warehouses (dispatch, receipt and cancellation of a `stock_transfer`); the company stock ledger (`search_stock_movements`); import of warehouses and opening stock with a preview, the same rules as the final run and a report of rejected rows ([guide](https://docs.factuarea.com/guides/inventory-and-warehouses), [import](https://docs.factuarea.com/guides/erp-imports))                                                                                                                                                                                        |
| 🛒 **Orders, shipping & returns** | Sales orders, from a quote or a pro-forma to delivery notes (one per warehouse) and an invoice, in whole or in parts; purchase orders with goods receipts that post stock, reorder suggestions and matching against the supplier invoice; picking lists, packages, carriers and shipping labels on delivery notes; customer returns with a preview of their refund; import of sales and purchase orders ([sales orders](https://docs.factuarea.com/guides/sales-orders), [purchasing](https://docs.factuarea.com/guides/purchasing-and-receiving), [shipping and returns](https://docs.factuarea.com/guides/fulfilment-and-returns), [import](https://docs.factuarea.com/guides/erp-imports)) |
| 🏛️ **Compliance**                 | VeriFactu records, events and certificates; FacturaE e-invoices to public administrations through FACe; Modelo 303, 347 and 130 and the VAT registers                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ⏱️ **Team**                       | Employees, work schedules, the working-time register required by RD-ley 8/2019, absences, presence and holidays                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ✅ **Tasks & projects**           | Projects with board columns and custom fields; tasks with assignees, labels, comments, attachments and subtasks; timers and time entries you can bill on an invoice; the agenda and notifications; a task can be linked to any of fourteen kinds of record — invoices, quotes, pro-formas, delivery notes, supplier invoices, recurring invoices, contacts, products, employees, sales orders, purchase orders, return orders, goods receipts and stock transfers ([guide](https://docs.factuarea.com/guides/tasks))                                                                                                                                                                          |
| ⚙️ **Automation**                 | Webhooks and events, a rule engine with dry runs, WooCommerce and Shopify stores, publishable keys for a web storefront of your own ([guide](https://docs.factuarea.com/guides/storefront)), Stripe auto-invoicing                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| 🏢 **Advisors**                   | Managed companies for gestorías, API keys, email and request logs                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |

The ERP families — warehouses and stock, orders, shipping and returns, and storefront keys — belong to the Avanzado and Enterprise plans; online stores (Shopify and WooCommerce) start at Profesional. A credential lists only the tools that its scopes, the company's plan and its active modules allow.

Every tool, its domain and the permission it needs: **[docs.factuarea.com/mcp/tools](https://docs.factuarea.com/mcp/tools)**.

Alongside the tools, the server publishes **9 fiscal guides** as resources
(`factuarea://guardrails/…`: issuing, voiding versus rectifying, invoice types, lines and
amounts, VAT regime keys, series, buyer identification, VeriFactu prerequisites, multiple
companies) and **5 guided workflows** as prompts: issuing an invoice, fixing a failed one,
registering a customer by tax ID, connecting an online store and tracing an order that was
never invoiced.

## Designed for an agent that handles real money

**It will not break the fiscal record.** Some mistakes cannot be undone once an invoice
exists for the tax agency: deleting an issued invoice instead of voiding it, editing one that
is no longer a draft, annulling a rectificativa. The server refuses those calls before
anything runs, and the refusal (`mcp_guardrail_violation`) names the broken rule
(`rule_id`) and the guide that explains the right path (`guardrail_uri`), so the agent can
correct course on its own.

**A retry never creates a second invoice.** Operations that cannot be undone accept an
`idempotency_key`. If the agent repeats the call after a timeout, it gets the original
result back, marked as a replay, instead of a duplicate document.

**It only sees what you allowed.** Each credential lists only the tools its scopes permit,
and every call is checked again. Third-party apps connected through OAuth get a curated
catalog; the most sensitive operations — VeriFactu writes, GDPR erasure, payments, API keys
and managed companies — need the owner's own API key. No credential reaches data of a
company it was not granted.

**Practise on a copy first.** A test credential works on a sandbox twin of your company that
inherits its plan: nothing is sent to the AEAT, no email reaches your customers, no webhook
leaves, and FACe submissions are simulated.

## Security and privacy

OAuth 2.1 with PKCE and rotating refresh tokens; API keys shown once, stored hashed, with
optional expiry and IP allowlist; connected apps can be revoked from the dashboard.
Privacy policy: [factuarea.com/privacidad](https://factuarea.com/privacidad).
Vulnerabilities: please follow [SECURITY.md](SECURITY.md).

## More from Factuarea for developers

- **[Documentation](https://docs.factuarea.com)** — REST API reference, guides, error codes and [`llms.txt`](https://docs.factuarea.com/llms.txt)
- **SDKs** — [TypeScript](https://github.com/factuarea/factuarea-node) and [PHP](https://github.com/factuarea/factuarea-php)
- **[CLI](https://github.com/factuarea/factuarea-cli)** — the API from your terminal
- **[Claude Code plugins](https://github.com/factuarea/claude-plugins)** — this server plus skills for building an integration
- **Integrations** — [n8n](https://github.com/factuarea/factuarea-n8n-nodes) and [WooCommerce](https://github.com/factuarea/factuarea-woocommerce)

## Questions

<details>
<summary>Do I need to know how to program?</summary>

No. Connect the server in Claude or ChatGPT and ask in plain language. The API key and npm
package are only for automated setups.

</details>

<details>
<summary>Are invoices created this way valid for VeriFactu?</summary>

They are the same invoices you would create in the dashboard. If VeriFactu is enabled for
your company, Factuarea registers them with the AEAT exactly as it does for any other invoice.

</details>

<details>
<summary>Can I try it without touching my real data?</summary>

Yes: choose _test_ on the consent screen or use a `fact_test_` key. The agent then works on
an isolated sandbox company.

</details>

<details>
<summary>Can the agent see other companies I have access to?</summary>

Only the one you chose when connecting. To work with another company, connect again and
select it.

</details>

<details>
<summary>I found a bug or I'm missing a tool.</summary>

[Open an issue](https://github.com/factuarea/factuarea-mcp/issues/new/choose) — it is the
right place even when the problem is in the hosted server. For account questions, contact
[support](https://docs.factuarea.com/support).

</details>

## Contributing

This repository holds the npm package and the registry manifests; the server itself runs on
Factuarea's platform. Read [CONTRIBUTING.md](CONTRIBUTING.md) to set up the project
(and [AGENTS.md](AGENTS.md) if you work with a coding agent), and the
[Code of Conduct](CODE_OF_CONDUCT.md) before taking part. Changes are listed in the
[CHANGELOG](CHANGELOG.md).

## License

The code in this repository is [MIT](LICENSE). Using the hosted server and Factuarea is
subject to Factuarea's terms of service.
