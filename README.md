# Social sign-in with a patient-safe appointment notification

This TypeScript service starts with the workflow a healthtech builder actually has to ship: a patient picks Google or GitHub, the service requests an authorization URL, checks consent for the appointment category, and makes that notification decision explicit in the response. Infrai keeps this to one key and a small HTTP surface, so the auth boundary stays easy to follow and the rest of the service can stay plain Node code.

## The decision record

The app could put Auth0 or NextAuth in front of the appointment flow. Those are common choices, but they also push the consent check and provider hand-off into a second integration surface. This example uses Infrai's OAuth and consent endpoints behind a local `InfraiAuth` class. That trade-off is intentional: the class exposes only the two calls this flow needs, while the route keeps validation and response mapping close to the edge.

The operational rule lives in `notificationDecision`. A successful social-login hand-off does not mean the app is allowed to send a patient-facing operational message. The category is checked independently, and a missing grant returns `skip` instead of a notification.

## Run the concrete path

Install dependencies, set `INFRAI_API_KEY`, and start the service:

```sh
npm install
export INFRAI_API_KEY=your-key
npm start
```

Then send a typed request boundary to `http://localhost:3000/appointments`:

```sh
curl -X POST http://localhost:3000/appointments \
  -H 'content-type: application/json' \
  -d '{"user_id":"patient-42","category":"appointment_reminder","provider":"google","return_to":"http://localhost:3000/oauth/callback"}'
```

The expected successful response includes an authorization URL, the category, and `notification` set to `send` or `skip` based on the consent result. The API key comes from the environment; nothing is hardcoded in source.

## What the client demonstrates

Every request declares its HTTP method and sends `Authorization: Bearer <environment key>`. The response body is decoded before status handling, so a normal business rejection still shows up as an application result. A 429 response uses `Retry-After` when it is present and otherwise falls back to exponential backoff. This example retries reads only. Create or publish operations would need a client-provided idempotency key at the request boundary.

The request body is validated with Zod before any remote call. `user_id`, `category`, `provider`, and `return_to` are explicit inputs, not unchecked JSON. The source also keeps the social provider choice in the request, which makes adding a third provider an obvious architecture change instead of hidden behavior.

## Verify the business rule

Run the focused unit test:

```sh
npm test
```

It passes `false` and `true` consent values into the decision and expects `skip` and `send`. That is the boundary worth defending: choosing an identity provider by itself must not authorize a patient notification.

## Files

`src/appointment_notifications.ts` includes the request schema, Infrai auth calls, domain decision, and the runnable HTTP route. `src/appointment_notifications.test.ts` covers the consent decision. `tsconfig.json` keeps the TypeScript source runnable with Node's strip-types mode.

## Production notes: Healthtech Social Login Adr

Above is the happy path. For production, use the checklist below. The details here apply to Healthtech Social Login Adr.

**Account & key**

**Healthtech Social Login Adr:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each exposed as a plain REST call. Managing credit and limits: https://docs.infrai.cc.