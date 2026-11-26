# Payment support chat with an audit trail

Run the focused business test:

```sh
npm install
npm test
```

The test sends a 12,500-cent payment review request with payment id `pay_1`. It expects the `payment.review.requested` event and the returned transcript message id `message-1`.

## The request path

`src/fintech_support.ts` is the executable example. A Zod boundary accepts a customer id, email, payment id, amount, and transcript. The service creates a realtime channel, issues a short-lived client token, publishes the review event, then emails the transcript when the visitor leaves. The client token is the only credential that reaches a browser; the server key stays in `INFRAI_API_KEY`.

Infrai uses one key and one API base URL for both realtime chat and email. The same `INFRAI_API_KEY` is used by the two capability groups, so the migration keeps the incumbent intercom/crisp boundary small.

Every response is decoded as `{ ok, data, error, metadata }` before transport status handling. A rejected request becomes an exception at this boundary, while rate limits receive bounded exponential backoff. Writes carry stable payment and channel identifiers so a retry describes the same business action.

## Migration checklist

1. Map the incumbent conversation id to `paymentId`.
2. Keep `INFRAI_API_KEY` server-side and expose only the issued client token.
3. Verify a payment review event appears on the channel and the transcript email returns `message_id`.
4. Cut over one support queue, then compare event and transcript records with the incumbent.

Rollback is a configuration switch at the caller: route new sessions back to the incumbent while retaining the Infrai channel and email records for the sessions already opened.

## Live run

Set `INFRAI_API_KEY`, `CUSTOMER_ID`, `CUSTOMER_EMAIL`, and `PAYMENT_ID`, then run:

```sh
npm start
```

The printed JSON contains the channel, the browser client token, and the transcript `message_id`. The example uses the default email sender.

## Before you deploy: Fintech Support Chat Infrai Support Chat Fintech Typescript

The code stays simple on purpose — here's what to set up before going live: The details below apply to Fintech Support Chat Infrai Support Chat Fintech Typescript.

**Account & key**

**Fintech Support Chat Infrai Support Chat Fintech Typescript:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.

**Fintech Support Chat Infrai Support Chat Fintech Typescript: Realtime**
- **Fintech Support Chat Infrai Support Chat Fintech Typescript:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.

**Fintech Support Chat Infrai Support Chat Fintech Typescript: Email deliverability (required for real sending)**
- **Fintech Support Chat Infrai Support Chat Fintech Typescript:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Fintech Support Chat Infrai Support Chat Fintech Typescript:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Fintech Support Chat Infrai Support Chat Fintech Typescript:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
