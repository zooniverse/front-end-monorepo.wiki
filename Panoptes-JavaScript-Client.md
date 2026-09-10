# Panoptes JavaScript Client, aka PJC

🚧 **2026.09.10: This page is still under construction. auth's Account Management section still needs to be filled.** 🚧

PJC is a library used to help frontend code (website/web app) to talk to the Panoptes API, where all our Zooniverse data and authentication systems reside. The document is a quick guide on what PJC (updated for **v5.6.2**) has to offer, and how it's used.

Overview:

- Repo: https://github.com/zooniverse/panoptes-javascript-client
- PJC was originally designed for Zooniverse's early frontend, [PFE](https://github.com/zooniverse/Panoptes-Front-End/) (Panoptes Front End).
- As of Sep 2026, it's still used on [FEM](https://github.com/zooniverse/front-end-monorepo/) (Front End Monorepo), but we have plans to replace it.
- PJC **maintains state,** which basically means the library knows/remembers when a user is signed in, without the frontend code having to explicitly keep track of the state in its own store.

What we use (or _used to use_) PJC for:

- Managing Zooniverse user authentication. (Sign in, sign out, getting bearer tokens, etc)
  - This is the primary use in FEM.
- Fetching, creating, and updating Zooniverse Resources (e.g. Workflows, Subjects, etc)
  - This was mostly used in PFE. In FEM, this is mostly supplanted by [Panoptes.js](https://github.com/zooniverse/front-end-monorepo/tree/main/packages/lib-panoptes-js)

Additional reading:

- The frontend dev team previously studied how authentication _should_ work, and how PJC actually does it. Check _Frontend Dev - Understanding Auth 2024.12.19_: https://docs.google.com/presentation/d/1KwqAjUcFa7QENV2N-qpDs7deILp_nIHl_K-ZBx8G9K4/edit?usp=sharing (🔒 requires Zooniverse account)

## auth library: Standard Authentication

As mentioned, FEM mostly uses PJC for managing authentication states, and this is where the `auth` library comes in.

The `auth` library is used for managing authentication (sign in & sign out), authentication state ("am I signed in?"), and other functions related to the Zooniverse user account.

- Code: https://github.com/zooniverse/panoptes-javascript-client/blob/721b696/lib/auth.js
- This library **maintains state,** meaning the `auth` object itself will save and keep track of the current signed-in user data.
- Works best with `*.zooniverse.org` domain websites.
- Unlike the `oauth` library, the user can remain on the same webpage when signing in. (i.e. they're not redirected to Panoptes to sign in, then redirected back to the website on success.)

Usage:

```
import auth from 'panoptes-client/lib/auth'
```

### Checking Current User

**auth.checkCurrent()** is an async function that _initialises the authentication state_ and checks if a user is currently signed in.

(Reminder: if you don't initialise the auth system, you can never be sure if "user === null" means "user isn't signed in" or "I haven't asked Panoptes if there's a user to begin with so I don't know". Therefore, checkCurrent() should be called at least once when the page loads, before any "who's the current signed-in user" code triggers.)

If a user isn't signed in, this function returns null.

If a user _is_ signed in, this function returns a Panoptes User resource. _Also,_ if this is the first time this session that a signed-in user is confirmed, then the following will also occur: 1. the internal state of the `auth` object will update to save the User resource and bearer token details, and 2. the `"change"` event will be emitted, with the User resource as an argument.

```
const panoptesUser = await auth.checkCurrent()
```

In many cases in FEM, we don't care about the returned User resource, and just want to initialise the authentication system so we can get to the other parts.

```
await auth.checkCurrent()
const token = await auth.checkBearerToken()
```

Fun facts:

- checkCurrent() determines if _Panoptes_ thinks there's a signed-in user by pinging Panoptes's /oauth/token with a POST request. This request, in addition to specifying a hard-coded client ID, also has a _Panoptes session cookie_ embedded in the request header, which happens outside of the JS code. (i.e. it's a security thing handled implicitly by the browser. Heck, our code can't even see the Panoptes session cookie via document.cookie.)
- In theory, when a new bearer token is received (as is the case on initialising then detecting a signed-in user), the `"refresh"` event _should_ be emitted, with the bearer token. However, since neither PFE nor FEM ever listens for this event, we've never quite confirmed this.

### Checking Current User's Bearer Token

**auth.checkBearerToken()** is an async function that gets the signed-in user's saved bearer token, which can then be used to make authenticated requests to Panoptes. This function returns a string that looks like `"eyABCDEFGHJIJKLMNO..."` if a user is signed in, or an empty string `""` otherwise.

The bearer token, if you're curious, is saved in the `auth` object itself alongside its expiry details.

```
await auth.checkCurrent()
const token = await auth.checkBearerToken()
const authorization = token ? `Bearer ${token}` : ''

const response = await fetch('SOME_PANOPTES_ENDPOINT', { headers: { authorization } })
```

Fun facts:

- For context: in PFE, authenticated calls to Panoptes resources (e.g. "fetch all Projects that I own") are made via PJC. In FEM, we're trying to move away from PJC, so we use the bearer token to manually create our own authenticated calls... but we still need PJC to get the bearer token to begin with. 🤷
- checkBearerToken() also triggers a refresh of the user's _bearer token_ (the magic ticket stub provided by Panoptes, which the client/browser can use to prove its user's identity) in the event that the token has expired.
  - If a new bearer token is fetched this way, it _should_ emit the `"refresh"` event. However, same caveats apply here as checkCurrent(): this has never been tested in either PFE nor FEM.  

### Signing In and Signing Out

**auth.signIn()** is an async function that uses user-provided credentials to sign into the Panoptes.

On a successful sign in, this returns a User resource. _Also,_ the following will occur: 1. the internal state of the `auth` object will update to save the User resource and bearer token details, and 2. the `"change"` event will be emitted, with the User resource as an argument.

On a failed sign in (e.g. wrong password), this throws an error.

```
try {
  const user = await auth.signIn({ login: 'foo', password: 'bar })
} catch (err) {
  // Failed to sign in, florp.
}
```

**auth.signOut()** is an async function that informs Panoptes that the current user wishes to sign out. 

On a successful sign in, this returns null. _Also,_ 1. the internal state of the `auth` object will be updated, and 2. the "change" event will be emitted with null as an argument. i.e. same deal as with .signIn().

On a failed sign out (e.g. user has already signed out), this throws an error.

```
try {
  auth.signOut()
} catch (err) {
  // Failed to sign out, somehow. Glorph!
}
```

### Account Management

**auth.register()**

**auth.changePassword()**

**auth.resetPassword()**

**auth.requestPasswordReset()**

**auth.unsubscribeEmail()**

### Listening for Events

**auth.listen()** and **auth.stopListening()** are your standard add/remove event listener functions.

```
function onUserChange (user) {
  user ? console.log(`A new user has been detected, named ${user.login}!`) : console.log('A user has logged out.')
}

function appStart () {
  auth.listen('change', onUserChange)
}

function appEnd () {
  auth.stopListening('change', onUserChange)
}
```

There are two events that are emitted by the `auth` object:

- `"change"` is emitted when the signed-in user changes, and has one argument: the signed-in user's User object OR null. This event triggers in the following scenarios:
  - Authentication session initiated, and Panoptes says there's already a signed-in user.
  - User has successfully signed in.
  - User has successfully signed out.
  - User has just created a new account, which triggers an automatic sign in.
  - User just... disabled their account? (See below.) But seriously, don't worry about this scenario.
- `"refesh"` is emitted when a new bearer token is received or renewed, and has one argument: the bearer token (in the shape of `"eyABCDEFGHIJKLMNO..."`).

### Disable Account

☠️ Dangerous Forbidden Technique ☠️

**auth.disableAccount()** disables or deletes a signed-in user's account, maybe, probably? Nobody knows for sure. All I can tell you is that we _don't_ use this method anywhere in our FEM or PFE code, so it may be a legacy from days of yore.

Nowadays, if a Zooniverse user wants to delete their account, they need to go to https://panoptes.zooniverse.org/profile [(alt)](https://signin.zooniverse.org/profile) and click on "Cancel My Account"

So for the love of goodness, please don't use this function.

## oauth library: Authentication For Custom Frontends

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
{ access_token: 'eyABCDEFGHJIJKLMNO',  // This bit's the important bit.
  token_type: 'Bearer',
  expires_in: '7200',
  expires_at: 946684800000 }
```

If there's no signed-in user, the returned value will be null.

### Listening for Events

**oauth.listen()** and **oauth.stopListening()** should function the same as their `auth` siblings. Check the documentation for that.

## Other Ways To Use PJC

TODO: document historical uses of PJC. This has mostly been replaced with Panoptes.js
