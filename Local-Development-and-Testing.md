# Local Development and Testing

Use Node.js 24 and the committed lockfile in an isolated development checkout. Review [package.json](https://github.com/Silentbot-online/SilentBot-Ecosystem/blob/main/package.json) and [deployment docs](https://github.com/Silentbot-online/SilentBot-Ecosystem/blob/main/docs/DEPLOYMENT.md).

```sh
npm ci
npm run typecheck
npm test
npm run build
```

Never reuse an owner's production configuration or processing data for local testing. Use a disposable database and synthetic records. [GitHub Actions](https://github.com/Silentbot-online/SilentBot-Ecosystem/actions) records validation for exact commits; it does not deploy to the existing live workspace.