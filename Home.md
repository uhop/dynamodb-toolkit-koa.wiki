# Dashboard

> **Superseded (0.4.0, 2026-07-17).** The Koa adapter now ships inside [`dynamodb-toolkit`](https://github.com/uhop/dynamodb-toolkit) as the `dynamodb-toolkit/koa` subpath export. This package is a frozen re-export thunk and this wiki is a historical copy of the standalone line — current docs live in the core wiki: [Framework adapters](https://github.com/uhop/dynamodb-toolkit/wiki/Framework-adapters) · [Koa adapter](https://github.com/uhop/dynamodb-toolkit/wiki/Koa-adapter). See [Release notes](Release-notes).

[![CI][ci-img]][ci-url] [![NPM version][npm-img]][npm-url]

[ci-img]: https://github.com/uhop/dynamodb-toolkit-koa/actions/workflows/tests.yml/badge.svg
[ci-url]: https://github.com/uhop/dynamodb-toolkit-koa/actions/workflows/tests.yml
[npm-img]: https://img.shields.io/npm/v/dynamodb-toolkit-koa.svg
[npm-url]: https://npmjs.org/package/dynamodb-toolkit-koa

Koa adapter for [`dynamodb-toolkit`](https://github.com/uhop/dynamodb-toolkit) v3. A single middleware factory that mounts the toolkit's standard REST route pack into a Koa application — same wire contract as the bundled `node:http` handler, translated for Koa's `(ctx, next)` shape.

Zero runtime dependencies; `koa` and `dynamodb-toolkit` are peer dependencies. ESM-only, hand-written `.d.ts` sidecars, tested on Node / Bun / Deno.

## Why a separate package?

The parent toolkit ships a framework-agnostic REST core (`dynamodb-toolkit/rest-core`) and a bundled `node:http` adapter (`dynamodb-toolkit/handler`). Framework-specific adapters live in their own packages so the core stays free of framework dependencies and each adapter can evolve at its own release cadence.

This adapter is **thin on purpose**: it's a translation layer, not a new framework. Parsing, envelope building, policy, and route-shape recognition all live in `dynamodb-toolkit` itself.

## Start here

- [Getting started](Getting-started) — install, first working example, request/response roundtrip
- [Routes](Routes) — the full standard route pack, one table per route
- [Options](Options) — `KoaAdapterOptions` reference (policy, keyFromPath, exampleFromContext, …)
- [Body parsing](Body-parsing) — pre-parsed bodies vs streaming, size caps
- [Error handling](Error-handling) — status-code mapping, custom error bodies
- [Composite keys](Composite-keys) — partition + sort key tables, per-tenant keying
- [Mounting and routing](Mounting-and-routing) — `koa-mount`, `@koa/router`, multiple collections
- [Per-tenant filtering](Per-tenant-filtering) — `exampleFromContext` + `prepareListInput` cookbook
- [Compatibility](Compatibility) — Koa versions, runtimes, Node floor

## How it fits with the parent toolkit

This adapter stands on these parent pieces:

- [`matchRoute`](https://github.com/uhop/dynamodb-toolkit/wiki/HTTP-handler) — pure route-shape recognizer.
- [`rest-core` parsers / builders / policy](https://github.com/uhop/dynamodb-toolkit/wiki/REST-core) — framework-agnostic wire format.
- [`Adapter`](https://github.com/uhop/dynamodb-toolkit/wiki/Adapter) — the CRUD + hooks layer that talks to DynamoDB.

If you already know the [REST-core contract](https://github.com/uhop/dynamodb-toolkit/wiki/REST-core) and the [HTTP handler's route pack](https://github.com/uhop/dynamodb-toolkit/wiki/HTTP-handler), you already know this adapter's wire behavior — the options surface mirrors `HandlerOptions` almost one-for-one.

## Install

```sh
npm install dynamodb-toolkit-koa dynamodb-toolkit koa @aws-sdk/client-dynamodb @aws-sdk/lib-dynamodb
```

`dynamodb-toolkit` and `koa` are **peer dependencies** — install them in the host app.

## 30-second example

```js
import Koa from 'koa';
import mount from 'koa-mount';
import {DynamoDBClient} from '@aws-sdk/client-dynamodb';
import {DynamoDBDocumentClient} from '@aws-sdk/lib-dynamodb';
import {Adapter} from 'dynamodb-toolkit';
import {createKoaAdapter} from 'dynamodb-toolkit-koa';

const client = DynamoDBDocumentClient.from(new DynamoDBClient({region: 'us-east-1'}));
const adapter = new Adapter({client, table: 'planets', keyFields: ['name']});

const app = new Koa();
app.use(mount('/planets', createKoaAdapter(adapter)));
app.listen(3000);
```

```sh
curl http://localhost:3000/planets/earth
curl -X PATCH http://localhost:3000/planets/earth -H 'content-type: application/json' -d '{"population":8.2e9}'
curl http://localhost:3000/planets/?limit=10\&sort=-name
```

See [Getting started](Getting-started) for a guided walkthrough.

## Source

- npm: [`dynamodb-toolkit-koa`](https://www.npmjs.com/package/dynamodb-toolkit-koa)
- GitHub: [`uhop/dynamodb-toolkit-koa`](https://github.com/uhop/dynamodb-toolkit-koa)
- License: [BSD-3-Clause](https://github.com/uhop/dynamodb-toolkit-koa/blob/master/LICENSE)
