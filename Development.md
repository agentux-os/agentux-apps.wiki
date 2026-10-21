No dependencies and no build: Node.js serves the files and runs the checks.

```sh
npm test                 # validate-office.mjs and validate-command.mjs
npm run serve            # Office on http://127.0.0.1:4173 (fixture data)
npm run serve:command    # Command console on http://127.0.0.1:4174 (demo data)
```

Against a real Command server:

```sh
COMMAND_URL=https://command.example COMMAND_TOKEN=<operator token> npm run serve:command
```

The token needs `node.command` and `node.enroll`. The browser calls Command directly, and Command does not send CORS headers yet, so in practice serve the console from the **same origin** as Command (for example, both behind one reverse proxy).

The repository has no CI yet: run `npm test` before you push.
