# Binge integrations

Binge is a policy-compliant TMDB client for Android (phone, tablet, TV). It ships with zero bundled
providers. Companion apps — separate APKs — add capability by exporting bound Services that
implement the contracts in this repository. This wiki holds the platform design.

**Status: pre-alpha.** Contracts are under active design and nothing is stable yet.

## Pages

- [[Architecture]] — the locked platform decisions: transport, payloads, identity, security, Play stance
- [[Roadmap]] — build order and current progress

## Principles

1. The host stays clean. Binge contains no provider code, brands, or endpoints.
2. Only data crosses the boundary. No dynamic code loading — each companion app runs its own code in its own process.
3. Security is mutual. The host verifies the companion; the companion verifies the host.
4. Contracts are versioned, handshake at bind time, and evolve append-only.
