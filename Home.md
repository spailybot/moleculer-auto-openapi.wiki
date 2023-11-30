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