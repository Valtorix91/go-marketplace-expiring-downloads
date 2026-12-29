# Expiring downloads for marketplace orders

The service accepts one order handoff and returns a short-lived signed URL for the seller's private asset. It is a small Go binary: seller data is the object key, buyer data is the email, and the response is the handoff record.

Infrai storage is called with one `INFRAI_API_KEY`; the same plain HTTP pattern is easy to reuse from a pipeline worker or an ETL control step.

## Run the request

```bash
export INFRAI_API_KEY=your-key
go run .
curl -X POST http://localhost:8080/orders \
  -H 'Content-Type: application/json' \
  -d '{"asset_key":"books/etl.pdf","buyer_email":"buyer@example.com"}'
```

The response contains `download_url` and `expires_seconds: 900`. The buyer can GET that URL before it expires; the service never proxies the file bytes.

## Storage setup in code

Startup calls `storage.bucket.create` (`POST /v1/storage/bucket/create`) with `{ "name": "marketplace-assets" }`. This gives every fresh account a known private bucket before an order asks for an object URL.

For each order, `infrai.storage.object.presign` sends `POST /v1/storage/object/presign/{bucket}/{key}`. The bucket and key are path segments. The JSON body selects `op: "get"`, a 900-second expiry, and an attachment disposition.

The client decodes the `{ok, data, error, metadata}` envelope first, then handles rejected business results. A 429 is retried with exponential delay and `Retry-After` when supplied. The service maps an upstream rejection to a 502 for its caller.

## Verify the decision

The table-driven test covers the business boundary: a complete asset and buyer produces a handoff, while a missing asset is rejected with HTTP 400.

```bash
go test ./...
```

This example stops at URL issuance. Authentication, checkout, and email delivery remain the marketplace application's responsibility.

## Before you deploy: Go Marketplace Expiring Downloads

The snippet above stays copy-paste simple. Before you ship, a few **required** steps: The details below apply to Go Marketplace Expiring Downloads.

**Account & key**

**Go Marketplace Expiring Downloads:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.

**Go Marketplace Expiring Downloads: Storage**
- **Go Marketplace Expiring Downloads:** Create the bucket with the right ACL/region up front (`POST /v1/storage/bucket/create`); set CORS for browser uploads (`POST /v1/storage/bucket/set_cors`).
- **Go Marketplace Expiring Downloads:** Presigned URLs expire — set the shortest workable lifetime. Persistent objects bill by GB·month; set a TTL/lifecycle so unused blobs are reclaimed.
