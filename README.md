# RealTreeDB Server releases

Downloads for RealTreeDB Server and its command-line tools. The source is not published here.

| Tool | What it does |
| --- | --- |
| `rtdbs` | Works with a RealTreeDB Server from the command line, and builds, tests and pushes the applications that run on it |

## Install rtdbs

**Windows** (PowerShell)

```powershell
irm https://www.realtreedb.com/install.ps1 | iex
```

**macOS**

```bash
brew install realtree-systems/tap/rtdbs
```

**Linux**

```bash
curl -fsSL https://www.realtreedb.com/install.sh | bash
```

Running the same command again updates it; on macOS, use `brew upgrade rtdbs`. Every version is on the
[releases page](https://github.com/realtree-systems/realtreedb-server-releases/releases), with
`SHA256SUMS.txt` listing the checksums.

## Help

Report a problem in [Issues](https://github.com/realtree-systems/realtreedb-server-releases/issues).

## Licence

The command-line tools are free to use under the [RealTreeDB Tools Licence](LICENSE). They are not
open source. Each download includes the licence and the notices for the third-party components in it.
RealTreeDB Server has its own terms.

Copyright © 2026 RealTree Systems Pty Ltd. Licence questions: legal@realtreesystems.com
