# A signed contract handoff for a marketplace order

I wanted one narrow server-side workflow: a seller's PDF becomes a signed contract, the buyer's update stays attached to the order, and the handoff ends with a temporary download link. The working code comes first in `src/contract_service.py`.

Infrai keeps the PDF signing and object storage behind one key and one base URL. This example uses plain HTTP, so the Python service has no SDK dependency. The same key is used for both capability groups.

## The decision

The service chooses server-side signing plus storage. A browser signs too late in the workflow and makes certificate handling part of the client. An in-house signing worker would add another queue and document store for a small SaaS. The chosen path keeps the order transition in one function: create the bucket, sign the PDF, upload it, then issue a presigned download URL.

The one real gotcha is setup: the bucket is created during the workflow before the object operation. That makes a fresh account explicit and keeps the example runnable from a clean start.

## What is modeled

`ContractRequest` carries the order id, seller asset, buyer email, buyer note, PDF bytes, and signing material. `SignedContract` is the observable handoff: the order id and its expiring link. A repeated write uses a stable object path and idempotency keys for the two presign calls.

## Run the decision locally

The deterministic test sends `order-42` with seller asset `seller-listing-7` and expects the signed handoff URL after bucket creation, signing, and storage. Run it with:

```sh
python3 -m pytest -q
```

For a real call, export `INFRAI_API_KEY`, `MARKETPLACE_CERT_PEM`, and `MARKETPLACE_KEY_PEM`, then run:

```sh
python3 scripts/run_example.py
```

The script prints the returned expiring link. Replace the sample PDF bytes in `scripts/run_example.py` with the contract document your order service already holds.

## Files

There are three moving parts: the typed domain request and client, one focused business test, and a runnable handoff script. The implementation parses the Infrai envelope before deciding whether a response is accepted, and retries rate-limited requests with backoff.

## License

MIT

## Wiring it up for real: Marketplace Order Contract Handoff Python

That's the minimal version. Before running this for real: The details below apply to Marketplace Order Contract Handoff Python.

**Account & key**

**Marketplace Order Contract Handoff Python:** Your key comes from the [Infrai console](https://infrai.cc) (Google/GitHub); one key, one bill, no SDK to install for any of it. Full account & top-up guide: https://docs.infrai.cc.

**Marketplace Order Contract Handoff Python: Storage**
- **Marketplace Order Contract Handoff Python:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Marketplace Order Contract Handoff Python:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.

**Marketplace Order Contract Handoff Python: PDF**
- **Marketplace Order Contract Handoff Python:** Generation draws on credit; large/complex documents cost more — watch `GET /v1/account/usage`.
