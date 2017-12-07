# 2018 road map

## The issue(s)

* Double mechanism (token + URI, W3C credentials + TAR)
* Bikeshed isn't producing Echidna-ready snapshots (or is it?)
* spec-generator doesn't support Bikeshed
* We're not sure we can trust Travis with W3C credentials (even if they're encrypted)

## The proposed solutions

### Write a GitHub app, Systeam to maintain a service for that

1. The app will be added to GH repos containing Bikeshed (or Respec) specs
1. The app will run Bikeshed (or Respec), then produce a snapshot
1. (Optionally,) the app will include a *tinkering* step at the end: WGs could then submit customs &ldquo;scripts&rdquo; that would perform certain necessary changes on those snapshots, to make them Echidna-ready.
1. The app would then push the result to a specific, separate, protected branch on the same GH repo
1. After the push succeeds, the app could call Echidna for that new snapshot (no auth required, since it's the app talking to Echidna directly, and the snapshots branch is protected).

### Integrate Bikeshed into spec-generator

Bikeshed contributors would offer an easy, comprehensive CLI interface that spec-generator could invoke to obtain an Echidna-ready snapshot. (Bikeshed isn't Node.js, but Python.)

### Have a truly generator-agnostic publication process

Rely entirely on: Travis, custom Travis scripts (which can run both Node.js+Respec and Python+Bikeshed) and the encrypting of tokens.