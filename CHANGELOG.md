# Changelog

## 0.1.5

### Patch Changes

- [#19](https://github.com/factuarea/factuarea-mcp/pull/19) [`d4b29c0`](https://github.com/factuarea/factuarea-mcp/commit/d4b29c02a6425ccf79bf95b1f84ff5ec09c9506e) Thanks [@Chelu97](https://github.com/Chelu97)! - Describe the compact /core endpoint and its Code Mode in the READMEs.

## 0.1.4

### Patch Changes

- [#17](https://github.com/factuarea/factuarea-mcp/pull/17) [`f828e82`](https://github.com/factuarea/factuarea-mcp/commit/f828e82f75974664690c8775e011b76cd6e6ef56) Thanks [@Chelu97](https://github.com/Chelu97)! - Update the README in English and Spanish for the ERP tools: the tool and domain counts (890+ tools in 50 domains), "Warehouses & stock" and "Orders, shipping & returns" rows covering warehouses, the stock ledger (`search_stock_movements`), stock transfers, sales and purchase orders, goods receipts, picking and shipping, returns and the import of warehouses, opening stock and orders, with links to their guides, task links to fourteen kinds of record, the DeCA draft proposed from a shipment or a stock transfer, orders and warehouse sheets in the PDF template library, packs, discounts, expense categories and fixed assets, the plans that include the ERP, and example requests for each.

## 0.1.3

### Patch Changes

- [#15](https://github.com/factuarea/factuarea-mcp/pull/15) [`f41622f`](https://github.com/factuarea/factuarea-mcp/commit/f41622ff036dfdbd521d8cc1c68e734e50034b0e) Thanks [@Chelu97](https://github.com/Chelu97)! - Update the README in English and Spanish for the new PDF template and document design tools: the tool and domain counts, a "Document design" row in "What it covers" and an example request.

## 0.1.2

### Patch Changes

- [#10](https://github.com/factuarea/factuarea-mcp/pull/10) [`495cc98`](https://github.com/factuarea/factuarea-mcp/commit/495cc984089e3f4d5ab0cffbc3d403f446f149e1) Thanks [@Chelu97](https://github.com/Chelu97)! - Update the README in English and Spanish for the new transport control document (DeCA) tools: the domain count and a "Transport" row in "What it covers".

## 0.1.1

### Patch Changes

- [#3](https://github.com/factuarea/factuarea-mcp/pull/3) [`a390bda`](https://github.com/factuarea/factuarea-mcp/commit/a390bdaaeefb0aebe48afb0185e34d4b990bb6f7) Thanks [@Chelu97](https://github.com/Chelu97)! - Update the README in English and Spanish for the new tasks and projects tools: the tool and domain counts, a "Tasks & projects" row in "What it covers" and an example request.

## 0.1.0

First release.

- `@factuarea/mcp`: a local stdio server that relays every request to the hosted Factuarea
  MCP server (`https://mcp.factuarea.com`) with an API key, for clients that only launch
  local processes. Forwards cancellation and progress, keeps the server's errors exactly as
  sent, starts without a key and explains how to get one, refuses to send a key over plain
  HTTP, and reconnects after a network failure.
- MCP Registry manifest `com.factuarea/mcp`, listing the hosted endpoint and the npm package.
