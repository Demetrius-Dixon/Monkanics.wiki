# Secrets and `secret_manager`

The primary purpose of `secret_manager` is to contain the secrets that authenticate official relay servers to the main official lobby server. Primarily with a 256-bit key.

**Secrets are NEVER committed to the Monkanics Github or made public.**

## To apply your own secret:

1. Manually generate, then copy/paste your 264-bit key in `res:// > main_scene > autoloads > netcode_autoloads > secret_manager` as a new variable.
2. Export your server project(s) with those secrets.
3. Remove those secrets from the client export.

## VERY IMPORTANT DISCLOSURES:

1. DO NOT COMMIT ANY SECRETS TO GIT! Delete them and then save.
2. DO NOT SHARE ANY SECRETS WITH ANYONE! Not even your mom...
3. KEEP ALL KEYS LOCAL! A relay's key stays on the physical relay server.