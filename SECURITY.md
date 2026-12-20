# Security policy

## Supported versions

Only the live app, [tipsy-tap.vercel.app](https://tipsy-tap.vercel.app), and the `main` branch get fixes. Every merge to `main` goes live, so there are no older releases to patch.

## Report a vulnerability

Don't open a public issue. Report it privately through GitHub: [Report a vulnerability](https://github.com/Ouriel/drinks-counter/security/advisories/new) (Security tab). Only the maintainer can read it.

Include what you found, the steps to reproduce it and the impact you expect. You will get an answer in the report's thread. Once a fix is live, the advisory is published, with credit to you if you want it.

## Testing rules

- Test on a local copy, or with sessions and tables you created yourself.
- Don't read, change or delete other people's sessions, tables or bar menus, and don't add bars or drinks to shared menus on the live app.
- No load or denial-of-service tests against the live app, and no automated scanning of it.
