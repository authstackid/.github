# Security policy

Please don't report a security problem in a public issue.

## How to report

Open a
[private vulnerability report](https://github.com/authstackid/authstack/security/advisories/new)
on authstackid/authstack. Only Codesense can see it. Use it for a problem
in any AuthStack repository. If you're unsure whether something qualifies,
report it privately anyway.

Include what you can of:

- the package and its version: `AuthStackId.AuthStack` or
  `@authstackid/authstack-ui`
- the sign-in method, the store and the settings that matter
- what an attacker could do, and what they would need first: a link the
  victim opens, an account at the same identity provider, a copy of the
  database, or something else
- the smallest code that shows it

## After you report

- We acknowledge a report within 7 days.
- Within 30 days we tell you what we found: when a fix ships, or why the
  report is out of scope.
- Nothing is disclosed before a fix ships, unless we agree otherwise with
  you.
- With your permission, we credit you in the release notes.

## What's covered

- `AuthStackId.AuthStack`, the ASP.NET Core backend: the sign-in with
  OAuth, OpenID Connect and SAML providers, magic links and passkeys, the
  sessions and tokens it issues, the stores, the lock and the admin area
- `@authstackid/authstack-ui`, the web components and `authManager`
- The spec, where a backend that follows it would be open to an attack

A report is in scope when it breaks something the docs say AuthStack does,
or runs a script through a value AuthStack shows. The
[security page](https://authstack.id/docs/concepts/security/) lists most
of what AuthStack does. For example:

- a sign-in as another person, or with an email address the attacker
  doesn't hold
- a forged or replayed callback, SAML response or magic link that signs
  someone in
- login CSRF: a victim's browser signed in to the attacker's account
- an access or refresh token, a magic link's token, a nonce or a session
  id in a URL a server receives, or in AuthStack's own log lines
- a session that still refreshes after its revocation or its user's lock,
  or a replaced refresh cookie that works after the grace period without
  revoking the user's sessions
- an open redirect through a hook's `redirectUrl` or a `returnTo`
  parameter
- a passkey added to an account that wasn't signed in, or used for another
  relying party id
- a way to tell which email addresses have an account
- the admin area answering a call its `AllowAccess` gate refused, or a
  locked admin
- a script run through a value AuthStack shows, such as a person's name or
  email address on the admin page or the registration form

## Out of scope

What the security page leaves to your app, or describes as expected:

- authorization: what a signed-in person may do
- rate limiting per client, beyond the emails per address AuthStack limits
- CORS, HTTPS, and keeping `JwtSecret` and the client secrets out of your
  files
- your logging settings, and settings the docs say to leave off in
  production
- an access token issued before a revoke, a removed passkey or a lock,
  used until it expires; after a lock, only while the lock gate is off

Also out of scope:

- a script your app's own code lets into its pages, such as XSS in your
  app
- a compromised identity provider or email inbox
- features not yet built

## Supported versions

AuthStack is before 1.0. Fixes ship in a new release of the latest minor
version. Older versions are not patched, so upgrade to get a fix.

## Bug bounty

There is no bounty programme. Valid reports are credited in the release
notes.

Reports are read in English.
