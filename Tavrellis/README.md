# Tavrellis — Cinematic Hub and Campaign Entry (v0.1.19)

Versioned native package for maintainer review and isolated host acceptance. This replaces the Initial Test integration candidate; the v0.1.18 archive remains available for rollback.

- Package: `tavrellis-campaign-companion-0.1.19.tgz`
- SHA-256: `57fbfeca9b911aa3e5d5e484218814c81f6c19ca8a4b9fcfbf2b811a129d9fe5`
- Schema: 33 (unchanged from v0.1.18).
- Requires Node 22.12+, Express 5, React/React DOM 18.3.1, React Router 6.30 or 7.
- Exports: `@tavrellis/campaign-companion/client`, `/server`, `/styles.css`, `/stage-assets`.

## Changes

The project landing route is now a signed-in campaign directory. The host supplies trusted campaign metadata and the server resolves membership and role. A GM enters the GM hub; a player without a confirmed initial character creation audit enters character creation; a player with a confirmed audit enters the player hub. Revoked/pending memberships and nonmembers do not grant campaign access. All campaign service requests are scoped to the selected campaign.

The native cinematic bridge uses real campaign status, interactive map selection, all existing native workspaces and the existing authorization and persistence services. Reduced-motion and static fallback behavior are supported.

## Isolated host trial

1. Vendor the supplied tarball using the host's existing dependency workflow. Retain the previous package and lockfiles. Do not change other games.
2. See the README inside the archive for the exact adapter contract. Register the exported routes with the trusted Tavern `fetchJson` helper. Default requests target `/api/tavrellis`; use the optional prefix only for an older helper that prepends `/api`.
3. Mount the server router after authenticated session middleware at `/api/tavrellis`. Supply trusted `campaigns` metadata, provision each campaign ID, and use the host-owned SQLite adapter with foreign keys enabled. Explicit multi-campaign configuration disables unscoped game endpoints. Use synthetic or separately authorized campaign/catalogue data.
4. Confirm the host's sign-in return handling, current roles, membership revocation, character creation and direct URL authorization. The package has a safe sign-in link and manual return fallback. Automatic return needs a host allowlisted Tavrellis destination and `getSignInUrl` adapter.
5. H06 artwork is private review material and is **not** included. The included native layout works without it. After rights clearance, provision the exact private layers separately using the documented `loadHubArt` contract. Never put them or campaign records, rules databases, raw sources or test data in public static storage.
6. Verify actual host database compatibility, session invalidation, backup/restore, authorized access and visual acceptance before deployment.

## Verification

The v0.1.19 native source suite passed 79/79 on December 1, 2026; all seven staged package files reproduced byte-for-byte. Installed-package browser tests cover Router 6 and 7, the campaign selector, creation completion, live status, station routes, map handoff, role isolation, reduced motion and responsive reflow. Tests exercise synthetic local sessions, not production Tavern authentication. Actual host acceptance, private artwork clearance and provisioning, and character retirement/replacement remain outstanding. This is a package-only upgrade; no existing game source, host configuration or production database changes are included.

No automatic deployment or production migration is requested.
