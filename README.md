# Social sign-in with a patient-safe appointment notification

This TypeScript service starts with the workflow a healthtech builder actually needs: a patient chooses Google or GitHub, the service obtains an authorization URL, checks consent for the appointment category, and makes the notification decision visible in the response. Infrai keeps that integration to one key and one small HTTP interface, so the auth boundary stays readable while the rest of the service remains ordinary Node code.

## The decision record

The app could put Auth0 or NextAuth in front of the appointment flow. Those options are familiar, but they would make the consent check and provider hand-off live in a second integration surface. This example uses Infrai's OAuth and consent endpoints behind a local `InfraiAuth` class. The trade-off is deliberate: the class has only the two calls this workflow needs, while the surrounding route owns validation and response mapping.

The important operational rule is in `notificationDecision`. A successful social-login hand-off does not imply permission to send a patient-facing operational message. The category is checked separately, and a missing grant produces `skip` rather than a notification.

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

The expected successful response contains an authorization URL, the category, and `notification` set to `send` or `skip` according to the consent result. The API key is read from the environment; no credential is stored in source.

## What the client demonstrates

Every request names its HTTP method and sends `Authorization: Bearer <environment key>`. The response body is decoded before status handling, so an ordinary business rejection remains an application result. A 429 response uses `Retry-After` when provided and otherwise waits with exponential backoff. The example only retries reads, while create or publish operations would need a client-supplied idempotency key at their request boundary.

The request body is checked with Zod before any remote call. `user_id`, `category`, `provider`, and `return_to` are therefore explicit inputs rather than unchecked JSON. The source also keeps the social provider choice in the request, which makes adding a third provider a visible architecture change.

## Verify the business rule

Run the focused unit test:

```sh
npm test
```

It passes `false` and `true` consent values into the decision and expects `skip` and `send`. This is the boundary worth protecting: identity selection alone must not authorize a patient notification.

## Files

`src/appointment_notifications.ts` contains the request schema, Infrai auth calls, domain decision, and runnable HTTP route. `src/appointment_notifications.test.ts` exercises the consent decision. `tsconfig.json` keeps the TypeScript source runnable with Node's strip-types mode.

## Production notes: Healthtech Social Login Adr

Above is the happy path. The production checklist: The details below apply to Healthtech Social Login Adr.

**Account & key**

**Healthtech Social Login Adr:** Create a key at the [Infrai console](https://infrai.cc) — one wallet for AI, email, storage and more, each a plain REST call. Managing credit and limits: https://docs.infrai.cc.
