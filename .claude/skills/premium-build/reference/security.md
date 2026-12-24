# Security gate

Apply every section the project touches. A static page usually needs only "Every project". Prove each item by testing it, not by reading the code.

## Every project
- No keys, tokens or secrets in client code or the repo. If one was ever exposed, revoke it and issue a new one; moving it is not enough
- Content Security Policy and security headers set
- External links that open a new tab use `rel="noopener noreferrer"`

## Accounts and data
- Delete test and default admin accounts
- Users can never set their own role. Check permission on the server for every request
- Row-level security on for every table, with policies tested as a second user
- Validate all input on the server, use parameterized queries
- Rate limit logins, forms and APIs
- AI agents get no delete access to production

## Sign in with Google, GitHub and similar
- Allow only exact, pre-approved redirect addresses, both in the app and in the provider's settings
- Never take the redirect address from the request
- Use `state` (and PKCE) to detect tampered logins
- Test it: try to redirect somewhere that is not allowed and confirm it is refused

## File uploads
- Check the file's first bytes, not its name. Allow JPG, PNG, WebP. Refuse SVG
- Rename to a random ID
- Store privately, apart from the code
- Re-save images to strip location and hidden data
- Cap the size at a few MB and require sign-in
- A virus scanner is an extra layer, not the main one

## Payments
- Work out prices on the server. Never trust a price sent by the browser
- Verify webhook signatures before fulfilling an order
