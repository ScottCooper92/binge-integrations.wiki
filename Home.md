# Binge integrations

Binge is a TMDB client for Android phones, tablets, and TVs. It obeys Google Play policy. It
bundles zero providers. Companion apps add capability. A companion app is a separate APK. It
exports a bound Service that implements a contract from this repository. This wiki holds the
platform design.

**Status: pre-alpha.** The contracts are in active design. Nothing is stable.

## Pages

- [[Architecture]] — the locked platform decisions: transport, payloads, identity, security, Play stance
- [[Roadmap]] — the build order
- [[Status]] — where each contract and platform piece stands

## Principles

1. The host stays clean. Binge contains no provider code, brands, or endpoints.
2. Only data crosses the boundary. There is no dynamic code loading. Each companion app runs its own code in its own process.
3. Security is mutual. The host verifies the companion app. The companion app verifies the host.
4. Contracts are versioned. Changes are append-only. CI enforces this.
