# Tavrellis v0.1.20 — Cinematic Atlas integration

Cumulative native package upgrade from v0.1.19, including campaign selection and H06 cinematic hub. The Atlas now uses the same physical bridge and live native data, with location register/search, zoom/pan/reset, a register-only alternative, selected published intelligence and the existing authorized GM draft/preview/publish/withdraw workflow.

- Archive: `tavrellis-campaign-companion-0.1.20.tgz`
- SHA-256: `56594bc4464ea1624be3e74d55cb9d62179dd8b5653af0b4cc74eaa19d1dbffe`
- Schema 33 unchanged; server bundle is byte-identical to v0.1.19.
- Node 22.12+, Express 5, React 18.3.1, React Router 6.30 or 7.
- Use the README in the archive for exact host integration and private artwork provisioning.

## Verified on December 1, 2026
79/79 native regression tests passed; all seven package files reproduced byte-for-byte; clean offline install and peer checks passed. Installed browser suites passed with and without privately provisioned artwork on Router 6.30.1 and 7.18.7. Verified shared physical scene, selection handoff, searchable register, zoom/pan/reset, keyboard and pointer interaction, publication isolation and responsive layout (320–2560 pixels wide).

## Scope and acceptance
This is the verified shared-bridge Atlas increment based on the A04 integration handoff, not an assertion of exact A04 prototype parity. The original A04 archive and current approved corridor data could not be recovered. Existing authoritative server map coordinates are preserved; corridor planning and four unsupported overlays remain disabled. Travel declarations remain in Operations. No journey or clock mutation, private artwork, campaign records, rules databases or raw sources are included. Full A04 reference matching and corridor reconciliation remain outstanding. Actual Tavern session/DB acceptance, safe login return, and rights-cleared private art provisioning remain deployment gates. No automatic production migration or deployment.

This additive release does not modify the v0.1.18 or v0.1.19 release documentation or archives; v0.1.20 is cumulative, so it can be reviewed independently of PR #11.
