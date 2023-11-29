# 📖 Home

Welcome to the moleculer-auto-openapi wiki!

Feel free to use the **Table of Contents** on the right to navigate.


---

## File Upload
When working with the file upload mechanism with `moleculer-web`, note that it uses the action parameters to send the file, which means you **cannot use the action's parameters** for other purposes in this case.

However, there's workarounds :
- You can specify params like other actions, and the params will be added with the file field . Pay attention to set all params **optional** else it will fail 
- You can use `openapi.requestBody` to do the schema manually. 

Furthermore, the `multiPartFileFieldName` setting allows you to set the **field name for the uploaded file**. However, this change is purely visual and does not impact the file received by the action. More details regarding this setting can be found [here](https://spailybot.github.io/moleculer-auto-openapi/types/index.OpenApiMixinSettings.html#:~:text=Optional-,multiPartFileFieldName,-%3F%3A%20string).

Importantly, if you set a limit in busboys in moleculer-web, either at the [route level](https://github.com/moleculerjs/moleculer-web/blob/ee81bda119be27e58ce83becff94fb70aaaecf09/examples/full/index.js#L198e) or at the [alias level](https://github.com/moleculerjs/moleculer-web/blob/ee81bda119be27e58ce83becff94fb70aaaecf09/examples/full/index.js#L187), and that limit is "1", then mixin will generate a single field, allowing you to upload one file. Else,it will generate an array of fields, facilitating the upload of multiple files.

:information_source: _Remember, in the case of receiving multiple files, the action will be invoked separately for each file._