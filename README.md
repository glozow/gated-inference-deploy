# gated-inference-rs deploy

Tinfoil deployment config for the Rust gated-inference service.

- **Image source**: built by GHA in
  [`gated-inference-rs`](../gated-inference-rs/), pushed to
  `ghcr.io/glozow/gated-inference-rs`.
- The server pins `AUTHORIZED_PUBKEY` at startup; requests must be ECDSA-signed
  by the matching private key before the LLM runs.

## Updating the image

1. Push `gated-inference-rs/`; the GHA workflow builds and
   pushes a new image with a new digest.
2. Update the `image:` line in `tinfoil-config.yml` with the new
   `@sha256:...` digest.
3. Set `AUTHORIZED_PUBKEY`
4. Commit, tag (e.g. `v0.0.1`), push.
5. Deploy that tag from the Tinfoil dashboard.

## Smoke-test after deploy

```bash
cd ../gated-inference-rs/python-client
python sign_request.py \
  --privkey-hex <PRIVATE_HALF_OF_AUTHORIZED_PUBKEY> \
  --prompt "hello" \
  --url https://gated-inference-rs.<ORG>.containers.tinfoil.dev/generate
```
