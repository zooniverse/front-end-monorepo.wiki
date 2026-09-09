# Panoptes JavaScript Client, aka PJC

🚧 **2026.09.09: This page is still under construction** 🚧

PJC is a library used to help frontend code (website/web app) to talk to the Panoptes API, where all our Zooniverse data and authentication systems reside. The document is a quick guide on what PJC (updated for **v5.6.2**) has to offer, and how it's used.

Overview:

- Repo: https://github.com/zooniverse/panoptes-javascript-client
- PJC was originally designed for Zooniverse's early frontend, [PFE](https://github.com/zooniverse/Panoptes-Front-End/) (Panoptes Front End).
- As of Sep 2026, it's still used on [FEM](https://github.com/zooniverse/front-end-monorepo/) (Front End Monorepo), but we have plans to replace it.
- PJC **maintains state,** which basically means the library knows/remembers when a user is logged in, without the frontend code having to explicitly keep track of the state in its own store.

What we use (or _used to use_) PJC for:

- Managing Zooniverse user authentication. (Login, logout, getting bearer tokens, etc)
  - This is the primary use in FEM.
- Fetching, creating, and updating Zooniverse Resources (e.g. Workflows, Subjects, etc)
  - This was mostly used in PFE. In FEM, this is mostly supplanted by [Panoptes.js](https://github.com/zooniverse/front-end-monorepo/tree/main/packages/lib-panoptes-js)

## How FEM Uses PJC

As mentioned, FEM mostly 

### auth: Standard Authentication

TODO

```
import auth from 'panoptes-client/lib/auth'
```

**auth.checkCurrent()**

```
const panoptesUser = await auth.checkCurrent()
```

**auth.signIn()**

**auth.signOut()**

```
function onSignOut() {
  userStore.clear()
  auth.signOut()
}
```

**auth.checkBearerToken()**

```
const token = await auth.checkBearerToken()
const authorization = token ? `Bearer ${token}` : ''
```

**auth.register()**

**auth.resetPassword()**

**auth.requestPasswordReset()**

**auth.unsubscribeEmail()**

**auth.listen(), auth.stopListening()**

```
auth.listen('change', checkUserSession)
auth.stopListening('change', checkUserSession)
```


### oauth

Mostly used for FEM's lib-classifier dev server.

```
oauth.init('ZOONIVERSE_OAUTH_APP_ID')
.then((user) => {
  // yadda yadda
})
```

```
oauth.signIn(window.location.origin)

oauth.signOut().then(...)
```

```
const token = await oauth.checkBearerToken()
if (token) {
  return `Bearer ${token.access_token}`
}
```

## Other Ways To Use PJC

TODO: document historical uses of PJC









