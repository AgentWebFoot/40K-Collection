# Tavrellis — Initial Test (v0.1.18)

This is the exact locally tested native integration candidate, for maintainer review in an isolated Tavern test environment. It is not approved for production deployment or a feature-complete release.

- Package: `tavrellis-campaign-companion-0.1.18.tgz`
- SHA-256: `709b80ea24cda1c9672412b21c5412f59c8777e8da0a4d582778dc5fd0066747`
- Schema: 33
- Requirements: Node 22.12+, Express 5, React/React DOM 18.3.1, React Router 7 (6.30 also supported in preview).
- Exports: `@tavrellis/campaign-companion/client`, `/server`, `/styles.css`, `/stage-assets`.

## Isolated host trial

1. Vendor the supplied tarball into the host's isolated test checkout and install it using the host's dependency workflow. Do not modify production or the existing HybridCampaign.
2. Read the README inside the tarball for the exact host adapter contract. Register the client routes with the authenticated host fetchJson helper. Mount the server router at /api/tavrellis after trusted session middleware. Apply the prefixed migrations only to an isolated host SQLite database with foreign keys enabled, and provision a synthetic or separately authorized campaign/catalogue.
3. Verify host sign-in, campaign membership and role enforcement, ordinary player and GM/Owner workflows, direct route access, revision conflicts, session revocation, and absence of unauthorized private records. Use synthetic fixtures. Verify backup/restore and rollback before any production consideration.
4. Optional reference databases and campaign data must be supplied privately and must not be committed or placed in public static files.

The local source regression suite passed 78/78 on 2026-11-30. Actual Tavern installation and production acceptance have not been performed. The H06 artwork, private campaign records, test databases, reference databases and raw rules documents are not included. The candidate uses the existing functional native frontend.

## Newly requested entry flow (not implemented in v0.1.18)

Tavern project tile -> signed-in campaign selection page -> server-authorized selected campaign role -> GM hub for GM access, character creation for a player with no completed character, otherwise the player hub. Pending or revoked memberships must not grant campaign access. The actual host session and campaign-selection contract must be checked before implementation. Do not interpret this initial test PR as delivering that flow.

No automatic production deployment, migration or merge is requested.
