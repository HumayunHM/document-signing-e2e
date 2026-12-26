# document-signing-e2e

A Playwright test suite for our own copy of [Documenso](https://github.com/documenso/documenso), an open source document signing app.

There are no tests yet. For now, this repo starts the app so it can be explored by hand.

## What you need

- [Docker Desktop](https://www.docker.com/products/docker-desktop/), installed and running
- A copy of this repo: `git clone https://github.com/HumayunHM/document-signing-e2e.git`

## Start

Open a terminal in the repo folder and run:

```
docker compose up -d --wait
```

The first start downloads the app and creates the database, so it can take up to half an hour on a computer with a mechanical hard drive. If the command stops with "unhealthy", run it again: it carries on from where it was. Later starts are much quicker. When the command finishes without an error, everything is ready:

| What | Where |
|---|---|
| Documenso | http://localhost:3000 |
| Email inbox | http://localhost:8025 |

To get in, sign up at http://localhost:3000/signup with any made-up email address and password. Then open the inbox and click the link in the confirmation email. Every email the app sends lands in that inbox, whatever address it was sent to, and none reach real people.

## Stop

```
docker compose down
```

Accounts and documents are kept for the next start. Emails in the inbox are not.

## Start again from empty

This permanently deletes every account and document in this local copy:

```
docker compose down -v
```

## If something goes wrong

- **An error that mentions a port** ("already allocated", "not available" or "already in use"): another program is using port 3000 or 8025. Close it and start again.
- **Anything else**: `docker compose logs app` shows what the app reported.

## Good to know

- Documenso is pinned to v2.23.1 in `compose.yaml`, so everyone explores and tests the same version.
- The signing certificate and all keys are random and created on your computer at the first start. The certificate is self-signed, so PDF readers will say the signer isn't trusted. That is expected.
- Only PDF uploads work. Word files need an extra conversion service, which isn't included.
- This setup is for local testing only. Don't put real documents in it.
