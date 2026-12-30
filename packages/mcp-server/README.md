# deskline-ecount-erp-mcp

### MCP server for the Deskline Ecount ERP API

This package is the MCP server that lives in the
[ecount-erp-node](https://github.com/deskline-dev/ecount-erp-node)
repository, next to the Node.js SDK. It lets MCP clients, such as
Claude, ChatGPT, Cursor, and other AI tools, work on Ecount ERP through
Deskline, in real time.

You do not have to run this package. Deskline hosts the same tool
surface at:

```
https://deskline.dev/mcp
```

with a read-only variant at `https://deskline.dev/mcp/read-only`.
Run this package when you want the server on your own machine, with
your own Deskline API key: it speaks MCP locally and executes every
call through the Deskline API using the SDK in this repository.
Nothing is stored or cached by this server; a tool call is one
real-time Deskline call.

## Tools

One tool per operation, with the resource as a parameter, the same
shape as the SDK's resource layer. All 50 Ecount ERP
resources are covered: accounts, aged-creditors, aged-debtors, attachments, balance-sheet, bank-accounts, bank-feed-accounts, bank-feed-statements, bill-credit-notes, bill-payments, bills, categories, companies, company-info, credit-notes, customers, departments, employees, expense-categories, expense-reports, expenses, fiscal-periods, general-ledger-transactions, goods-receipts, invoice-items, invoices, journal-entries, journals, ledger-accounts, locations, payment-methods, payments, profit-and-loss, projects, purchase-orders, quotes, refunds, sales-orders, sales-receipts, subsidiaries, suppliers, tax-rates, time-entries, tracking-categories, trial-balance, vendors, items, connections, organisations, contacts.

| Tool | What it does |
| --- | --- |
| `ecount_erp_list_records` | List one page of records of a given resource |
| `ecount_erp_get_record` | Get one record by ID |
| `ecount_erp_create_record` | Create a record |
| `ecount_erp_update_record` | Update a record |
| `ecount_erp_void_record` | Void a record, where supported |
| `ecount_erp_delete_record` | Delete a record (needs a delete-scoped API key) |
| `ecount_erp_batch_records` | Apply one operation to many records in a single call |

In read-only mode the write tools (`ecount_erp_create_record`, `ecount_erp_update_record`, `ecount_erp_void_record`, `ecount_erp_delete_record`, `ecount_erp_batch_records`) are hidden and write calls are refused.

## Requirements

- Node.js 18 or later
- A Deskline API key (sign up at deskline.dev)
- A Ecount ERP connection in Deskline for the end user the tools work on

## Environment variables

| Variable | Required | Purpose |
| --- | --- | --- |
| `DESKLINE_API_KEY` | Yes | Your Deskline API key. The server refuses to start without it, and the key is never written anywhere by this package |
| `DESKLINE_CONSUMER_ID` | For tool calls | The end user (consumer) ID the tools work on |
| `DESKLINE_BASE_URL` | No | Deskline API base URL, default `https://deskline.dev` |
| `DESKLINE_MCP_READ_ONLY` | No | Set to `1` to run read-only |
| `DESKLINE_MCP_PORT` | No | Port for the HTTP entry point, default `3000` |

## Run over stdio (local AI tools)

From the repository root:

```sh
npm install
npm run build
cd packages/mcp-server
npm install
```

Start it with your key in the environment:

```sh
DESKLINE_API_KEY=<your Deskline API key> DESKLINE_CONSUMER_ID=<consumer ID> node src/stdio.js
```

Point your MCP client at it. Example client configuration:

```json
{
  "mcpServers": {
    "deskline-ecount-erp": {
      "command": "node",
      "args": ["/path/to/ecount-erp-node/packages/mcp-server/src/stdio.js"],
      "env": {
        "DESKLINE_API_KEY": "<your Deskline API key>",
        "DESKLINE_CONSUMER_ID": "<consumer ID>"
      }
    }
  }
}
```

Add `--read-only` to the args, or set `DESKLINE_MCP_READ_ONLY=1` in
the env, to block writes.

## Run over HTTP

```sh
DESKLINE_API_KEY=<your Deskline API key> DESKLINE_CONSUMER_ID=<consumer ID> node src/http.js
```

Then POST JSON-RPC messages to `http://localhost:3000/mcp`.
`GET /health` returns a small status object.

## Docker

The build context is the repository root, because this package
depends on the SDK above it:

```sh
docker build -f packages/mcp-server/Dockerfile -t deskline-ecount-erp-mcp .
docker run -e DESKLINE_API_KEY=<your Deskline API key> -e DESKLINE_CONSUMER_ID=<consumer ID> -p 3000:3000 deskline-ecount-erp-mcp
```

## Tests

```sh
npm test
```

The tests run offline against a fake transport: they start the
server core, answer initialize, list tools, call tools, and check
the no-key and read-only behavior. The stdio entry point is also
spawned both ways.

## License

Apache License 2.0. See [LICENSE](LICENSE). This license covers
this MCP server package and the SDK in this repository only. The
Deskline service itself is a hosted product and is not part of this
repository.
