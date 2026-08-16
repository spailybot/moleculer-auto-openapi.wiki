# ❓ Frequently Asked Questions (FAQ)

Here are answers to the most common questions and issues when using `moleculer-auto-openapi`.

---

### Q1: What version of OpenAPI is generated?
`moleculer-auto-openapi` natively generates **OpenAPI 3.1.0** specifications. It takes full advantage of JSON Schema 2020-12 alignment, polymorphic types, and plural `examples` arrays.

---

### Q2: How can I serve Swagger UI offline without relying on UNPKG CDN?
By default, the mixin fetches Swagger UI distribution assets from UNPKG (`//unpkg.com/swagger-ui-dist`).

To serve assets completely locally and offline:
1. Install `swagger-ui-dist`:
   ```bash
   npm install swagger-ui-dist@^5
   ```
2. Configure `swaggerUiDist` in your service settings:
   ```typescript
   settings: {
       swaggerUiDist: 'local' // Or provide a custom path / URL
   }
   ```

---

### Q3: How do I hide an action or a whole service from the OpenAPI documentation?
Set `openapi: false` in the action or service configuration:

* **Hide an action:**
  ```typescript
  actions: {
      internalHealth: {
          openapi: false,
          handler(ctx) { return 'OK'; }
      }
  }
  ```

* **Hide a full service:**
  ```typescript
  export default {
      name: 'internal-service',
      settings: {
          openapi: false
      }
  };
  ```

---

### Q4: How do I override or enrich parameters using `$$oa`?
Inside your `fastest-validator` rule schema, you can use:
* **Global meta shortcuts:** `$$title`, `$$description`, `$$default`, `$$example`, `$$examples`, `$$format`, `$$pattern`, `$$deprecated`.
* **The `$$oa` object:** Specify any standard OpenAPI schema property (`style`, `explode`, `allowEmptyValue`, `$ref`, etc.).

See the [Metaparams $$oa](Additional-params) wiki page for comprehensive examples.

---

### Q5: How do I handle file uploads (`multipart/form-data`)?
When an alias is configured for `multipart` or `stream`, `moleculer-auto-openapi` automatically generates a file upload `requestBody` (binary / octet-stream or multipart form). You can customize the form field name via `multiPartFileFieldName` in settings.

See the [File Upload](Home#file-upload) section on the Home page for more details.

---

### Q6: Can I use caching with OpenAPI generation?
Yes! If your `ServiceBroker` has a configured cacher (e.g. `Memory`, `Redis`), OpenAPI documents are automatically cached. You can configure caching behavior using `cacheOpenApi` and `cacheMode` in `OpenApiMixinSettings`.