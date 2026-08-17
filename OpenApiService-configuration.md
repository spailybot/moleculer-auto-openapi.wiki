# 🛠️ OpenApiService configuration

The mixin is consumed through a dedicated service. Below is a complete example (inspired by the [petstore example](https://github.com/spailybot/moleculer-auto-openapi/tree/main/examples/petstore)) and the documentation of every available setting.

## Base service

```typescript
import { Context, Service, ServiceBroker, ServiceMethods } from 'moleculer';
import { RuleCustom } from 'fastest-validator';
import {
    OpenApiMixin,
    type addMappersFn,
    type Alias,
    type filterAliasesFn,
    type Mapper,
    type MoleculerWebTypes,
    type OA_GENERATE_DOCS_INPUT,
    type OpenApiMixinSettings,
    type RuleToSchemaFunction,
    type SchemaToRules
} from '@spailybot/moleculer-auto-openapi';

export default class OpenApiService extends Service<OpenApiMixinSettings & MoleculerWebTypes.RestServiceSettings> {
    public constructor(public broker: ServiceBroker) {
        super(broker);

        this.parseServiceSchema({
            name: 'openapi',
            mixins: [OpenApiMixin],
            settings: {
                rest: '/',
                openapi: {
                    info: {
                        title: 'My API',
                        version: '1.0.0'
                    }
                },
                skipUnresolvedActions: true
            }
        });
    }
}
```

You then expose this service through your `moleculer-web` gateway (route aliases, `autoAliases` or a whitelist) — see [Home](Home) for the gateway wiring.

## Settings

| Setting | Description | Default |
| --- | --- | --- |
| `onlyLocal` | Build the documentation from local services only (same node). | `false` |
| `openapi` | Base of the OpenAPI document (info, components, securitySchemes, servers, ...). | built-in defaults |
| `openApiPaths` | Paths of the generated endpoints (`schemaPath`, `uiPath`, `assetsPath`, `oauth2RedirectPath`) or a base path string. | auto |
| `skipUnresolvedActions` | Skip aliases whose action cannot be resolved instead of raising an error. | `true` |
| `cacheOpenApi` | Enable caching of the generated documentation (needs a cacher on the broker). | `true` |
| `cacheMode` | `NEXT_CALL` (invalidate cache on alias change, rebuild on next call), `REFRESH` (rebuild immediately) or `TIMEOUT` (only TTL based). | `NEXT_CALL` |
| `summaryTemplate` | Template of the operation summary (`{{summary}}`, `{{action}}`, `{{autoAlias}}`). | `{{summary}}\n ({{action}}){{autoAlias}}` |
| `returnAssetsAsStream` | Serve Swagger UI assets as a stream instead of a buffer. | `true` |
| `defaultResponseContentType` | Default `content-type` of the responses. | `application/json` |
| `multiPartFileFieldName` | Name of the generated file field in multipart documentation. | `file` |
| `addServiceNameToTags` | Add the service name to the tags. | `false` |
| `UIOptions` | Options forwarded to the Swagger UI. | `{}` |
| `UIOauthOptions` | OAuth2 configuration forwarded to `ui.initOAuth`. | - |

## Methods

The mixin exposes two override-able methods:

- `filterAliases(ctx, aliases)` — filter the aliases used to build the documentation (e.g. by params or meta). Example:

```typescript
methods: {
    filterAliases: (ctx: Context<OA_GENERATE_DOCS_INPUT & { admin?: string }>, aliases: Array<Alias>): Array<Alias> => {
        return ctx.params?.admin !== undefined ? aliases.filter((a) => a.service?.name === 'admin') : aliases;
    }
} as ServiceMethods & { filterAliases: filterAliasesFn }
```

- `addMappers(...)` — add custom `fastest-validator` rule mappers:

```typescript
methods: {
    addMappers: (getSchemaObjectFromRule, getSchemaObjectFromSchema): Record<string, Mapper<RuleCustom>> => {
        return {
            even: () => ({ type: 'number', examples: [2, 4, 6, 8, 10] })
        };
    }
} as ServiceMethods & { addMappers: addMappersFn }
```

## Regeneration event & throttle

When services join or leave the network, `moleculer-web` regenerates its aliases and emits the `$api.aliases.regenerated` event. The mixin listens to it to **invalidate the cached documentation** and **regenerate the UI paths**. Because this can happen in bursts, the event is handled with a **10 second throttle by default**.

> [!NOTE]
> Moleculer only supports `throttle` on **events** (not on actions).

Because Moleculer merges the events of a service with the ones of its mixins, you can override the throttle by redeclaring the event:

```typescript
export default {
    name: 'openapi',
    mixins: [OpenApiMixin],
    events: {
        '$api.aliases.regenerated': {
            throttle: 5000 // 5 seconds instead of the default 10
        }
    }
};
```

Set `throttle: 0` to disable it entirely. Note that any handler you declare is **concatenated** with the mixin's own handler (both run), and your `throttle` applies to the merged handler.

> [!IMPORTANT]
> With the throttle enabled, the cache invalidation happens **at most once per throttle window**: the served documentation can be stale for up to `throttle` milliseconds after a route change. The first event of a burst is always handled immediately.