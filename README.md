# CobaltPDF.WebKit — render bundles

Hosting for the self-contained **WebKitGTK** runtime bundles that the
[`CobaltPDF.WebKit`](https://www.nuget.org/packages/CobaltPDF.WebKit) NuGet
package downloads automatically on first render.

You almost certainly **don't need to download these by hand** — the library
fetches the right one for your host, verifies its SHA-256, and caches it.

## What's in a bundle
A relocatable WebKitGTK 4.1 + GTK + Python 3.12 + pikepdf + fonts + Mesa
software-GL tree. It ships everything **except glibc**, which comes from the
host. Two glibc floors are published per release:

| Asset | Base | Runs on |
|---|---|---|
| `cobalt-webkit-bundle-linux-x64-glibc-u2404.tar.gz` | Ubuntu 24.04 | host glibc ≥ 2.38 |
| `cobalt-webkit-bundle-linux-x64-glibc-u2204.tar.gz` | Ubuntu 22.04 | host glibc ≥ 2.35 |

## How it's consumed
The library resolves:
https://github.com/CobaltPDF/cobalt-webkit-bundles/releases/download/v{BundleVersion}/cobalt-webkit-bundle-linux-x64-glibc-{variant}.tar.gz

picks the newest variant the host's glibc satisfies, downloads it, and
validates it against the SHA-256 compiled into the library. `SHA256SUMS.txt`
is included per release for manual verification.
## Versioning
The bundle version is **independent** of the NuGet package version — it changes
only when the WebKit/render payload itself changes. See each Release's notes.
## License
The bundled open-source components (WebKitGTK, GTK, Python, etc.) retain their
respective licenses. CobaltPDF.WebKit itself is commercial — see
https://cobaltpdf.com.
