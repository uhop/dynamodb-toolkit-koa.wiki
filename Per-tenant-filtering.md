# Per-tenant filtering

Many services need to constrain list operations to data owned by the current user / tenant / account. The adapter exposes [`exampleFromContext`](Options#examplefromcontext) exactly for this — it feeds the `example` argument of `Adapter.prepareListInput(example, index)`, which is typically wired to populate `KeyConditionExpression` parameters.

## The flow

```
GET /?status=active
     │
     ▼
exampleFromContext(query, null, ctx)
     │
     ▼ returns {tenantId: 'acme', status: 'active'}
Adapter.getList(opts, example, index)
     │
     ▼
Adapter.prepareListInput(example, index)  ← consumer-supplied hook
     │
     ▼ returns {IndexName: 'by-tenant', KeyConditionExpression: …, ExpressionAttributeValues: {':t': 'acme'}}
DynamoDB Query
```

Every piece is consumer-controlled. The adapter's job is to get `{tenantId, status}` from the request into the `Adapter`; what happens beyond that lives in `prepareListInput` on the `Adapter` instance.

## Example: auth-derived tenant

Auth middleware populates `ctx.state.user` upstream; the adapter merges that into every list query.

```js
import {Adapter} from 'dynamodb-toolkit';
import {createKoaAdapter} from 'dynamodb-toolkit-koa';

const items = new Adapter({
  client,
  table: 'items',
  keyFields: ['id'],
  hooks: {
    prepareListInput(example) {
      // example == {tenantId: 'acme', ...}
      return {
        IndexName: 'by-tenant-index',
        KeyConditionExpression: '#t = :t',
        ExpressionAttributeNames:  {'#t': 'tenantId'},
        ExpressionAttributeValues: {':t': example.tenantId}
      };
    },
    prepare(item, isPatch) {
      // Ensure writes also carry tenantId
      if (!isPatch && !item.tenantId) {
        throw Object.assign(new Error('tenantId required'), {status: 422, code: 'MissingTenant'});
      }
      return item;
    }
  }
});

app.use(auth);  // sets ctx.state.user.tenantId
app.use(mount('/items', createKoaAdapter(items, {
  exampleFromContext: (query, _body, ctx) => ({
    tenantId: ctx.state.user.tenantId
  })
})));
```

Requests:

- `GET /items/?limit=20` → `Query` with `tenantId = acme` (from `ctx.state.user`).
- `GET /items/?status=pending&limit=20` → `exampleFromContext` returns `{tenantId, status}`; your `prepareListInput` decides what to do with `status` (use another GSI, add a `FilterExpression`, ignore it…).

## Example: query-string-driven filter

For public APIs where the caller drives filtering, forward query parameters directly:

```js
createKoaAdapter(items, {
  exampleFromContext: query => ({
    category: query.category,
    status: query.status || 'active'
  })
});
```

Then `prepareListInput` picks whichever fields it needs:

```js
hooks: {
  prepareListInput(example, index) {
    if (example.category) {
      return {
        IndexName: index || 'by-category',
        KeyConditionExpression: '#c = :c',
        ExpressionAttributeNames:  {'#c': 'category'},
        ExpressionAttributeValues: {':c': example.category}
      };
    }
    return {};  // fall back to Scan
  }
}
```

## Interaction with `?sort=`

If the caller also passes `?sort=createdAt`, the adapter looks up `sortableIndices.createdAt` and passes the resulting index name as the `index` argument to `prepareListInput`. Your hook can use it to choose the right GSI:

```js
hooks: {
  prepareListInput(example, index) {
    // `index` here is whatever sortableIndices resolved to, or undefined.
    return {
      IndexName: index || 'by-tenant',
      KeyConditionExpression: '#t = :t',
      ExpressionAttributeNames:  {'#t': 'tenantId'},
      ExpressionAttributeValues: {':t': example.tenantId}
    };
  }
}
```

## Forwarding body to `exampleFromContext`

`PUT /-clone` and `PUT /-move` carry a body (the overlay). The second argument of `exampleFromContext` is the parsed body, so you can merge body-derived data into the example:

```js
createKoaAdapter(items, {
  exampleFromContext: (query, body, ctx) => ({
    tenantId: ctx.state.user.tenantId,
    // When the bulk operation includes a specific category overlay, scope the scan
    ...(body && body.category ? {category: body.category} : {})
  })
});
```

`GET /` and `DELETE /` pass `null` for `body`.

## When not to use `exampleFromContext`

If the filter is purely body-driven (`?filter=` query), use the parent toolkit's [`parseFilter` / `buildFilter`](https://github.com/uhop/dynamodb-toolkit/wiki/Expressions%3A-Filter-builder) pipeline instead. `exampleFromContext` is for **key-condition** scoping (which GSI, which partition); `?filter=` handles post-query field matching.

Rough guide:

- Partition / GSI selection → `exampleFromContext` + `prepareListInput`.
- Post-scan predicates → `?filter=` in the URL.
- Both at once → do both; they compose.
