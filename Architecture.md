# Architecture and Scope

The source uses React, TypeScript, Vinext, Cloudflare Workers and D1. The interface includes project inventory, connection profiles (metadata only), deployment plans, roadmap tasks, monitoring checks and audit records. See repository [docs](https://github.com/Silentbot-online/SilentBot-Ecosystem/tree/main/docs) for implementation scope.

A saved connection is not an authenticated external integration; a deployment plan does not run a deployment. External provider execution, customer self-hosting and partner-facing API require independent verified implementation. Do not publish private project configuration or operation records in Wiki.