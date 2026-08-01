# DownKyi aria2 maintenance

This branch carries the smallest aria2 source delta required by DownKyi. It is
not a general aria2 distribution.

## Source pin

- Upstream repository: `https://github.com/aria2/aria2`
- Upstream tag: `release-1.37.0`
- Upstream commit: `02f2d0d8472b3c38c29b4dba8c75ebd5fdd2899a`
- DownKyi repository: `https://github.com/crazysmile-PhD/downkyi-aria2`
- DownKyi branch: `downkyi-secure-redirect-v2`

The original `crazysmile-PhD/aria2` fork remains a read-only migration fallback
until all six binaries and the DownKyi release gate pass. It is not the
canonical source for new builds.

## Security contract

- Reject an HTTPS redirect to HTTP or any other non-HTTPS scheme in
  `HttpResponse::processRedirect()`, before aria2 can issue the redirected
  request.
- Reject a cross-origin HTTPS redirect when the actual request emitted a
  Cookie, Authorization, Proxy-Authorization, token, or API-key header.
- Expose `downkyi-secure-redirect-v2` through
  `aria2.getVersion().enabledFeatures`.
- Return dedicated RPC error code `33` for an HTTPS scheme downgrade and `34`
  for a sensitive-header cross-origin redirect. These codes remain stable even
  when aria2 later replaces the human-readable message while exhausting URIs.
- Keep TLS certificate verification enabled. This branch does not add an HTTP
  fallback or an accept-any-certificate callback.

## Build targets

The companion repository
`https://github.com/crazysmile-PhD/downkyi-aria2-static-build` builds these six
targets from the pinned 1.37.0 source plus the canonical patch:

```text
x86_64-w64-mingw32
i686-w64-mingw32
x86_64-unknown-linux-musl
aarch64-unknown-linux-musl
x86_64-apple-darwin
aarch64-apple-darwin
```

Push the build repository branch and let its `Build and Release` workflow
produce the archives. Do not build release assets from an uncommitted source
tree.

## Verification

Run the upstream source tests on Linux before admitting a patch:

```bash
autoreconf -i
./configure --without-gnutls --with-openssl
make -j"$(nproc)" check
```

After all six binaries are built, run DownKyi's real-binary TLS integration
matrix. It covers direct redirect downgrade, HEAD-versus-GET behavior, Range
and resume requests, same-origin and cross-origin HTTPS redirects, sensitive
headers, local CONNECT proxying, and untrusted interception. A downgrade case
passes only when the HTTP target server records zero requests.

## Canonical patch

Generate the patch from committed source history, never by editing patch hunks:

```bash
git diff --binary \
  02f2d0d8472b3c38c29b4dba8c75ebd5fdd2899a..<downkyi-source-commit> \
  --output=downkyi-secure-redirect-v2.patch
```

Validate both the check and application against a clean checkout of the
upstream commit:

```bash
git apply --check downkyi-secure-redirect-v2.patch
git apply downkyi-secure-redirect-v2.patch
```

Record the source commit and patch SHA-256 in the build repository. Record each
published archive URL, archive SHA-256, extracted binary SHA-256, source commit,
and capability marker in DownKyi's external asset manifest. DownKyi must verify
the binary hash and capability at runtime before starting a bundled aria2.
