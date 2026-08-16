# 🛠️ Metaparams `$$oa`

The `$$oa` property can be used inside your `fastest-validator` rule definitions to enrich, override, or reference OpenAPI schema and parameter configurations.

> [!WARNING]
> The use of metaparams `$$oa` in Fastest-Validator requires at least version `1.18.0`.

---

## 1. Global Schema Keys

In addition to custom parameters, `moleculer-auto-openapi` supports global schema properties. You can define these either as global keys (prefixed with `$$`) or within the `$$oa` object:

* **Supported keys**:
  * `$$title` / `title`
  * `$$description` / `description`
  * `$$default` / `default`
  * `$$example` / `example`
  * `$$examples` / `examples`
  * `$$format` / `format`
  * `$$readOnly` / `readOnly`
  * `$$writeOnly` / `writeOnly`
  * `$$deprecated` / `deprecated`
  * `$$pattern` / `pattern`

---

## 2. Parameter-Specific Configurations

For query or header parameters, you can customize OpenAPI-specific parameter attributes directly inside `$$oa`:

| Key | Description | Example |
| --- | --- | --- |
| `style` | Serialization style of the parameter (e.g., `form`, `deepObject`). Defaults to `deepObject` for objects. | `style: "form"` |
| `explode` | Whether to explode parameter values (defaults to `true` for objects). | `explode: true` |
| `allowEmptyValue` | Allow an empty value to be sent. | `allowEmptyValue: true` |
| `allowReserved` | Allow reserved characters to be sent. | `allowReserved: true` |
| `example` / `examples` | Provide parameter examples. | `example: "value"` |
| `required` | Explicitly override parameter requirement. | `required: true` |

### Example

```typescript
params: {
    queryParam: {
        type: 'string',
        optional: true,
        $$oa: {
            description: 'A query parameter with custom style',
            style: 'form',
            explode: true,
            allowEmptyValue: true,
            example: 'test-value'
        }
    }
}
```

---

## 3. Schema and Parameter References (`$ref`)

You can reference existing OpenAPI components (defined in your routes or OpenAPI service settings) by specifying a `$ref` within the `$$oa` block.

### Schema Reference (`#/components/schemas/...`)
If the `$ref` points to a schema, it will create a parameter with its schema pointing to the referenced component. You can also override attributes like `description`.

```typescript
params: {
    schemaRefParam: {
        type: 'object',
        $$oa: {
            $ref: '#/components/schemas/CustomUser',
            description: 'Overridden custom user schema description'
        }
    }
}
```

### Parameter Reference (`#/components/parameters/...`)
If the `$ref` points to a parameter, the mixin will output a direct reference object (`{ "$ref": "#/components/parameters/MyParam" }`) in the path parameters array, along with any optional overrides.

```typescript
params: {
    paramRefParam: {
        type: 'string',
        $$oa: {
            $ref: '#/components/parameters/CustomHeaderParam',
            description: 'Overridden parameter description'
        }
    }
}
```

---

## 4. OpenAPI 3.1 Example Normalization

In OpenAPI 3.1, schema examples are defined as an array under `examples`. When you provide an `example` (singular) inside `$$oa` or via `$$example`, `moleculer-auto-openapi` automatically pluralizes and normalizes it to `examples: [value]` in the generated schema:

```typescript
params: {
    apiKey: {
        type: 'string',
        $$oa: {
            example: 'abc123xyz' // Generated schema: { type: 'string', examples: ['abc123xyz'] }
        }
    }
}
```

---

## 5. Suppressing or Overriding Schema Properties

You can suppress properties generated from Fastest-Validator (such as long enum lists) by setting them to `undefined` inside `$$oa`:

```typescript
params: {
    timezone: {
        type: 'string',
        enum: ['Europe/Paris', 'America/New_York', 'Asia/Tokyo', '...'], // Large enum in validator
        $$oa: {
            enum: undefined, // Suppresses enum output in OpenAPI docs
            description: 'Valid IANA timezone',
            example: 'Europe/Paris'
        }
    }
}
```