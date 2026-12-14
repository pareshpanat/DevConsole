# One-Time Secrets

https://www.devconsole.org/one-time-secrets

Send a password, API key or recovery code as a link that works once, instead of leaving it in a chat or an email.

## Send a secret

1. Type or paste the secret. There is a button that fills in a strong random password.
2. Create the link.
3. Send the **whole** link to the recipient, including everything after `#`.

## Open a secret

The recipient opens the link and chooses to reveal it. After it has been viewed it is deleted and the link no longer works. Opening the link doesn't reveal it by itself, so chat and email previews don't use it up.

## How it protects the secret

The secret is encrypted in your browser with AES-256-GCM. The server receives only the encrypted text. The key is in the part of the link after `#`, which browsers don't send to servers.

## What it doesn't protect against

- Anyone who gets the complete link before the recipient can read the secret. Send the link over a channel you trust.
- The recipient can copy what they see.
- If the recipient reports that the link was already used and it wasn't them, **change the secret**.

## Troubleshooting

| Problem | Cause |
|---|---|
| "Already viewed" or not found | The link was opened before |
| Couldn't decrypt | The part after `#` was cut off. Ask for a new link |
