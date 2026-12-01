# aegis-rescue

Signed control manifest for the Aegis client.

**Public by design and safe to be public.** This file carries only
subscription *URLs* and an RSA-2048 signature. It contains:

- no UUIDs, no credentials, no user data
- no private key (signing keys stay offline)

The client embeds only the *public* key. A mirror is trusted for
transport, never for content: a modified or forged manifest fails
signature verification and is ignored. Monotonic `v` blocks replay of
an older signed manifest.

Current: v1, issued 1796105861
