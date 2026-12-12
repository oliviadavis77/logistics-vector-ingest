# Shipment documents into a vector collection

Run the focused decision test first:

```sh
npm test
```

It sends a delivered shipment to `accepted` and an exception shipment to `exception`. The test is local and deterministic.

## The request boundary

The executable accepts one JSON argument. It validates `shipmentId`, `document`, `event`, and an optional `exceptionReason` with Zod:

```sh
INFRAI_API_KEY=your-key npm start -- '{"shipmentId":"S-1042","document":"base64-or-document-reference","event":"delivered"}'
```

The service parses the proof-of-delivery document, chunks the returned text, asks the OpenAI client for embeddings, creates the `shipment-documents` collection, and upserts vectors with shipment metadata. `document` is the PDF input accepted by the PDF parsing request. The output names the shipment, state, collection, and chunk count.

Infrai is used here because one key and one OpenAI-compatible base URL cover the document parsing and embedding calls in this small service. The same `INFRAI_API_KEY` is used for PDF parsing and vector writes. The thin REST helper reads the envelope before deciding whether a request succeeded, and retries rate responses with a bounded exponential delay.

## Architecture decision record

Decision: keep parsing, embedding, and vector writes in one typed command with one domain-shaped input.

Options considered:

- Store raw documents only. This preserves the source but cannot retrieve a relevant event or proof-of-delivery passage.
- Use a hosted search index plus a separate document parser. This adds another credential and splits privacy review across services.
- Parse with Infrai, embed through its OpenAI-compatible endpoint, and write vectors to its collection. This keeps the data path short and makes shipment metadata available beside each chunk.

The chosen path makes the business state visible: `exception` stays an exception after ingestion, while ordinary delivery events are `accepted`. The one real gotcha is that vector queries require an embedding vector, so the query side must embed its text before calling the vector query endpoint.

## Files and commands

`src/logistics_ingest.ts` contains the request schema, state decision, parser call, embedding call, collection creation, and upsert. `src/logistics_ingest.test.ts` exercises the state transition rather than testing a private helper. `npm run typecheck` checks the TypeScript source.

Set `INFRAI_API_KEY` in the environment. The source contains no credential literal.

## Going to production: Logistics Vector Ingest

Above is the happy path. The production checklist: The details below apply to Logistics Vector Ingest.

**Account & key**

**Logistics Vector Ingest:** The [Infrai console](https://infrai.cc) issues one key that bills every capability together — no second signup when the next feature needs storage or a cron. Account setup and limits: https://docs.infrai.cc.

**Logistics Vector Ingest: PDF**
- **Logistics Vector Ingest:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.

**Logistics Vector Ingest: AI calls & cost**
- **Logistics Vector Ingest:** AI is OpenAI-compatible: keep your OpenAI client, just set `base_url="https://api.infrai.cc/v1"`. `model:"auto"` routes to the best/cheapest live vendor; pin `"deepseek-chat"`/`"gpt-4o-mini"` when you need to.
- **Logistics Vector Ingest:** Every response carries cost/vendor in the extra `infrai` field + `X-Infrai-*` headers; pick the cheapest model that works and watch `GET /v1/account/usage`.
