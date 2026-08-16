# 💻 TypeScript Usage & Typings

`moleculer-auto-openapi` is written in TypeScript and provides complete type definitions.

---

## 1. Exported Types Reference

| Type | Purpose |
| :--- | :--- |
| `OpenApiMixinSettings` | Settings schema for the OpenAPI mixin service. |
| `ApiSettingsSchemaOpenApi` | Extended `ApiSettingsSchema` for `moleculer-web` API Gateway services. |
| `ActionOpenApi` | Custom `openapi` metadata block structure on action definitions. |
| `FVOARuleMetaKeys` | Typing for `$$oa` metadata within `fastest-validator` rule definitions. |
| `filterAliasesFn` | Typing for the `filterAliases` custom service method. |
| `OA_GENERATE_DOCS_INPUT` / `OA_GENERATE_DOCS_OUTPUT` | Action input/output types for `openapi.generateDocs`. |

---

## 2. Examples

### Typing your OpenAPI Service

```typescript
import { OpenApiMixin, type OpenApiMixinSettings, type MoleculerWebTypes } from '@spailybot/moleculer-auto-openapi';
import { Service, type ServiceBroker, type ServiceSchema } from 'moleculer';

export const OpenApiService: ServiceSchema<OpenApiMixinSettings & MoleculerWebTypes.RestServiceSettings> = {
    name: 'openapi',
    mixins: [OpenApiMixin],
    settings: {
        rest: '/openapi',
        openApiPaths: '/openapi',
        openapi: {
            info: {
                title: 'My API',
                version: '1.0.0'
            }
        }
    }
};
```

### Typing Actions with OpenAPI Metadata

```typescript
import type { ActionSchema } from 'moleculer';
import type { ActionOpenApi } from '@spailybot/moleculer-auto-openapi';

export const getUserAction: ActionSchema & { openapi?: ActionOpenApi } = {
    openapi: {
        summary: 'Get user by ID',
        description: 'Returns the user profile matching the given identifier.',
        tags: ['Users'],
        responses: {
            200: {
                description: 'User profile found'
            },
            404: {
                description: 'User not found'
            }
        }
    },
    params: {
        id: { type: 'string', $$description: 'Unique user identifier' }
    },
    handler(ctx) {
        return { id: ctx.params.id };
    }
};
```

---

## 3. Type Acquisition on Other Nodes

To include only the typings without bundling the implementation on remote broker nodes:

```json
{
  "typeAcquisition": {
    "enable": true,
    "include": ["./node_modules/@spailybot/moleculer-auto-openapi/index.d.ts"]
  }
}
```