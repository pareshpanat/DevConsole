# Security

[All tools](README.md) · [Docs hub](../index.md)

- [JWT Decoder and Verifier](#jwt-decoder-and-verifier)
- [JWT Generator](#jwt-generator)
- [Hash and HMAC Generator](#hash-and-hmac-generator)
- [AES Text Encryption](#aes-text-encryption)
- [SSL Certificate Decoder](#ssl-certificate-decoder)
- [Certificate, CSR and Key Pair Generator](#certificate-csr-and-key-pair-generator)
- [Basic Auth Header Generator](#basic-auth-header-generator)
- [Password Generator](#password-generator)
- [Password Strength Checker](#password-strength-checker)
- [OAuth 2.0 Tester](#oauth-20-tester)
- [Text Redactor](#text-redactor)

## JWT Decoder and Verifier

Read a JSON Web Token's header and claims, check expiry and verify HS, RS or ES signatures in your browser.

**Open it:** https://www.devconsole.org/tools/jwt-decoder

Decoding proves nothing: anyone can write any claims. To check that the token was really issued by who you expect, verify the signature with the shared secret (HS algorithms, optionally Base64 encoded) or the issuer's public key in PEM form (RS and ES). The secret or key stays on this page.

**Is the data inside a JWT secret?** No. A signed token is readable by anyone who holds it. Don't put passwords or personal details in it.

**What does alg: none mean?** The token is unsigned. A server should always reject such tokens.

## JWT Generator

Create signed test tokens from your own header and payload with an HMAC secret.

**Open it:** https://www.devconsole.org/tools/jwt-generator

Signing uses the browser's Web Crypto. For HS256 a secret should be at least 32 random bytes; short, guessable secrets can be brute forced by anyone who has one token. Tokens for real users belong on your server, where the secret never reaches a browser.

**Which claims should a token have?** `sub` for who it is about, `iat` and `exp` for when it was made and ends, and usually `iss` and `aud` so a service can tell the token was meant for it.

**Can it make RS256 tokens?** No. This generator signs with a shared secret only.

## Hash and HMAC Generator

Hash text with MD5, SHA-1, SHA-256, SHA-384 or SHA-512, or compute an HMAC with a secret, as hex or Base64.

**Open it:** https://www.devconsole.org/tools/hash-generator

Turn on HMAC to mix in a secret key. That is how webhooks from services such as payment providers are usually signed, so you can reproduce a signature while debugging. MD5 and SHA-1 are offered for checksums and older systems only: collisions can be produced deliberately.

**Can I use SHA-256 to store passwords?** No. Fast hashes can be guessed billions of times per second. Use bcrypt, scrypt or Argon2.

**Why does my hash differ from the command line?** `echo` adds a newline. Use `echo -n` or `printf` to hash exactly the text.

## AES Text Encryption

Encrypt text with AES-256-GCM and a passphrase, entirely in your browser.

**Open it:** https://www.devconsole.org/tools/aes-encryption

The result starts with `aes1:` and holds the salt, nonce and encrypted data. Paste it into the Decrypt tab with the same passphrase to get the text back. GCM also detects changes: a wrong passphrase or an edited string is refused rather than decoded to nonsense.

**What if I forget the passphrase?** The text cannot be recovered. Nothing is stored anywhere that could help.

**How strong is it?** The weak point is the passphrase. Use a long one made of several random words, and share it through a different channel from the message.

## SSL Certificate Decoder

Read the subject, issuer, expiry, alternative names, key and fingerprints of a PEM certificate.

**Open it:** https://www.devconsole.org/tools/certificate-decoder

You can get a site's certificate with `openssl s_client -connect example.com:443 -servername example.com` and copy the first block. A certificate is public, but never paste a private key into any website. Only one certificate is read at a time, and the signature and chain of trust are not verified.

**Which name must match my domain?** Browsers use the Subject Alternative Names, not the common name. A wildcard such as `*.example.com` covers one level of subdomain.

**How early should I renew?** Automate it if you can. Otherwise, renew a few weeks before the expiry date shown here.

## Certificate, CSR and Key Pair Generator

Make RSA or elliptic curve key pairs, self-signed certificates and certificate signing requests in your browser.

**Open it:** https://www.devconsole.org/tools/certificate-generator

A self-signed certificate is for local development and testing, and comes with its private and public key. A certificate signing request (CSR) is what you send to a certificate authority, while the private key stays with you. You can also make a key pair only.

Keys can be RSA (2048, 3072 or 4096 bits) or elliptic curve (P-256, P-384 or P-521), written as PEM. Certificates and requests carry the host names and IP addresses you list as Subject Alternative Names. Everything is made with your browser's Web Crypto: nothing is uploaded or saved, and there is no share link. For production keys, prefer making them on the server that will use them.

**Will browsers trust a self-signed certificate?** No, not until you add it to your operating system's or browser's trusted certificates.

**Is the private key password protected?** No. You can add a passphrase with `openssl pkcs8 -topk8 -in private-key.pem -out private-key-encrypted.pem`.

## Basic Auth Header Generator

Create the Authorization: Basic header for a username and password.

**Open it:** https://www.devconsole.org/tools/basic-auth-header-generator

Base64 is not protection. Anyone who sees the header has the password, so use Basic auth only over HTTPS, and prefer API keys or tokens that can be revoked individually. With curl you can skip the header and use `-u username:password`.

**Can the username contain a colon?** No. The server splits at the first colon, so only the password may contain one.

**How do I log out of Basic auth?** There is no logout in the protocol; browsers remember the credentials until they are closed.

## Password Generator

Generate strong random passwords from 4 to 64 characters using your browser's cryptographic random source.

**Open it:** https://www.devconsole.org/tools/password-generator

Length matters more than symbols: each extra character multiplies the number of possibilities. Sixteen or more random characters is a sensible default for accounts kept in a password manager, and a different password for every site matters more than any single setting.

**Is it safe to generate passwords on a website?** Here the password never leaves your browser. A password manager's built in generator is just as good and saves it for you.

**A site rejects some symbols. What now?** Turn symbols off and add a few characters of length to make up for it.

## Password Strength Checker

Check a password against length and character rules. It is analysed in your browser only.

**Open it:** https://www.devconsole.org/tools/password-strength-checker

Treat the score as a checklist, not a guarantee. It does not know about leaked password lists or predictable patterns, so something like `Password123!` meets every rule and is still one of the first guesses an attacker makes. A long, random or unrelated phrase is far stronger.

**Is my password sent anywhere?** No. The check runs in the page. Even so, it is wise not to type your most important passwords into any tool.

**What actually protects an account?** A unique password from a password manager, plus two factor authentication.

## OAuth 2.0 Tester

Build authorization URLs with PKCE and request tokens with the common OAuth 2.0 grant types. Share links never include secrets.

**Open it:** https://www.devconsole.org/tools/oauth-2-tester

PKCE (RFC 7636) is on by default for the authorization code grant. When you build the authorization URL, a new random code verifier is made in your browser and its `S256` code challenge goes into the URL; the verifier itself is sent only with the token request. After you sign in, paste the whole address you're sent back to: the code is read from it and its `state` is checked against the one this page sent.

Token requests go straight from your browser to the address you enter, not through DevConsole. Many providers block browser requests with CORS; if you see a network error, run the same request with curl. The Share button copies a link with the grant type, endpoints, redirect URI, client ID, scope and PKCE setting. The client secret, password, codes and tokens are never put in it. Use test credentials, not production secrets.

**From an AI assistant:** the [MCP server](../mcp-server.md) tool `open_in_oauth_tester` gives you a link to this page with your provider's endpoints, client ID, scope and PKCE filled in. It never takes a client secret, password or token.

**Which grant should a new app use?** Authorization code with PKCE for anything a user signs in to, and client credentials for server to server calls.

**Where do I find the authorization code?** After you approve, the provider sends your browser to the redirect URI with `?code=...` in the address. Paste the whole address into Authorization Code and the code is taken from it.

**Do I need a client secret with PKCE?** Not for a public client, such as a single-page or mobile app, which can't keep a secret. Leave Client Secret empty and the token request sends the code verifier instead. A confidential client that has a secret sends both.

## Text Redactor

Mask emails, API keys, tokens, card numbers and other sensitive values before sharing logs.

**Open it:** https://www.devconsole.org/tools/text-redactor

Matches can be replaced by a label such as `[EMAIL]`, by blocks, or partially hidden, and you can switch each rule on or off. Everything happens in your browser.

**Can I rely on it completely?** No. Pattern matching misses things, such as names, addresses or unusual key formats. Read the result before sharing it.

**I already posted a secret. What now?** Revoke or change it. Deleting the message is not enough.
