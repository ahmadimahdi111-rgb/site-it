# ENGNETWORK v0.3.1 — startup hotfix

Fix eight invalid foreign-key references in business/migrations/0001_initial.py. Startup failures now report their actual stage. No feature or design changes. Static Python compilation and migration target checks passed; Django runtime and migration execution remain untested.

## Release assets to upload manually
Tag: `v0.3.1`
- `ENGNETWORK-update-0.2.0-to-0.3.1.zip` — SHA-256 `b45d15d0a3e8282d745ce7a504a11893d30e5ac67ee2f8a62b7c6d7e9e13359d`
- `ENGNETWORK-update-0.3.0-to-0.3.1.zip` — SHA-256 `b875c24b51921707df42e59e58a803227d34cc29ce577ba62abce254924225c2`

Both packages passed signature verification with the existing public key. The ZIP assets have not been uploaded by the connector. Do not publish private signing keys, databases, credentials, or customer data. Test on a full backup of the existing installation before upgrading.
