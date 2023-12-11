# 📖 Home

Welcome to the moleculer-auto-openapi wiki!

Feel free to use the **Table of Contents** on the right to navigate.


---

## File Upload
When using the file upload mechanism with `moleculer-web`, be aware that it uses action parameters to send the file. This means that you **cannot use action's parameters** for other purposes in this specific case.

It's important to note that `moleculer-web` does not support sending a file as well as other fields at the same time. So, the params will be automatically added to query, forcing them to body will skip them

The `multiPartFileFieldName` setting allows you to define the **field name for the uploaded file**. However, this modification is purely aesthetic and does not affect the file received by the action. More details about this setting can be found [here](https://spailybot.github.io/moleculer-auto-openapi/types/index.OpenApiMixinSettings.html#:~:text=Optional-,multiPartFileFieldName,-%3F%3A%20string).

If you set a limit in busboys in moleculer-web, either at the [route level](https://github.com/moleculerjs/moleculer-web/blob/ee81bda119be27e58ce83becff94fb70aaaecf09/examples/full/index.js#L198e) or at the [alias level](https://github.com/moleculerjs/moleculer-web/blob/ee81bda119be27e58ce83becff94fb70aaaecf09/examples/full/index.js#L187), and that limit is "1", the mixin will generate a single field, facilitating the upload of a single file. Otherwise, it will generate a field array, enabling the upload of multiple files.

:information_source: _Remember that in case of receiving multiple files, the action will be invoked separately for each one._

## Filter documentation


The `filterAliases` is a method in our service. This method matches to the type `filterAliasesFn` (Documentation: [Link](https://spailybot.github.io/moleculer-auto-openapi/types/index.filterAliasesFn.html)).

### Global example:

```typescript
{
    name: 'openapi',
    // [...]
    methods: {
        filterAliases: (ctx: Context<OA_GENERATE_DOCS_INPUT>, aliases: Array<Alias>): Array<Alias> => {
            return aliases;
        }
    } as ServiceMethods & { filterAliases: filterAliasesFn },
}
```

In this example, `filterAliases` is defined to return aliases as it is.

### Example with the aliases filtered based on the associated service name and presence of the "admin" parameter:

```typescript
{
    methods: {
        filterAliases: (ctx: Context<OA_GENERATE_DOCS_INPUT & {admin?:string}>, aliases: Array<Alias>): Array<Alias> => {
            return aliases.filter(alias => ctx.params?.admin !== undefined ? alias.service?.name == "admin" : alias.service?.name == "admin")
        }
    } as ServiceMethods & { filterAliases: filterAliasesFn },
}
```

In this example, we are filtering the aliases. If the 'admin' parameter is available in the context params, then the aliases which have service name as 'admin' are returned.

### Example with the aliases filtered based on the associated service name and the presence of "admin" in the metadata:

```typescript
{
    methods: {
        filterAliases: (ctx: Context<OA_GENERATE_DOCS_INPUT, {admin?: boolean}>, aliases: Array<Alias>): Array<Alias> => {
            return aliases.filter(alias => ctx.meta?.admin ? alias.service?.name == "admin" : alias.service?.name == "admin")
        }
    } as ServiceMethods & { filterAliases: filterAliasesFn },
}
```

In this example, similar to the previous one, the aliases are being filtered. The difference here is the condition, where if 'admin' is present in the metadata, the aliases which have service name as 'admin' are returned.