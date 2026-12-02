# Cookie Consent Configuration

Shared configuration to implement [https://github.com/orestbida/cookieconsent](https://github.com/orestbida/cookieconsent)

## Install

Published to GitHub Packages as `@client-giant/cookie-consent-config`. The consuming repo (or your `~/.npmrc`) needs:

```
@client-giant:registry=https://npm.pkg.github.com/
//npm.pkg.github.com/:_authToken=<token with read:packages>
```

```sh
npm install @client-giant/cookie-consent-config
```

```js
import { cookieConsentConfig } from "@client-giant/cookie-consent-config";
```

## Releasing

Merging to `main` runs `.github/workflows/build-and-version.yml`: it runs the tests, bumps the patch version, pushes the tag, and publishes. Don't bump the version by hand.
