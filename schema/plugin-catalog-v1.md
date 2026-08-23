# plugin-catalog-v1

Penglai clients parse this schema in `packages/plugin-registry`.

```text
schema: penglai.plugin-catalog.v1
catalogId: stable
sequence: <positive integer>
issuedAt / expiresAt: ISO-8601
centerProtocol: 1
signingKeyId: embedded plugin catalog key id
entries[]:
  id, version, bilingual title/summary
  publisher, provenanceClass, license
  dsh.exact: 0.1.1-rc.2
  minPenglai: 0.5.5
  capabilities[], permissions[]
  defaultEnabled: false
  nativeCode: false
  entry: relative JS file
  targets: darwin-arm64 | darwin-x64 | win32-x64 | any
  artifacts[]:
    target, releaseTag, assetId, https GitHub download URL, size, sha256, signatureAsset
revocations[]: id, version, sha256, severity, reason, advisory, optional replacement
```

Artifact selection: exact host target, then `any`, otherwise fail closed.

An empty `entries` array is valid. It lets a newer signed sequence retire an old package without publishing a replacement download. A `critical` revocation is an operational instruction to disable an exact package identity; it does not by itself assert a security vulnerability.
