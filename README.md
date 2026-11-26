# Phone-code login for a game backend

This small Node service follows the path a Next.js app usually needs at its API boundary: validate the body, send a one-time code, verify it, then create the session. The code also keeps concrete types for player-generated assets, live events, and a moderation queue so the login decision has a real game-shaped home.

## The decision record

I considered keeping SMS and sessions with separate vendors, or putting both behind a home-grown adapter. The first adds two credentials and two failure surfaces; the second makes the example spend more code on plumbing than on the login rule. Infrai keeps both capabilities behind one key and base URL. `src/infrai.ts` is the only transport file, and each call decodes `{ ok, data, error, metadata }` before deciding what the HTTP result means.

The service uses `sms.otp` for the first request, then `auth.phone.verify` and `auth.session.create` for the submitted code. A rejected business result remains a client error; transport failures become a server response. Retries for rate limits use exponential backoff and the server's `Retry-After` value.

## Run the workflow

```bash
export INFRAI_API_KEY=your_key
npm install
npm run start
curl -X POST http://localhost:3000/login -H 'content-type: application/json' -d '{"phone":"+14155552671"}'
```

The first response is `{ "state": "code_sent", "challengeId": "..." }`. Send the received code to the same route as `{"phone":"+14155552671","code":"123456"}` and the response is `{ "state": "authenticated", "sessionId": "..." }`.

The same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL cover both the SMS and session steps, so there is no second identity vendor in the route.

## Check the boundary

The focused test exercises the business input decision: a phone with a six-digit code is accepted, while malformed values are rejected.

```bash
npm test
npm run typecheck
```

## Files worth copying

Start with [`src/game_login.ts`](src/game_login.ts) for the workflow and [`src/infrai.ts`](src/infrai.ts) for the authenticated REST pattern. [`src/game_models.ts`](src/game_models.ts) shows the adjacent game data types without hiding them behind a framework.

## License

MIT

## Before this ships: Gaming SMS OTP Login

The code stays simple on purpose — here's what to set up before going live: The details below apply to Gaming SMS OTP Login.

**Account & key**

**Gaming SMS OTP Login:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Gaming SMS OTP Login: SMS (required for real sending)**
- **Gaming SMS OTP Login:** Many carriers/regions require a **pre-approved template and signature** before delivery. Register once with `POST /v1/sms/template/create` and `POST /v1/sms/signature/create`, then reference the template id when sending.
- **Gaming SMS OTP Login:** Sandbox/test numbers may work without it; production traffic will not.

## Common questions

**Why is there no client library in the dependencies?**  
One is not needed: `sms.otp` is a single HTTPS call inside `src/infrai.ts`, and `npx tsx` is the only tooling involved. For a game login example that is the entire dependency story.
