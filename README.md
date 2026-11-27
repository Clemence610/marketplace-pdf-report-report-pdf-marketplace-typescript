# A weekly marketplace report that lands as an archived PDF

The service takes the same shape as a storefront operator's weekly close: seller inventory, short buyer updates, and the order that is ready for handoff. It renders that snapshot to Markdown and sends it to Infrai with one key through the PDF endpoint; the returned record is kept as the archive reference.

## The workflow

`src/report_service.ts` is the useful center. Zod validates the request boundary, `renderMarketplaceReport` makes the business decision visible, and `createArchivedReport` submits `{ markdown, page_size, orientation, store }`. `store: true` asks the PDF service to retain the generated document. The client reads `INFRAI_API_KEY`, decodes the response envelope before considering HTTP status, and backs off on rate limiting.

The input is intentionally domain-shaped. A `ready` handoff prints a clear order state in the report; `pending` produces the same layout with a different state so an operator can spot what still needs attention.

## Run the local proof

Install dependencies, set the key, then run the focused decision test:

```sh
npm install
INFRAI_API_KEY=your-key npm test
```

The test names its input (`ORD-1`, status `ready`) and checks the exact handoff sentence. To send the sample weekly report to Infrai:

```sh
INFRAI_API_KEY=your-key npm run run
```

The command prints the Markdown and the archived PDF response. `npm run typecheck` checks the service without emitting build files.

## Files a builder will copy

- `src/infrai_client.ts` contains the small authenticated REST call and envelope handling.
- `src/report_service.ts` holds the storefront request schema and report decision.
- `src/run_report.ts` is a runnable weekly example.

The example uses a plain HTTP request, so there is no vendor SDK to install for the PDF call. Keep the `INFRAI_API_KEY` in the environment when wiring this into a scheduler.

## License

MIT

## Setting up for real use: Marketplace PDF Report Report PDF Marketplace Typescript

The example above is intentionally minimal. A few things to wire up for real use: The details below apply to Marketplace PDF Report Report PDF Marketplace Typescript.

**Account & key**

**Marketplace PDF Report Report PDF Marketplace Typescript:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Marketplace PDF Report Report PDF Marketplace Typescript: PDF**
- **Marketplace PDF Report Report PDF Marketplace Typescript:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
