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

## auth library: Standard Authentication

As mentioned, FEM mostly uses PJC for managing authentication states, and this is where the `auth` library comes in.

- Code: https://github.com/zooniverse/panoptes-javascript-client/blob/721b696/lib/auth.js
- This library **maintains state,** 

The `auth` library is used for managing authentication, and authentication state.

Usage:

```
import auth from 'panoptes-client/lib/auth'
```

### Checking Current User

**auth.checkCurrent()**

```
const panoptesUser = await auth.checkCurrent()
```

### Checking Current User's Bearer Token

**auth.checkBearerToken()**

```
const token = await auth.checkBearerToken()
const authorization = token ? `Bearer ${token}` : ''
```

### Signing In and Signing Out

**auth.signIn()**

**auth.signOut()**

### Account Management

**auth.register()**

**auth.changePassword()**

**auth.resetPassword()**

**auth.requestPasswordReset()**

**auth.unsubscribeEmail()**

### Listening for Events

**auth.listen(), auth.stopListening()**

```
auth.listen('change', checkUserSession)
auth.stopListening('change', checkUserSession)
```

### Disable Account

☠️ Dangerous Forbidden Technique ☠️

**auth.disableAccount()** disables or deletes a signed-in user's account, maybe, probably? Nobody knows for sure. All I can tell you is that we _don't_ use this method anywhere in our FEM or PFE code, so it may be a legacy from days of yore.

Nowadays, if a Zooniverse user wants to delete their account, they need to go to https://panoptes.zooniverse.org/profile [(alt)](https://signin.zooniverse.org/profile) and click on "Cancel My Account"

So for the love of goodness, please don't use this function.

## oauth library: 

The `oauth` library is the [OAuth-compatible authentication library.](https://oauth.net/2/) (No surprises there.) In FEM, this is mostly used for the Classifier's (lib-classifier's) dev server. Curious devs can also use OAuth to allow Zooniverse users access to their websites (i.e. custom frontends).

The main differences when using `oauth` instead of `auth` are as follows:

- When the user tries to sign in, they're directed to Panoptes (i.e. the OAuth server, at https://panoptes.zooniverse.org/users/sign_in) to sign in, before being redirected back to the website.
- `auth` is meant to work fairly seamlessly with `*.zooniverse.org` domain websites.
- `oauth` can be used with non-`*.zooniverse.org` websites. (i.e. custom frontends)
- You'll need to set up a Zooniverse OAuth app at https://panoptes.zooniverse.org/oauth/applications, specify the scope of the app (i.e. what resources does the website need), and 

### Setup

When your website (custom frontend) starts, the `oauth` needs to initialise contact with the Panoptes server, to check if there's a signed-in user.

**oauth.init()** is a Promise that returns either...
- a Panoptes User resource, if there's a signed-in user (determined either by checking either local storage, or the URL hash in the case of a user that was juuust redirected back from the Panoptes Sign In page) 
- or null.

```
oauth.init('ZOONIVERSE_OAUTH_APP_ID')
.then((user) => {
  // If the user is signed, do something with the Zooniverse User resource.
})
```

### Sign In

**oauth.signIn()** will send users to the Panoptes Sign In page. A return URL is required so the Panoptes server knows where to send the now-authenticated user back to on a successful sign in.

```
oauth.signIn(WEBSITE_RETURN_URL)
```

### Sign Out

**oauth.signOut()** is an async method that informs Panoptes that the user is signing out (i.e. https://panoptes.zooniverse.org/users/sign_out) and scrubs all user data from the library's local state.

- It should _always return_ null.
- If there's an error, it'll be a _thrown_ error has has to be catch()-ed.

```
oauth.signOut()
.then(() => {
  // Clean up your website's data store, etc
})
```

### Checking Bearer Token

**oauth.checkBearerToken()** is an async method that gets the token data of a signed-in user.

```
const token = await oauth.checkBearerToken()
```

If a user is signed in, the returned value will be in the shape of...

```
{ access_token: 'eyBlahBlahBlah',  // This bit's the important bit.
  token_type: 'Bearer',
  expires_in: '7200',
  expires_at: 946684800000 }
```

If there's no signed-in user, the returned value will be null.

### Listening for Events

**oauth.listen()** and **oauth.stopListening()** should function the same as their `auth` siblings. Check the documentation for that.

## Other Ways To Use PJC

TODO: document historical uses of PJC. This has mostly been replaced with Panoptes.js
