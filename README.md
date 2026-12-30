# eShield-Q image signing keys

These are the public keys that sign the eShield-Q hardened container images in `eshieldq.azurecr.io`. The same
keys sign each image's SBOM, provenance and vulnerability (VEX) statements. Use them to check that an image came
from Quantum eMotion and was not changed.

## The keys

[`keys.json`](keys.json) lists every key: its file, its fingerprint, its status and when it signed new images. Its
`id` is the name each signature records, so it tells you which file verifies an image.

Each image carries two signatures, one by the active key of each algorithm:

| Algorithm | Files | What it is for |
|---|---|---|
| ECDSA P-256 with SHA-256 | `eshieldq-0001.pub` | The signature that common tools check. It is recorded in a public log. |
| ML-DSA-87 | `eshieldq-pqc-0001.pub` | A post-quantum signature. It stays trustworthy if a quantum computer can one day forge the first one. Images published before January 2027 do not have it. |

| Status | What it means for you |
|---|---|
| `next` | Will sign images after the next rotation. Download it and check its fingerprint now; trust it once it is `active`. |
| `active` | Signs new images. |
| `retired` | No longer signs. Keep it to verify the images it signed. |
| `revoked` | Do not trust it, whatever it signed. |

The dates tell you which key signed an image. They are not an expiry: a retired key still verifies its images.

## Check the key

The fingerprint is the SHA-256 of the public key in DER form:

```bash
KEY=eshieldq-0001.pub
sed '/-----/d' "$KEY" | openssl base64 -d | openssl dgst -sha256 -r
jq -r --arg file "$KEY" '.keys[] | select(.file == $file) | .status, .sha256' keys.json
```

Go on only if the status is `active` or `retired` and the two fingerprints are the same. The eShield-Q Catalog shows
the same list. If the two lists differ, stop and contact
[customer support](https://www.quantumemotion.com/customer-support).

## Verify an image

With [Cosign](https://docs.sigstore.dev/cosign/system_config/installation/), signed in to the registry, and with the
`KEY` you just checked:

```bash
cosign verify --key "$KEY" eshieldq.azurecr.io/nginx@sha256:<digest>
```

For the post-quantum signature, check `eshieldq-pqc-0001.pub` in the same way and use it with `--rekor-threshold=0`: the
public log does not accept ML-DSA-87 keys, so this signature has no entry there. Cosign still checks the signature, the
key and the digest.

```bash
cosign verify --key eshieldq-pqc-0001.pub --rekor-threshold=0 eshieldq.azurecr.io/nginx@sha256:<digest>
```

## When a key changes

A new key is listed here as `next` before it signs anything. When it becomes `active`, the old key of
the same algorithm becomes `retired`. Images are not signed again, so keep the old key for as long as you run images it signed. A key is never
removed from the list.
