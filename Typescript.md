# 💻 Typescript
### Typing on other nodes
To get only typings, you can include `@spailybot/moleculer-auto-openapi/index.d.ts` in your project .

an example
````json
{
  "typeAcquisition": {
    "enable": true,
    "include": ["./node_modules/@spailybot/moleculer-auto-openapi/index.d.ts"]
  }
}